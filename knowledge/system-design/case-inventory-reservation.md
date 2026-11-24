---
type: CS Concept
title: 사례 - 온라인 쇼핑몰 재고 관리
description: 없는 물건을 팔지 않는다는 불변식을 조건부 UPDATE, 예약 행 잠금, 요청 키로 지키고, 인기 상품은 Rate Limiter와 캐시 앞단으로 보호하는 재고 예약 시스템 설계.
tags: [system-design, case-study, inventory, reservation]
difficulty: hard
frequency: high
course: techcourse-system-design-basics
course_step: "2-5"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

재고 관리 시스템은 SKU와 창고별 수량을 예약, 확정, 해제로 다루며 "초과 판매 0건"을 지키고, 판매 확정은 데이터베이스 한 곳에서만 한다.

# 핵심 개념

## 먼저 물어볼 질문과 기본 가정

| 질문 | 답이 없을 때의 가정 |
| --- | --- |
| SKU 전체로 셀까, 창고별로 셀까? | SKU와 창고별 |
| 초과 판매를 나중에 수습해도 되나? | 원칙적으로 안 된다 |
| 재고는 언제 잡나? | 결제 시작 때 잡고 결제가 끝나면 확정 |
| 재고가 바뀌는 경우는? | 입고, 출고, 반품, 조정, 창고 간 이관 |
| 목록과 검색에도 실시간 재고? | 품절 여부만 거의 실시간, 수량은 대략 |
| 지연과 부하는? | 예약 p99 50ms, 인기 상품 하나에 초당 수천 건 |

## 요구사항

- 기능: (1) 살 수 있는지 조회 (2) 수량 예약, 결제 결과에 따라 확정 또는 해제 (3) 입고, 반품, 조정 반영.
- 범위 밖: 결제 승인(결제 시스템이 맡고 결과만 받음), 배송(판매 확정 뒤의 일), 상품 검색(품절 표시만 받아 씀).
- 비기능: 초과 판매 0건 / 예약 p99 50ms / 인기 상품 하나에 초당 수천 건 / 품절 표시는 5초까지 늦어도 되지만 수량 확보는 늦어도 틀려도 안 된다.
- 어림: 한 건이 행 잠금을 2ms 쥐면 행 하나는 초당 약 500건. 인기 상품은 행 하나로 못 받으니 따로 대비한다.

## Core Entities와 API

| Entity | 뜻 |
| --- | --- |
| InventoryItem | SKU, 창고별 가진 수량(on_hand)과 예약된 수량(reserved). 팔 수 있는 수량 = on_hand − reserved |
| Reservation | 주문 하나를 위해 유효기간 동안 잡아 둔 품목과 수량 |
| StockMovement | 입고, 출고, 반품, 조정 등 재고가 바뀐 근거(원장) |

| API | 응답의 뜻 |
| --- | --- |
| GET /inventory/availability | 조회 시점의 가용 상태. 예약 성공 약속이 아니다 |
| POST /inventory/reservations (주문 id, 품목, 수량, 요청 키) | 201 + reservation_id, 만료 시각. 하나라도 모자라면 409 |
| POST /inventory/reservations/{id}/confirm | 확정됨. 다시 확정해도 처음 결과 |
| DELETE /inventory/reservations/{id} | 해제됨. 이미 해제면 그 결과. 확정된 예약은 반품으로 처리 |
| POST /inventory/adjustments (변동 id, 증감, 근거) | 원장 기록됨. 같은 변동 id는 한 번만 |

- 출발점: 조회와 예약이 약속하는 것이 다르다. 409가 오면 화면에 "방금 품절"과 다른 창고, 입고 알림을 보여 준다.
- 상태 전이: 예약하면 reserved 증가 / 확정하면 on_hand와 reserved 함께 감소 + 출고 원장 / 해제하면 reserved 감소.

## HLD

- 재고 API 서버 + SQL DB 하나에서 시작. 예약(재고 행 조건 확인, reserved 증가, 예약 행 생성)을 한 트랜잭션으로.
- 품절 표시 캐시: 목록과 검색의 조회를 DB에서 떼어 냄. API 서버가 갱신하고 몇 초짜리 TTL로 놓친 갱신을 바로잡음. 힌트일 뿐 판매 확정 근거가 아니다.
- 만료 워커(비동기): 결제 중 앱이 꺼져 남은 예약을 정리. API와 같은 상태 전이 규칙을 따른다.

## Deep Dive 1: 불변식 지키기

