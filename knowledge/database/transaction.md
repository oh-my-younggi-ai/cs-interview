---
type: CS Concept
title: 트랜잭션과 ACID
description: 트랜잭션은 논리적인 작업 단위이며 ACID는 원자성, 일관성, 격리성, 내구성을 나타낸다.
tags: [database, transaction]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

트랜잭션은 논리적인 작업 단위이며 ACID는 원자성, 일관성, 격리성, 내구성을 나타낸다.

# 핵심 개념

- 여러 SQL을 한 논리 작업으로 묶을 수 있다. COMMIT은 확정, ROLLBACK은 취소다. 자동 커밋은 보통 각 문장을 개별 트랜잭션으로 처리한다.

| 성질 | 의미 |
|---|---|
| 원자성 | 전체 반영 또는 미반영 |
| 일관성 | 정해진 규칙을 만족하는 유효한 상태에서 유효한 상태로 전환 |
| 격리성 | 동시 트랜잭션의 간섭 제어. 보장 범위는 격리 수준에 따름 |
| 내구성 | 커밋한 결과를 장애 후에도 유지 |

- 수수료 없는 이체의 총액 유지 규칙은 DB에 내장된 상식이 아니라 업무 로직과 제약으로 구현할 규칙이다.
- 출금 3만원, 입금 2만원을 둘 다 반영해도 업무 규칙을 위반한다. 원자적으로 처리한 잘못된 로직은 일관성을 깨뜨릴 수 있다.
- DB 제약, 올바른 애플리케이션 로직, 내구성 설정 등이 함께 보장을 구성한다.

# 면접 단골 질문

- Q: 원자성, 일관성, 내구성은 어떻게 다른가요?
  - 포인트: 반영 단위, 규칙 유지, 확정 결과 유지. DB가 모든 업무 규칙을 자동 이해하지 않음.

# 헷갈리는 점 / 함정

- 모든 작업 성공이 일관성까지 자동 보장하지 않는다. 격리성을 모든 수준의 완전한 간섭 차단으로 정의하지 않는다.

# 관련 개념

- [무결성과 제약 조건](/database/integrity-constraints.md)
- [격리 수준과 InnoDB 구현](/database/isolation-levels.md)
- [WAL, Redo와 Undo](/database/wal-redo-undo.md)
- [커넥션 풀과 고갈](/database/connection-pool.md)
- [데이터베이스와 DBMS](/database/database-and-dbms.md)
- [CAP와 PACELC](/database/cap-and-pacelc.md)
- [2단계 커밋](/database/two-phase-commit.md)
- [DB 배치 처리와 트랜잭션 크기](/database/batch-processing.md)
- [멱등성 키와 중복 요청 방지](/database/idempotency.md)
- [일관성 모델 (최종, 인과, 순차, 선형화)](/system-design/consistency-models.md)
- [Transactional Outbox 패턴](/system-design/transactional-outbox.md)
- [Inbox와 소비자 중복 제거](/system-design/inbox-deduplication.md)
