---
type: CS Concept
title: 낙관적 잠금과 비관적 잠금
description: 낙관적 방식은 수정 충돌을 검출하고 비관적 방식은 먼저 잠금을 확보하여 경쟁을 제어한다.
tags: [database, optimistic-and-pessimistic-locking]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

낙관적 방식은 수정 충돌을 검출하고 비관적 방식은 먼저 잠금을 확보하여 경쟁을 제어한다.

# 핵심 개념

| 방식 | 원리 | 비용 |
|---|---|---|
| 낙관적 | 읽은 버전과 수정 시 버전을 비교해 충돌 검출 | 충돌 시 실패 처리나 재시도 |
| 비관적 | 작업 전 DB 잠금을 확보하고 유지 | 대기, 연결 점유, 교착 가능 |

- 충돌이 드물 때 낙관적 방식은 긴 잠금 점유를 줄일 수 있다.
- 버전 조건으로 UPDATE하고 수정 행 수를 확인하는 등의 검사가 필요하다.
- 비관적 방식은 충돌이 많거나 먼저 보호할 필요가 있을 때 고려하지만 트랜잭션을 짧게 유지해야 한다.
- 낙관적 방식도 실제 DB 쓰기 단계에서 내부 잠금을 사용한다.

# 면접 단골 질문

- Q: 낙관적 잠금과 비관적 잠금은 언제 선택하나요?
  - 포인트: 충돌 빈도, 재시도 가능성, 잠금 점유 비용과 업무 요구.

# 헷갈리는 점 / 함정

- 낙관적 잠금은 충돌을 무시하거나 모든 DB 잠금이 없다는 뜻이 아니다.

# 관련 개념

- [공유 잠금과 배타 잠금](/database/database-locks.md)
- [읽기 이상과 갱신 손실](/database/concurrency-anomalies.md)
- [트랜잭션 교착 상태](/database/transaction-deadlock.md)
- [JPA 낙관적 락과 비관적 락](/jpa/jpa-locking.md)
- [재고 차감 전략 (조건부 UPDATE, 캐시 원자 연산, 예약 행 풀)](/system-design/inventory-decrement-strategies.md)
- [리스와 펜싱 토큰](/system-design/lease-and-fencing-token.md)