- 불변식: `0 ≤ reserved ≤ on_hand`, 예약은 CONFIRMED나 RELEASED 하나로만 끝난다.

| 장면 | 불변식을 지키는 장치 |
| --- | --- |
| 마지막 한 개에 동시 예약 두 건 | 조건부 UPDATE (`on_hand - reserved >= 1`일 때만 reserved 증가). 같은 행을 차례로 처리해 한 건만 성공, 나머지는 바뀐 행 0이라 409 |
| 결제 성공과 예약 만료가 동시에 | 둘 다 예약 행을 잠그고 상태와 만료 시각을 다시 확인한 뒤 재고 행과 함께 바꿈. 늦게 온 쪽은 바뀐 상태를 보고 물러남 |
| 응답이 사라져 같은 요청 재전송 | 요청 키에 유일 제약. 두 번째 저장이 실패하고 처음 결과를 돌려줌 |

- 이미 해제된 예약에 결제 성공이 늦게 오면 재고를 임의로 다시 빼지 않고, 재고를 새로 잡거나 결제를 취소하는 흐름으로 보낸다.
- 여러 품목은 항상 같은 순서(창고 id, SKU)로 잠가 교착 상태를 피한다.

## Deep Dive 2: 인기 상품

- 먼저 잠금 대기가 진짜 병목인지 측정한다. SKU 샤딩은 소용없다.
- 대안: 요청 수 제한(DB 보호, 거절 사용자 발생) / 분산 캐시 앞단(빠른 거름, 값 어긋남) / 샤디드 카운터(처리량, 있는데 매진) / 예약 행 풀(원자성, 보충 필요).
- 예약 유효기간: 결제 완료 시간 p99에 여유를 더해(예: 10분) 시작하고 운영 데이터로 조정. 짧으면 정상 주문이 취소되고, 길면 재고가 묶인다.
- 변형(가게마다 하루 30개 한정 메뉴): 규모가 작고 가게별로 행이 나뉘어 경합이 거의 없으니 조건부 UPDATE 하나면 충분. 샤디드 카운터, 캐시 앞단, 행 풀은 필요 없고 매일 수량을 30으로 되돌리는 작업이 생긴다.

## 최종 설계와 평가

- 구성: 사용자 → Rate Limiter → 로드 밸런서 → 재고 API 서버(2중화) → SQL DB(2중화), 품절 표시 캐시, 인기 상품 캐시 / 비동기: 만료 워커, 원장 대사 작업 → SQL DB.
- 인기 상품 캐시는 남은 수량을 먼저 줄여 보고 매진 뒤 요청을 409로 돌려보낸다. 예약이 만료, 해제되면 DB와 함께 되돌린다.
- 원장 대사(reconciliation): 원장의 변동 기록을 더해 현재 수량과 맞춰 보고, 어긋나면 원장 기준으로 다시 계산.
- Deep Dive 1의 장치(조건부 UPDATE, 행 잠금, 유일 제약)는 모두 DB 안에서 일어나 그림에 새 상자로 나타나지 않는다.

| 구성 | 직렬 곱 (Rate Limiter, LB, API, DB, 캐시 2개 = 6장. 워커와 대사는 비동기라 제외) | 연간 다운타임 |
| --- | --- | --- |
| 2중화 전 | 0.9999² × 0.999⁴ = 99.5807% | 약 36.7시간 |
| API, DB 2중화 | 0.9999² × 0.999999² × 0.999² = 99.7799% | 약 19.3시간 |
| 두 캐시까지 2중화 | 99.9796% | 약 1.8시간 |

- 더 나은 방법: 두 캐시를 필수 경로에서 빼기. 품절 표시 캐시가 죽으면 표시를 숨기고 예약 결과로 판단, 인기 상품 캐시가 죽으면 DB로 보내고 Rate Limiter가 버틸 만큼만 들여보냄.
- 캐시 실습: 초당 5,000건 중 95%를 캐시가 거르면 DB에는 250건(없으면 5,000건). 캐시 카드가 늘어 곱은 99.7801% → 99.6804%로 내려간다. DB가 초당 1,000건까지면 Rate Limiter는 여유를 두고 약 800건. 막힌 사용자에게는 매진이 아니라 429 + Retry-After나 대기열 화면.

