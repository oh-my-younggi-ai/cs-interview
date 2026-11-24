---
type: CS Concept
title: 격리 수준과 InnoDB 구현
description: 격리 수준은 동시성 보장 범위를 정하며 InnoDB는 스냅샷과 잠금으로 각 수준을 구현한다.
tags: [database, isolation-levels]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

격리 수준은 동시성 보장 범위를 정하며 InnoDB는 스냅샷과 잠금으로 각 수준을 구현한다.

# 핵심 개념

| SQL 표준 수준 | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | 허용 가능 | 허용 가능 | 허용 가능 |
| READ COMMITTED | 방지 | 허용 가능 | 허용 가능 |
| REPEATABLE READ | 방지 | 방지 | 허용 가능 |
| SERIALIZABLE | 방지 | 방지 | 방지 |

- InnoDB 기본은 REPEATABLE READ다. 일반 SELECT는 보통 첫 일관된 읽기의 스냅샷을 반복 사용한다.
- READ COMMITTED의 일반 읽기는 문장마다 새 스냅샷을 사용하여 조회 사이에 커밋된 변경이 보일 수 있다.
- InnoDB REPEATABLE READ의 일반 반복 읽기는 같은 스냅샷으로 새 행을 보지 않는다. 잠금 범위 읽기는 넥스트 키 잠금 등으로 삽입을 제한한다.
- 잠금 읽기와 쓰기는 최신 상태를 대상으로 하므로 스냅샷 읽기와 섞을 때 보이는 상태가 다를 수 있다.
- SERIALIZABLE은 어떤 직렬 실행과 동등한 결과를 보장한다. 전체 DB를 단일 잠금으로 막는 방식이라는 뜻은 아니다.
- 높은 격리의 비용은 잠금 대기, 충돌과 재시도 등 구현에 따라 달라진다.

# 면접 단골 질문

- Q: 표준 REPEATABLE READ와 InnoDB의 차이는 무엇인가요?
  - 포인트: 표준 허용 현상과 구현의 추가 보장, 스냅샷 읽기와 잠금 읽기 구분.

# 헷갈리는 점 / 함정

- 스냅샷을 무조건 트랜잭션 시작 시점으로 외우지 않는다. 격리 수준 이름이 같아도 DBMS별 구현은 다르다.

# 관련 개념

- [읽기 이상과 갱신 손실](/database/concurrency-anomalies.md)
- [MVCC와 스냅샷 읽기](/database/mvcc.md)
- [넥스트 키 잠금](/database/next-key-lock.md)
- [공유 잠금과 배타 잠금](/database/database-locks.md)
- [트랜잭션과 ACID](/database/transaction.md)
- [재고 차감 전략 (조건부 UPDATE, 캐시 원자 연산, 예약 행 풀)](/system-design/inventory-decrement-strategies.md)

# Citations

[MySQL 8.4 격리 수준](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
