# SafePay Wiki

> 분산 환경에서 트랜잭션 정합성과 보안을 보장하는 간편 송금 시스템

## 📐 설계 문서

- [[Architecture]] — 시스템 아키텍처 + 패키지 구조
- [[ERD]] — 데이터베이스 설계 (member, account, transaction)
- [[API Specification]] — REST API 명세 *(작성 예정)*

## 📝 ADR (Architecture Decision Records)

| # | 제목 | 설명 |
|---|------|------|
| ADR-001|[동시성-제어](https://github.com/PSW99/safepay/wiki/ADR-001-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4) | 입출금 동시성 제어 방식 선택 (비관적 락) |
| ADR-002|[멱등성-설계](https://github.com/PSW99/safepay/wiki/ADR-002-%EB%A9%B1%EB%93%B1%EC%84%B1-%EC%84%A4%EA%B3%84) | Idempotency Key 전략 |
| ADR-003|[암호화-전략](https://github.com/PSW99/safepay/wiki/ADR-003-%EC%95%94%ED%98%B8%ED%99%94-%EC%A0%84%EB%9E%B5) | 개인정보 암호화 (AES-256-GCM) |
| ADR-004|[인증-방식](https://github.com/PSW99/safepay/wiki/ADR-004-%EC%9D%B8%EC%A6%9D-%EB%B0%A9%EC%8B%9D) | 인증 방식 (JWT) |
| ADR-005|[에러-처리-전략](https://github.com/PSW99/safepay/wiki/ADR-005-%EC%97%90%EB%9F%AC-%EC%B2%98%EB%A6%AC-%EB%B0%8F-%EC%97%90%EB%9F%AC-%EC%BD%94%EB%93%9C-%EC%B2%B4%EA%B3%84) | 에러 처리 및 에러 코드 체계 |
| ADR-006|[Redis 분산 락 도입](https://github.com/PSW99/safepay/wiki/ADR-006-Redis-%EB%B6%84%EC%82%B0-%EB%9D%BD-%EB%8F%84%EC%9E%85) | Redis 분산 락 |
| ADR-007|[송금 동시성 제어 — 데드락 방지 전략](https://github.com/PSW99/safepay/wiki/ADR-007-%EC%86%A1%EA%B8%88-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4-%E2%80%94-%EB%8D%B0%EB%93%9C%EB%9D%BD-%EB%B0%A9%EC%A7%80-%EC%A0%84%EB%9E%B5) | 송금 동시성 제어 |

## 🔧 Troubleshooting

| # | 제목 | 관련 PR |
|---|------|---------|
| Troubleshooting - 1 | [통합테스트‐실패](https://github.com/PSW99/safepay/wiki/Troubleshooting%E2%80%90001%E2%80%90%ED%86%B5%ED%95%A9%ED%85%8C%EC%8A%A4%ED%8A%B8%E2%80%90%EC%8B%A4%ED%8C%A8) | - |
| Troubleshooting - 2 | [멱등성 키 동시 요청 시 Hibernate 세션 깨짐](https://github.com/PSW99/safepay/wiki/Troubleshooting%E2%80%90002:-%EB%A9%B1%EB%93%B1%EC%84%B1-%ED%82%A4-%EB%8F%99%EC%8B%9C-%EC%9A%94%EC%B2%AD-%EC%8B%9C-Hibernate-%EC%84%B8%EC%85%98-%EA%B9%A8%EC%A7%90) | - |
| Troubleshooting - 3 | [@Transactional Self‐Invocation으로 트랜잭션 미적용](https://github.com/PSW99/safepay/wiki/Troubleshooting%E2%80%90003:-@Transactional-Self%E2%80%90Invocation%EC%9C%BC%EB%A1%9C-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EB%AF%B8%EC%A0%81%EC%9A%A9) | - |
