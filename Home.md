# SafePay Wiki
 
> 분산 환경에서 트랜잭션 정합성과 보안을 보장하는 간편 송금 시스템
 
## 📐 설계 문서
 
- [[Architecture]] — 시스템 아키텍처 + 패키지 구조
- [[ERD]] — 데이터베이스 설계 (member, account, transaction)
- [[API Specification]] — REST API 명세 *(작성 예정)*
 
## 📝 ADR (Architecture Decision Records)
 
| # | 제목 | 설명 |
|---|------|------|
| ADR-001 | [동시성-제어](https://github.com/PSW99/safepay/wiki/ADR-001-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4) | 비관적 락(SELECT FOR UPDATE) 기반 동시성 제어 |
| ADR-002 | [멱등성-설계](https://github.com/PSW99/safepay/wiki/ADR-002-%EB%A9%B1%EB%93%B1%EC%84%B1-%EC%84%A4%EA%B3%84) | (account_id, idempotency_key) 복합 UNIQUE — 계좌 스코프 멱등성 |
| ADR-003 | [암호화-전략](https://github.com/PSW99/safepay/wiki/ADR-003-%EC%95%94%ED%98%B8%ED%99%94-%EC%A0%84%EB%9E%B5) | AES-256-GCM 컬럼 레벨 암호화 |
| ADR-004 | [인증-방식](https://github.com/PSW99/safepay/wiki/ADR-004-%EC%9D%B8%EC%A6%9D-%EB%B0%A9%EC%8B%9D) | JWT Stateless 인증 (Access + Refresh) |
| ADR-005 | [에러-처리-전략](https://github.com/PSW99/safepay/wiki/ADR-005-%EC%97%90%EB%9F%AC-%EC%B2%98%EB%A6%AC-%EB%B0%8F-%EC%97%90%EB%9F%AC-%EC%BD%94%EB%93%9C-%EC%B2%B4%EA%B3%84) | 도메인별 에러 코드 체계 (AUTH / TX / ACCOUNT / COMMON) |
| ADR-006 | [Redis 분산 락 도입](https://github.com/PSW99/safepay/wiki/ADR-006-Redis-%EB%B6%84%EC%82%B0-%EB%9D%BD-%EB%8F%84%EC%9E%85) | Redisson 분산 락(1차) + 비관적 락(2차) 이중 방어, Graceful Degradation |
| ADR-007 | [송금 동시성 제어 — 데드락 방지 전략](https://github.com/PSW99/safepay/wiki/ADR-007-%EC%86%A1%EA%B8%88-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4-%E2%80%94-%EB%8D%B0%EB%93%9C%EB%9D%BD-%EB%B0%A9%EC%A7%80-%EC%A0%84%EB%9E%B5) | 계좌 ID 오름차순 락 획득으로 순환 대기 원천 차단 |
| ADR-008 | [블라인드 인덱스 — HMAC-SHA-256](https://github.com/PSW99/safepay/wiki/ADR-008-%EB%B8%94%EB%9D%BC%EC%9D%B8%EB%93%9C-%EC%9D%B8%EB%8D%B1%EC%8A%A4-%E2%80%94-%EC%95%94%ED%98%B8%ED%99%94%EB%90%9C-%EC%BB%AC%EB%9F%BC%EC%9D%98-%EC%9C%A0%EC%9D%BC%EC%84%B1-%EB%B3%B4%EC%9E%A5) | AES-GCM 랜덤 IV 환경에서 HMAC 블라인드 인덱스로 평문 유일성 보장 |
| ADR-009 | [Refresh Token Rotation](https://github.com/PSW99/safepay/wiki/ADR-009-Refresh-Token-Rotation-%E2%80%94-%ED%86%A0%ED%81%B0-%ED%83%88%EC%B7%A8-%EB%8C%80%EC%9D%91) | RTR + Reuse Detection + Redis Lua CAS 원자적 토큰 갱신 |
 
## 🔧 Troubleshooting
 
| # | 제목 | 핵심 해결 |
|---|------|-----------|
| TS-001 | [통합테스트 실패](https://github.com/PSW99/safepay/wiki/Troubleshooting%E2%80%90001%E2%80%90%ED%86%B5%ED%95%A9%ED%85%8C%EC%8A%A4%ED%8A%B8%E2%80%90%EC%8B%A4%ED%8C%A8) | Testcontainers 싱글턴 컨테이너 패턴 |
| TS-002 | [멱등성 키 동시 요청 시 Hibernate 세션 깨짐](https://github.com/PSW99/safepay/wiki/Troubleshooting%E2%80%90002:-%EB%A9%B1%EB%93%B1%EC%84%B1-%ED%82%A4-%EB%8F%99%EC%8B%9C-%EC%9A%94%EC%B2%AD-%EC%8B%9C-Hibernate-%EC%84%B8%EC%85%98-%EA%B9%A8%EC%A7%90) | DataIntegrityViolationException catch → 새 트랜잭션에서 기존 결과 조회 |
| TS-003 | [@Transactional Self‑Invocation으로 트랜잭션 미적용](https://github.com/PSW99/safepay/wiki/Troubleshooting%E2%80%90003:-@Transactional-Self%E2%80%90Invocation%EC%9C%BC%EB%A1%9C-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EB%AF%B8%EC%A0%81%EC%9A%A9) | TransactionExecutor 별도 컴포넌트 분리 (프록시 우회) |
| TS-004 | [Refresh Token 동시 갱신 시 TOCTOU 경쟁 조건](https://github.com/PSW99/safepay/wiki/Troubleshooting%E2%80%90004:-Refresh-Token-Rotation-%EA%B2%BD%EC%9F%81-%EC%A1%B0%EA%B1%B4-%E2%80%94-Lua-Script-CAS%EB%A1%9C-%ED%95%B4%EA%B2%B0) | Redis Lua Script 원자적 CAS (Compare-And-Swap) |
 