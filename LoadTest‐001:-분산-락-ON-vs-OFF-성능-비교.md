## 테스트 목적
 
단일 DB(MySQL 8.0) 환경에서 Redis 분산 락(Redisson)의 ON/OFF에 따른 성능 차이를 정량적으로 비교하여, **"단일 인스턴스에서 분산 락이 필요한가?"** 에 대한 데이터 기반 답을 도출한다.
 
## 테스트 환경
 
| 항목 | 값 |
|------|-----|
| 서버 | Spring Boot 3.2, Java 17 |
| DB | MySQL 8.0 (Docker) |
| 캐시/락 | Redis 7 (Redisson) |
| 네트워크 지연 | toxiproxy 50ms (각 방향, jitter 10ms) |
| 커넥션 풀 | HikariCP maximum-pool-size: 10, minimum-idle: 10, connection-timeout: 30s |
| 부하 도구 | k6 (ramping-vus) |
| 모니터링 | Prometheus + Grafana |
 
### toxiproxy 설정
 
```bash
# 프록시 생성 (toxiproxy → mysql)
curl -X POST http://localhost:8474/proxies \
  -d '{"name":"safepay-mysql","listen":"0.0.0.0:3307","upstream":"mysql:3306"}'
 
# 50ms 지연 추가 (실제 네트워크 환경 시뮬레이션)
curl -X POST http://localhost:8474/proxies/safepay-mysql/toxics \
  -d '{"type":"latency","attributes":{"latency":50,"jitter":10}}'
```
 
### k6 시나리오
 
`scenario-cross-transfer.js` — A↔B 교차 송금
 
```
VU 프로필: 0 → 10 → 50 → 100 → 200 → 0 (ramping-vus)
총 테스트 시간: ~150초
VU 번호 짝수: A→B 송금 / 홀수: B→A 송금
송금 금액: 100원 (잔액 부족 방지)
```
 
## 테스트 결과
 
### 분산 락 ON + VU 200 교차 송금
 
| 지표 | 값 |
|------|-----|
| 성공률 | 99.98% (21,835 성공 / 4 실패) |
| TPS | ~144 req/s |
| p50 | 416ms |
| p95 | 1,120ms |
| p99 | < 6s (threshold 통과) |
| 동시성 충돌 (TX_003) | 4건 |
| error_rate | 0.01% |
| HikariCP timeout | 0건 |
| HikariCP pending | 0 |
 
**Grafana 분석:**
- HikariCP Active: 안정적으로 10 이하 유지
- pending: 0 — 분산 락이 DB 접근을 직렬화하여 커넥션 풀 안정
- HTTP Request Rate: 최대 ~200 req/s까지 증가 후 안정
 
### 분산 락 OFF + VU 200 교차 송금
 
| 지표 | 값 |
|------|-----|
| 성공률 | 100% (40,080 성공 / 0 실패) |
| TPS | ~265 req/s |
| p50 | 136ms |
| p95 | 462ms |
| 동시성 충돌 | 0건 |
| 총 처리량 | 40,080건 |
| HikariCP timeout | 0건 |
| HikariCP pending | 최대 150 급증 |
 
**Grafana 분석:**
- HikariCP pending이 150까지 치솟음 — 모든 요청이 DB로 직행
- 그러나 connection-timeout 30초로 설정되어 있어 결국 성공
- HTTP Request Rate: 최대 ~300 req/s로 분산 락 ON보다 높음
 
## 비교 분석
 
| 지표 | 분산 락 ON | 분산 락 OFF | 차이 |
|------|----------|-----------|------|
| TPS | 144 req/s | **265 req/s** | 1.84배 향상 |
| p50 | 416ms | **136ms** | 3배 빠름 |
| p95 | 1,120ms | **462ms** | 2.4배 빠름 |
| 성공률 | 99.98% | **100%** | |
| 총 처리량 | 21,839건 | **40,080건** | 1.84배 |
| 동시성 충돌 | 4건 | **0건** | |
| HikariCP pending | 0 | **150 급증** | |
 
## 원인 분석
 
### 분산 락 ON이 느린 이유
 
1. **Redis 왕복 오버헤드**: 락 획득/해제에 Redis RTT(50ms × 2) 추가
2. **직렬화 병목**: 같은 계좌에 대한 요청이 Redis에서 순차 처리 → 동시 처리량 감소
3. **leaseTime 대기**: 락 획득 실패 시 최대 3초(waitTime) 대기
 
### 분산 락 OFF가 빠른 이유
 
1. **비관적 락만으로 정합성 보장**: SELECT FOR UPDATE가 InnoDB 행 레벨에서 직접 동시성 제어
2. **Redis 왕복 없음**: DB에 직접 접근하므로 중간 레이어 오버헤드 없음
3. **MySQL InnoDB의 효율적 락 관리**: 행 레벨 잠금으로 다른 행에 대한 동시 처리 가능
 
### pending 급증의 의미
 
분산 락 OFF에서 pending이 150까지 치솟는 것은 **모든 요청이 동시에 DB 커넥션을 요청**하기 때문. 현재 connection-timeout 30초로 설정되어 결국 성공하지만, 이는 VU 200 수준에서의 결과.
 
VU 500 이상의 고부하에서는 이 pending이 timeout으로 이어질 수 있다 → **LoadTest-002에서 검증**.
 
## 결론
 
### 단일 DB에서 분산 락은 오히려 병목
 
- 비관적 락만으로 **정합성 100% 보장** (성공률 100%, 동시성 충돌 0건)
- 분산 락 ON 시 Redis 왕복 오버헤드로 **TPS 1.84배 하락**, **p50 3배 느림**
- 단일 인스턴스 + 단일 DB 환경에서는 **비관적 락만으로 충분**
 
### 분산 락이 필요한 시점
 
- **멀티 인스턴스 스케일아웃**: 인스턴스 × pool-size로 DB 커넥션 급증 → 분산 락으로 사전 필터링 필요
- **커넥션 풀 보호**: 고부하 시 DB 커넥션 풀 고갈 방지 (LoadTest-002에서 검증)
- 현재는 **Graceful Degradation** 구조로 분산 락을 활성화하되, Redis 장애 시 비관적 락만으로 폴백
 