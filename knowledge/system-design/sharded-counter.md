---
type: CS Concept
title: 샤디드 카운터
description: 쓰기가 몰리는 값 하나를 여러 조각(키)으로 나눠 경합을 흩어 처리량을 높이되, 바닥 무렵 남은 수량이 매진으로 보일 수 있는 구조.
tags: [system-design, scalability, counter, contention]
difficulty: medium
frequency: medium
course: techcourse-system-design-basics
course_step: "2-3"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

샤디드 카운터는 좋아요 수나 재고처럼 한 값에 쓰기가 몰릴 때 그 값을 여러 조각으로 나눠 경합을 여러 곳으로 흩는 빌딩 블록이다.

# 핵심 개념

- **동작**: 재고 10,000개를 키 100개에 100개씩 나누고, 요청마다 키 하나를 무작위로 골라 거기서 뺀다. 경합이 100곳으로 흩어져 처리량이 오른다.
- **바닥 문제**: 재고가 거의 바닥나면 남은 몇 개가 여러 키에 흩어진다. 고른 키가 비면 다른 키를 몇 번 더 찾지만, 못 찾으면 실제로 남아 있는데 매진으로 보인다.
  - 예: 키 100개 중 세 개에만 1이 남으면 무작위로 세 번 찾아도 열에 아홉은 빈 키만 만난다.
- **재집계 단계**: 남은 합계가 기준 아래로 내려가면 조각을 하나로 다시 모은다.
- **판매 확정은 여전히 DB**: 키를 나눠도 캐시와 DB가 한 트랜잭션으로 묶이지 않는 것은 그대로다.
- **얻는 것과 잃는 것**: 처리량을 얻고, 마지막 몇 개에서 "있는데 매진"을 잃는다. 예약 단위 행 풀과 잃는 것이 비슷하다(둘 다 초과 판매는 막지만 남은 재고가 매진으로 보일 수 있다).
- **언제 쓰나**: 값 하나에 쓰기가 실제로 몰리는 경우에만. 쓰기가 몰리지 않는 P0에는 고르지 않는다.

# 면접 단골 질문

- Q: 재고 10,000개를 키 100개에 나눈 샤디드 카운터에 대해 맞는 것을 모두 고르세요.
  - 포인트: 정답 세 개 - 쓰기 경합이 흩어져 처리량이 오른다 / 바닥날 무렵 남아 있는데 매진으로 보일 수 있다 / 합계가 기준 아래면 조각을 다시 모으는 단계가 필요하다. 오답: "키를 나누면 DB 없이도 판매를 확정할 수 있다".
- Q: 좋아요 수에 샤디드 카운터를 쓰면 읽기는 어떻게 하나요?
  - 포인트: 조각들을 합산해 읽음. 합산 비용과 정확도 트레이드오프. (원문 밖 보충: 읽기용 합계를 주기적으로 캐싱하기도 한다)
- Q: 샤디드 카운터 대신 다른 대안으로 바꿀 조건은?
  - 포인트: 매진 오판이 사용자 경험에 치명적이거나, 예약과 원장을 한 트랜잭션으로 묶어야 하면 행 풀이나 조건부 UPDATE + 요청 수 제한.

# 헷갈리는 점 / 함정

- 샤딩은 경합을 흩는 것이지 정합성을 높이는 것이 아니다.
- 전체 SKU를 샤딩하는 것(데이터 파티셔닝)과 값 하나를 조각내는 샤디드 카운터는 다르다. 인기 상품 하나의 경합은 SKU 샤딩으로 줄지 않는다.

# 관련 개념

- [재고 차감 전략](/system-design/inventory-decrement-strategies.md)
- [파티셔닝, 샤딩과 확장](/database/partitioning-and-sharding.md)
- [빌딩 블록](/system-design/building-blocks.md)
- [재고 관리 사례](/system-design/case-inventory-reservation.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 3단계 "데이터베이스와 분산 캐시, 샤디드 카운터" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=502 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/03-database-distributed-cache-sharded-counter.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 7단계 "2주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=515 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/07-week-2-answers.md)
