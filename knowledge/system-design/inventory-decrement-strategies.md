---
type: CS Concept
title: 재고 차감 전략 (조건부 UPDATE, 캐시 원자 연산, 예약 행 풀)
description: 남은 수량 하나를 동시 요청에서 지키는 방법들로, 판단을 데이터베이스 안으로 옮기는 조건부 UPDATE를 기준으로 캐시 원자 연산과 예약 단위 행 풀의 얻고 잃는 것을 비교한다.
tags: [system-design, inventory, concurrency, transaction, cache]
difficulty: hard
frequency: high
course: techcourse-system-design-basics
course_step: "2-3"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

재고 차감은 여러 요청이 같은 수량을 동시에 줄일 때 마지막 한 개를 한 요청만 가져가게 하는 문제이며, 판매 확정은 언제나 트랜잭션을 보장하는 데이터베이스에서 한다.

# 핵심 개념

- **흔한 실수: 읽고 판단하고 쓰기** - SELECT로 1을 읽고, 애플리케이션이 1 > 0이라 판단하고, 0을 저장한다. 두 요청이 동시에 하면 둘 다 성공해 **갱신 손실(lost update)** 이 생긴다.
- **조건부 UPDATE**: 조건과 증감을 한 문장에 담아 판단을 DB 안으로 옮긴다.

```sql
UPDATE inventory SET stock = stock - 1
 WHERE sku = 'A' AND stock >= 1
```

  - 바뀐 행 1개면 성공, 0개면 재고 없음으로 거절(예약 API라면 409).
  - 같은 행을 바꾸려는 두 번째 요청은 첫 번째가 끝날 때까지 기다렸다가 바뀐 값으로 조건을 다시 확인한다.
  - 예약 모델이라면 `SET reserved = reserved + 1 WHERE ... AND on_hand - reserved >= 1`.
- **조건부 UPDATE 주의점**
  - 격리 수준에 따라 다르다. PostgreSQL READ COMMITTED는 커밋을 기다렸다가 조건을 재확인하지만, REPEATABLE READ는 직렬화 실패로 끝날 수 있어 애플리케이션이 재시도해야 한다.
  - 애플리케이션 서버 안의 잠금으로는 막을 수 없다. 서버가 두 대만 되어도 다른 서버는 그 잠금을 모른다.
  - 여러 상품을 잡을 때는 항상 같은 순서(예: 창고 id, SKU 순)로 잠가 교착 상태를 피한다.
- **분산 캐시 원자 연산**: Redis는 키 하나의 명령을 차례로 처리하므로 DECR(1 줄이고 결과 반환, 음수면 되돌리고 거절)이나 Lua 스크립트로 확인과 차감을 원자적으로 할 수 있다.
  - 하지만 캐시를 **기준 데이터**로 삼으면 안 된다. 캐시와 DB는 하나의 트랜잭션으로 묶이지 않는다.
  - 캐시를 먼저 빼고 DB 기록 전에 서버가 죽으면: 팔지 않은 재고가 캐시에서만 사라져 남은 재고를 못 판다.
  - DB에 먼저 기록하면: 캐시가 재고가 있다고 잘못 알려도 DB의 조건부 UPDATE가 초과 판매를 막는다.
  - 캐시 장애 교체 시 복제가 덜 된 예전 값으로 돌아가는 일도 있다.
  - 그래서 캐시는 앞단에서 요청을 거르는 데만 쓰고, 주기적으로 DB 값으로 다시 맞춘다. 캐시가 죽으면 DB로 보내되 요청 수를 제한한다.
- **예약 단위 행 풀**: 예약 가능한 단위 하나를 행 하나로 만든 유한한 풀에서 `SELECT ... FOR UPDATE SKIP LOCKED`로 구매자마다 다른 행을 잠근다. Shopify가 Redis 카운터에서 MySQL로 옮긴 사례. 옮긴 이유는 속도보다 **원자성**(예약과 원장 기록을 한 트랜잭션). 대신 행이 떨어지면 실제 재고가 남아도 보충 전까지 실패하고, 보충 작업을 따로 운영해야 한다.
- **정리**

