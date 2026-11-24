---
type: CS Concept
title: Inbox와 소비자 중복 제거
description: 처리한 이벤트 id를 받는 쪽 DB의 inbox 테이블에 업무 처리와 같은 트랜잭션으로 기록해, 최소 한 번 전달로 다시 온 이벤트를 거르는 방법.
tags: [system-design, messaging, inbox, idempotency, deduplication]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "3-1"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

Inbox는 받는 쪽 데이터베이스에 처리한 이벤트 id를 기본 키로 기록하는 테이블로, 같은 이벤트가 다시 오면 키 충돌로 걸러 결과를 한 번만 남긴다.

# 핵심 개념

## 왜 필요한가

- 최소 한 번(at-least-once) 전달에서는 중복이 정상이다. 릴레이가 발행 후 표시 전에 죽거나([outbox](/system-design/transactional-outbox.md)), 소비자가 확인(ack) 직전에 재시작하면 같은 이벤트가 다시 온다.
- 받는 쪽이 [멱등](/database/idempotency.md)하게 처리하면 몇 번 와도 DB에는 한 번만 반영된다.

## 동작 규칙

1. 이벤트를 처리하기 전에 이벤트 id를 inbox 테이블에 넣는다. 이벤트 id가 기본 키다.
2. 같은 id가 이미 있어 넣지 못하면 이미 처리한 이벤트로 보고 건너뛴다.
3. inbox 삽입과 업무 처리는 같은 트랜잭션에 둔다.
4. 큐에 처리 완료(확인, 오프셋 커밋)를 알리는 일은 그 DB 커밋이 끝난 다음에 한다.

- 3, 4를 지켜야 중간에 죽어도 "처리하지 않은 이벤트가 처리한 것으로 남는" 일이 없고, 다시 온 이벤트는 inbox가 걸러 준다.
- 이벤트에는 event_id를 담아야 inbox가 동작한다([Pub/Sub 이벤트 설계](/system-design/pub-sub-and-consumer-groups.md)).

## 한계: 시스템 밖으로 나가는 일

- inbox가 막는 것은 데이터베이스 안에서 일어나는 일까지다.
- 메일, 푸시, 결제 취소처럼 밖으로 나가는 일은 바깥 서비스에 요청 키를 넘겨, 같은 키는 한 번만 받아들이게 해서 막는다.

## 겹으로 보기 (주문 접수)

| 겹 | 장치 | 막는 것 |
| --- | --- | --- |
| 이벤트 생산 | outbox | 저장과 발행 중 하나만 성공 |
| 이벤트 전달 | 큐 복제와 보존 기간 | 브로커 한 대 장애 |
| 이벤트 소비 | inbox | 재시작으로 같은 이벤트를 두 번 처리 |
| 주문 상태 | 조건부 UPDATE와 첫 결과 저장 | 같은 요청 두 번, 접수와 취소 동시 |

# 면접 단골 질문

- Q: 소비자가 같은 이벤트를 두 번 처리하지 않게 막는 inbox 방식에 대해 맞는 것을 모두 고르세요.
  - 포인트: 맞음 - 이벤트 id를 기본 키로 두고 넣지 못하면 이미 처리한 것으로 본다, inbox 삽입과 업무 처리를 같은 트랜잭션에 둔다, 같은 이벤트가 다시 와도 DB에는 한 번만 반영된다. 틀림 - "큐에서 어디까지 읽었는지를 DB 커밋보다 먼저 확정한다"(커밋 후에 확정해야 한다).
- Q: 정확히 한 번 처리를 어떻게 보장하나요?
  - 포인트: 전달은 최소 한 번, 처리는 inbox로 멱등, 결과적으로 한 번 반영.
- Q: inbox만 있으면 환영 메일이 두 번 가는 것도 막을 수 있나요?
  - 포인트: 아니다. 외부 부수효과는 요청 키(멱등성 키)를 외부 서비스에 넘겨 막는다.
- Q: 오프셋 커밋(ack)과 DB 커밋의 순서가 바뀌면 어떻게 되나요?
  - 포인트: ack 먼저 하고 DB 커밋 전에 죽으면 이벤트 유실.

# 헷갈리는 점 / 함정

- inbox 기록과 업무 처리를 다른 트랜잭션으로 나누면, inbox만 기록되고 처리는 안 된 상태로 남아 이벤트를 잃는다.
- 큐 확인을 DB 커밋보다 먼저 하면 최대 한 번 전달과 같아져 유실이 생긴다.
- inbox는 DB 안의 중복만 막는다. 외부 호출 중복은 요청 키로 따로 막는다.
- 앱 화면의 중복 표시(세 통로로 같은 주문이 옴)는 주문 id로 걸러 한 번만 띄우는 클라이언트 쪽 중복 제거로, inbox와는 다른 층이다.

# 관련 개념

- [메시지 큐와 전달 보장](/system-design/message-queue-delivery.md)
- [배포 후 상태 확인과 되돌리기](/system-design/deployment-health-and-rollback.md)
- [원격 호출의 실패와 재시도](/system-design/remote-call-failures.md)
- [Transactional Outbox 패턴](/system-design/transactional-outbox.md)
- [분산 태스크 스케줄러](/system-design/distributed-task-scheduler.md)
- [사례: 배달 앱 주문 접수 시스템](/system-design/case-order-intake.md)
- [멱등성 키와 중복 요청 방지](/database/idempotency.md)
- [트랜잭션과 ACID](/database/transaction.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 3주차 1단계 "분산 메시지 큐" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=505 (원문 로컬 보관: sources/techcourse/system-design-basics/week-3/01-distributed-message-queue.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 3주차 5단계 "주문 접수 풀이와 Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=507 (원문 로컬 보관: sources/techcourse/system-design-basics/week-3/05-order-intake-solution-deep-dive.md)