| 요구사항 | 장치 | 배포 전 확인 |
| --- | --- | --- |
| 초과 판매 0건 | 조건부 UPDATE | 재고 100개에 동시 예약 1만 건, 성공 수량과 예약 합계 대조 |
| 중복 확정/해제 없음 | 행 잠금, 요청 키 | 결제 콜백, 만료 워커, 사용자 취소를 순서 섞어 실행 |
| p99 50ms | 인기 상품 캐시 | 일반/인기 상품 따로, 잠금 대기 포함 |
| 초당 수천 건 | Rate Limiter, 인기 상품 캐시 | 한 상품에 초당 5,000건, DB 도달량 확인 |
| 품절 표시 5초 | 짧은 TTL | 재고 0 이후 표시 변경까지 시간 측정 |

- 트레이드오프: 수량 확보는 강한 일관성, 품절 표시는 최종 일관성. 캐시는 지연을 줄이지만 맞는 값은 언제나 DB에 있다.

# 면접 단골 질문

- Q: 재고 관리 시스템을 설계해 보세요. 무엇부터 물어보시겠어요?
  - 포인트: 세는 단위(SKU, 창고), 초과 판매 허용 여부, 재고를 잡는 시점, 재고 변동 종류, 표시 신선도, 지연과 부하. 답이 없으면 가정을 세움.
- Q: on_hand와 reserved를 왜 나누나요?
  - 포인트: 결제 중인 주문이 잡은 수량은 아직 안 팔렸지만 남에게 팔아도 안 됨. 팔 수 있는 수량 = on_hand − reserved.
- Q: 결제 성공 요청이 왔는데 그 예약은 방금 만료 워커가 해제했습니다. 어떻게 처리하나요?
  - 포인트: 재고를 임의로 다시 빼지 않고 새로 잡거나 결제 취소 흐름. 다시 빼거나 예약을 되살리면 초과 판매, 그냥 성공 응답이면 돈만 받은 주문.
- Q: 세 장면(동시 예약, 확정/만료 경합, 재시도)에서 불변식이 어떻게 지켜지나요?
  - 포인트: 장치 이름(조건부 UPDATE, 예약 행 잠금 후 재확인, 요청 키 유일 제약)과 늦게 온 쪽이 무엇을 보고 물러나는지.
- Q: 최종 설계의 가용성을 계산하고 가장 약한 카드를 다뤄 보세요.
  - 포인트: 곱에 넣는 6장과 빼는 2장 구분, 2중화는 1 − (1 − a)², 가장 약한 카드는 두 캐시, 2중화 또는 필수 경로에서 빼기.
- Q: 하루 30개 한정 메뉴로 바뀌면?
  - 포인트: 규모가 작으면 장치를 뺀다. 조건부 UPDATE 하나 + 일일 리셋 작업.

# 헷갈리는 점 / 함정

- 품절 표시 캐시를 API 서버와 DB 사이에 그리면 캐시 값으로 판매를 확정하는 구조가 된다. 캐시는 곁에 둔다.
- 만료 워커를 어디서도 화살표로 잇지 않으면 캔버스에서 끊긴 구간이 남는다. 사용자 요청에서 시작하지 않는 구성요소는 만들거나 깨우는 쪽에서 잇는다.
- Rate Limiter와 인기 상품 캐시는 동기 경로에 있어 곱에 들어간다. 빼먹기 쉽다.
- 자주 놓치는 것: on_hand/reserved 미분리, 만료 워커 없음, 재시도 중복 미방지, 캐시 값으로 판매 확정.
- 막힌 사용자에게 "매진"을 보여 주면 안 된다. 재고는 남아 있다.

# 관련 개념

- [재고 차감 전략](/system-design/inventory-decrement-strategies.md)
- [사례: 배달 앱 주문 접수 시스템](/system-design/case-order-intake.md)
- [샤디드 카운터](/system-design/sharded-counter.md)
- [일관성 모델](/system-design/consistency-models.md)
- [원격 호출의 실패와 재시도](/system-design/remote-call-failures.md)
- [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md)
- [배포 후 상태 확인과 되돌리기](/system-design/deployment-health-and-rollback.md)
- [빌딩 블록](/system-design/building-blocks.md)
- [Core Entities](/system-design/core-entities.md)
- [시스템 설계 API](/system-design/system-design-api.md)
- [멱등성 키와 중복 요청 방지](/database/idempotency.md)
- [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 4단계 "재고 관리 문제 풀기" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=503 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/04-inventory-problem.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 5단계 "재고 관리 풀이와 Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=504 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/05-inventory-solution-deep-dive.md)
[3] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 3단계 "데이터베이스와 분산 캐시, 샤디드 카운터" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=502 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/03-database-distributed-cache-sharded-counter.md)
[4] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 7단계 "2주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=515 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/07-week-2-answers.md)
