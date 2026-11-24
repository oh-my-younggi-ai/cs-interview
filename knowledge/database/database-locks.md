---
type: CS Concept
title: 공유 잠금과 배타 잠금
description: 공유 잠금은 읽기를 보호하고 배타 잠금은 수정을 보호하며 호환 여부에 따라 대기한다.
tags: [database, database-locks]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

공유 잠금은 읽기를 보호하고 배타 잠금은 수정을 보호하며 호환 여부에 따라 대기한다.

# 핵심 개념

| 기존 잠금 | 다른 트랜잭션 S 요청 | 다른 트랜잭션 X 요청 |
|---|---|---|
| S | 호환 | 충돌 |
| X | 충돌 | 충돌 |

- S는 Shared, X는 Exclusive다. 읽기끼리는 함께 보호할 수 있지만 수정은 다른 잠금과 충돌한다.
- 행이나 테이블 등 잠금 범위와, S/X 같은 잠금 모드는 다른 구분이다.
- InnoDB의 UPDATE는 수정에 배타 잠금을 사용한다. 실제 잠금 범위는 조건, 인덱스와 격리 수준에 따라 달라진다.
- MVCC의 일반 스냅샷 SELECT는 S를 걸지 않고 이전 버전을 읽을 수 있으므로 X가 모든 읽기를 막는 것은 아니다.
- UPDATE가 순서대로 실행돼도 이전 SELECT와 애플리케이션 계산이 자동 보호되지는 않는다.

# 면접 단골 질문

- Q: X 잠금이 있으면 모든 SELECT가 대기하나요?
  - 포인트: 잠금 읽기와 MVCC 비잠금 읽기 구분.

# 헷갈리는 점 / 함정

- UPDATE 사용만으로 모든 동시성 문제가 해결되지 않는다. 잠금 범위를 무조건 결과 행 수와 같다고 가정하지 않는다.

# 관련 개념

- [MVCC와 스냅샷 읽기](/database/mvcc.md)
- [넥스트 키 잠금](/database/next-key-lock.md)
- [읽기 이상과 갱신 손실](/database/concurrency-anomalies.md)
- [낙관적 잠금과 비관적 잠금](/database/optimistic-and-pessimistic-locking.md)
- [트랜잭션 교착 상태](/database/transaction-deadlock.md)
- [격리 수준과 InnoDB 구현](/database/isolation-levels.md)
- [분산 태스크 스케줄러](/system-design/distributed-task-scheduler.md)

# Citations

[InnoDB SQL별 잠금](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html)
