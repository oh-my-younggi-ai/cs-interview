---
type: CS Concept
title: 트랜잭션 교착 상태
description: 트랜잭션 교착 상태는 서로 보유한 잠금을 순환해서 기다려 진행하지 못하는 상태다.
tags: [database, transaction-deadlock]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

트랜잭션 교착 상태는 서로 보유한 잠금을 순환해서 기다려 진행하지 못하는 상태다.

# 핵심 개념

- A가 행 1을 잠그고 행 2를 기다리며, B가 행 2를 잠그고 행 1을 기다리면 순환 대기가 생긴다.
- DBMS는 교착을 감지해 한 트랜잭션을 롤백하여 해소할 수 있다. 애플리케이션은 해당 작업의 재시도를 설계한다.
- 관련 잠금 획득 순서를 통일하여 순환 대기를 줄인다.
- 짧은 트랜잭션, 적절한 인덱스, 필요한 데이터만 잠그는 설계로 충돌을 줄인다.
- 타임아웃은 대기의 상한이고 교착 감지와 동일한 개념은 아니다.

# 면접 단골 질문

- Q: 잠금 순서를 통일하면 왜 교착을 줄이나요?
  - 포인트: 같은 자원들에 대한 순환 대기 방지, 대기 자체는 남음.

# 헷갈리는 점 / 함정

- 애플리케이션에서 보이는 행 순서만 맞춰도 내부 잠금 전체 순서가 동일하다고 단정하지 않는다.

# 관련 개념

- [공유 잠금과 배타 잠금](/database/database-locks.md)
- [낙관적 잠금과 비관적 잠금](/database/optimistic-and-pessimistic-locking.md)
- [교착 상태](/operating-systems/deadlock.md)
- [재고 차감 전략 (조건부 UPDATE, 캐시 원자 연산, 예약 행 풀)](/system-design/inventory-decrement-strategies.md)