| 방법 | 얻는 것 | 잃는 것 |
| --- | --- | --- |
| DB 조건부 UPDATE | 정확성 | 인기 상품의 행 하나에 잠금이 몰린다 |
| 분산 캐시 원자 연산 | 속도(앞단에서 빠르게 거름) | DB와 한 트랜잭션이 아니라 값이 어긋날 수 있다 |
| [샤디드 카운터](/system-design/sharded-counter.md) | 처리량 | 마지막 몇 개가 매진으로 보일 수 있다 |
| 예약 단위 행 풀 | 원자성(예약 + 원장) | 행이 떨어지면 보충 전까지 예약 실패 |

- **규모 감각**: 일반 상품은 조건부 UPDATE 하나면 된다. 행 하나가 잠금을 2ms 쥐면 초당 약 500건이 한계이므로, 초당 수천 건이 몰리는 인기 상품에만 추가 장치를 쓴다.

# 면접 단골 질문

- Q: 두 요청이 남은 수량 1을 동시에 읽고 각자 0을 저장했습니다. 이 현상은?
  - 포인트: 정답 갱신 손실. 교착 상태(서로 잠금 대기), 팬텀 읽기(없던 행 등장), 캐시 스탬피드(캐시가 비는 순간 DB로 몰림)와 구분. 조건부 UPDATE로 막음.
- Q: 캐시의 원자 연산으로 재고를 빼도 판매 확정은 DB에서 하는 이유는?
  - 포인트: 캐시와 DB는 한 트랜잭션으로 묶이지 않아 중간 실패 시 값이 어긋남. 캐시도 원자 연산은 지원하므로 "원자 연산이 없어서"는 오답.
- Q: 마지막 한 개에 예약 두 건이 동시에 들어오면 어떻게 한 건만 성공하나요?
  - 포인트: 조건부 UPDATE를 DB가 같은 행에서 차례로 처리, 바뀐 행 0이면 409.
- Q: 서버 코드에 synchronized나 락을 걸면 안 되나요?
  - 포인트: 서버가 여러 대면 무의미. 수량이 DB에 있으면 동시성도 DB에서 막음.
- Q: 인기 상품 하나에 초당 수천 건이 몰리면?
  - 포인트: 행 하나 처리량 어림(2ms → 500건/s), 먼저 잠금 대기가 병목인지 측정, 요청 수 제한/캐시 앞단/샤디드 카운터/행 풀 비교. SKU 샤딩은 소용없음(쓰기가 여전히 행 하나).

# 헷갈리는 점 / 함정

- 캐시를 먼저 빼느냐 DB에 먼저 쓰느냐는 어긋나는 방향만 바꿀 뿐, 어긋날 수 있다는 사실은 그대로다.
- 전체 SKU를 샤딩해도 인기 상품 하나의 행 경합은 줄지 않는다.
- REPEATABLE READ에서 조건부 UPDATE가 직렬화 실패를 낼 수 있으므로 재시도 로직이 필요하다. 쓰는 DB와 격리 수준에서 실제 동작을 확인한다.
- 샤디드 카운터나 행 풀도 초과 판매는 막지만 "있는데 매진"을 만들 수 있다.

# 관련 개념

- [읽기 이상과 갱신 손실](/database/concurrency-anomalies.md)
- [격리 수준과 InnoDB 구현](/database/isolation-levels.md)
- [낙관적 잠금과 비관적 잠금](/database/optimistic-and-pessimistic-locking.md)
- [트랜잭션 교착 상태](/database/transaction-deadlock.md)
- [Redis의 자료구조와 실행 모델](/database/redis.md)
- [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md)
- [샤디드 카운터](/system-design/sharded-counter.md)
- [일관성 모델](/system-design/consistency-models.md)
- [재고 관리 사례](/system-design/case-inventory-reservation.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 3단계 "데이터베이스와 분산 캐시, 샤디드 카운터" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=502 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/03-database-distributed-cache-sharded-counter.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 5단계 "재고 관리 풀이와 Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=504 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/05-inventory-solution-deep-dive.md)
[3] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 7단계 "2주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=515 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/07-week-2-answers.md)
