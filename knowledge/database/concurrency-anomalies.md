---
type: CS Concept
title: 읽기 이상과 갱신 손실
description: 동시성 이상은 다른 트랜잭션과의 간섭으로 관찰한 값이나 변경 결과가 기대와 달라지는 현상이다.
tags: [database, concurrency-anomalies]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

동시성 이상은 다른 트랜잭션과의 간섭으로 관찰한 값이나 변경 결과가 기대와 달라지는 현상이다.

# 핵심 개념

| 현상 | 의미 |
|---|---|
| Dirty Read | 다른 트랜잭션의 미커밋 변경을 읽음 |
| Non-repeatable Read | 같은 행을 다시 읽으면 커밋된 수정 등으로 값이 달라짐 |
| Phantom Read | 같은 조건의 반복 조회에서 해당 행 집합이 달라짐 |
| Lost Update | 이전 값을 읽어 계산한 변경이 다른 수정에 의해 덮어써짐 |

- 미커밋 값을 읽고 작업한 뒤 상대가 롤백하면 취소된 정보를 바탕으로 결과를 만들 수 있다.
- 두 작업이 잔액 100을 읽고 110, 120을 각각 저장하면 증가분 하나를 잃을 수 있다.
- 단일 `SET point = point + 10`과 애플리케이션에서 과거 값을 계산해 `SET point = 110`으로 저장하는 것은 다르다.

# 면접 단골 질문

- Q: 갱신 손실은 왜 UPDATE의 잠금만으로 항상 방지되지 않나요?
  - 포인트: 수정은 직렬화돼도 앞선 읽기와 계산은 보호되지 않을 수 있음.

# 헷갈리는 점 / 함정

- 팬텀은 같은 행 값의 변화와 구분한다. 격리 수준을 지정하는 것만으로 모든 갱신 손실을 방지한다고 단정하지 않는다.

# 관련 개념

- [격리 수준과 InnoDB 구현](/database/isolation-levels.md)
- [공유 잠금과 배타 잠금](/database/database-locks.md)
- [낙관적 잠금과 비관적 잠금](/database/optimistic-and-pessimistic-locking.md)
- [MVCC와 스냅샷 읽기](/database/mvcc.md)
- [멱등성 키와 중복 요청 방지](/database/idempotency.md)
- [재고 차감 전략 (조건부 UPDATE, 캐시 원자 연산, 예약 행 풀)](/system-design/inventory-decrement-strategies.md)
