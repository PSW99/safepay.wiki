# SafePay Wiki

> 분산 환경에서 트랜잭션 정합성과 보안을 보장하는 간편 송금 시스템

## 📐 설계 문서

- [[Architecture]] — 시스템 아키텍처 + 패키지 구조
- [[ERD]] — 데이터베이스 설계 (member, account, transaction)
- [[API Specification]] — REST API 명세 *(작성 예정)*

## 📝 ADR (Architecture Decision Records)

| # | 제목 | 설명 |
|---|------|------|
| ADR-001|ADR-001-동시성-제어 | 입출금 동시성 제어 방식 선택 (비관적 락) |
| ADR-002|ADR-002-멱등성-설계 | Idempotency Key 전략 |
| ADR-003|ADR-003-암호화-전략 | 개인정보 암호화 (AES-256-GCM) |
| ADR-004|ADR-004-인증-방식 | 인증 방식 (JWT) |
| ADR-005|ADR-005-에러-처리-전략 | 에러 처리 및 에러 코드 체계 |
| ADR-006|ADR 006 Redis 분산 락 도입 | Redis 분산 락 |
| ADR-007|ADR 007 송금 동시성 제어 — 데드락 방지 전략 | 송금 동시성 제어 |

## 🔧 Troubleshooting

| # | 제목 | 관련 PR |
|---|------|---------|
| - | *(개발 진행 중 작성 예정)* | - |
