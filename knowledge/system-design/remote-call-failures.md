---
type: CS Concept
title: 원격 호출의 실패와 재시도
description: 원격 호출은 응답이 없을 때 요청 유실, 처리 중 장애, 응답 유실을 구분할 수 없으므로 재시도는 멱등성과 함께 설계해야 한다.
tags: [system-design, rpc, retry, idempotency, availability]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "2-2"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

원격 호출(RPC)은 함수 호출처럼 보이게 만든 추상화지만 사이에 네트워크가 있어서 느리고, 일부만 실패하며, 응답이 없을 때 무엇이 실패했는지 호출자가 알 수 없다.

# 핵심 개념

- **추상화**: 속사정(디스크 배치, 인덱스, 동시 수정 순서)을 감추고 쓰는 법만 내놓는 것. 데이터베이스 질의와 RPC 모두 추상화다.
- **로컬 호출에는 없던 네트워크 문제 세 가지**: 느리다, 일부만 실패한다, 보낸 순서대로 도착한다는 보장이 없다.
- **느림은 계산할 수 있다**: 동기 원격 호출의 지연은 그대로 사용자의 대기 시간에 더해진다. 그래서 연결마다 지연을 따로 따진다([지연 시간 예산](/system-design/latency-budget.md)).
- **응답 없음의 세 경우** (호출자에게는 모두 똑같이 "응답 없음"으로 보인다)

| 경우 | 다시 보내면 |
| --- | --- |
| 요청이 서버에 닿기 전에 사라짐 | 다시 보내야 한다 |
| 서버가 처리하다 죽음 | 상황에 따라 다르다 |
| 처리는 끝났는데 응답만 사라짐 | 다시 보내면 주문이 두 번 생긴다 |

- **해결: 멱등성** - 같은 요청을 몇 번 보내도 결과는 한 번만 남게 만든다.
  - API 수준: 좋아요를 PUT으로 정의(같은 상태로 덮어씀).
  - 요청 키 + 유일 제약: 재고 예약에서 같은 키의 두 번째 저장이 실패하고 처음 결과를 돌려준다.
  - 메시지 수준: 소비자의 [inbox 중복 제거](/system-design/inbox-deduplication.md).
- **기다림의 상한**: 응답이 안 올 때를 대비해 타임아웃을 두고, 실패가 이어지는 상대에게는 서킷 브레이커로 한동안 요청을 보내지 않는다([실패 모델](/system-design/failure-models.md)).

# 면접 단골 질문

- Q: 주문 요청을 보냈는데 몇 초가 지나도 응답이 없습니다. 클라이언트가 그냥 다시 보내도 되나요?
  - 포인트: 응답 없음의 세 경우를 구분할 수 없음, 응답만 사라진 경우 재전송하면 중복 주문, 요청 키와 유일 제약으로 멱등하게 만든 뒤 재시도.
- Q: RPC가 로컬 함수 호출과 다른 점은?
  - 포인트: 지연, 부분 실패, 순서 보장 없음. 추상화가 네트워크를 감추지만 실패까지 감추지는 못함.
- Q: 동기 원격 호출을 하나 더 추가하면 무엇이 달라지나요?
  - 포인트: 지연이 더해지고, 경로에 장애 지점이 하나 늘어 직렬 가용성이 내려감.

# 헷갈리는 점 / 함정

- 타임아웃이 났다고 서버가 처리하지 않은 것은 아니다. "실패"가 아니라 "모름"이다.
- 재시도만 추가하고 멱등성을 빼먹으면 장애 대응이 오히려 중복 처리를 만든다.
- 멱등성은 클라이언트가 아니라 서버(저장소의 유일 제약 등)에서 보장해야 동시에 들어온 두 요청도 막는다.

# 관련 개념

- [멱등성 키와 중복 요청 방지](/database/idempotency.md)
- [실패 모델](/system-design/failure-models.md)
- [inbox 중복 제거](/system-design/inbox-deduplication.md)
- [시스템 설계 API](/system-design/system-design-api.md)
- [지연 시간 예산](/system-design/latency-budget.md)
- [재고 관리 사례](/system-design/case-inventory-reservation.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 2단계 "추상화와 일관성, 실패 모델" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=400 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/02-abstraction-consistency-failure-models.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 5단계 "재고 관리 풀이와 Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=504 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/05-inventory-solution-deep-dive.md)
