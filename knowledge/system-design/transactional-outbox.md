---
type: CS Concept
title: Transactional Outbox 패턴
description: 보낼 이벤트를 업무 데이터와 같은 트랜잭션으로 outbox 테이블에 저장하고 릴레이가 큐로 발행해, 저장과 발행 중 하나만 성공하는 틈을 막는 패턴.
tags: [system-design, messaging, outbox, transaction, dual-write]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "3-1"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

Outbox 패턴은 업무 데이터를 저장하는 같은 트랜잭션 안에서 보낼 이벤트를 outbox 테이블에 한 행 함께 쓰고, 별도 릴레이가 그 행을 읽어 메시지 큐로 발행하는 방법이다.

# 핵심 개념

## 해결하는 문제: 저장과 발행의 이중 쓰기

- 데이터베이스와 메시지 큐는 서로 다른 시스템이라 한 [트랜잭션](/database/transaction.md)으로 묶을 수 없다. 2주차 재고 관리에서 캐시와 데이터베이스를 한 트랜잭션으로 묶을 수 없던 것과 같은 문제다.
- 저장 후 발행 전에 서버가 죽으면: 주문은 있는데 이벤트가 없다(사장님이 주문을 모른다).
- 발행 후 저장이 롤백되면: 없는 주문이 사장님 화면에 뜬다.

## 동작

1. 주문 저장 트랜잭션 안에서 `orders` 행과 `outbox` 행(보낼 이벤트)을 함께 쓴다. 둘은 함께 커밋되거나 함께 취소된다.
2. 릴레이(작은 별도 프로그램)가 아직 보내지 않은 outbox 행을 읽어 큐로 보낸다.
3. 보낸 행에 "발행함"을 표시한다.
4. 릴레이가 도중에 죽어도 행이 남아 있으므로 다시 읽어 보낸다.

## 남는 중복과 짝

- 큐로 보낸 뒤 "발행함" 표시 전에 릴레이가 죽으면 같은 이벤트가 한 번 더 나간다. 즉 outbox는 유실은 막지만 중복은 만든다(최소 한 번).
- 이 중복은 받는 쪽의 [inbox](/system-design/inbox-deduplication.md)가 거른다. outbox(생산) + 큐 복제와 보존(전달) + inbox(소비) + 조건부 UPDATE(상태)가 주문을 잃지 않고 한 번만 처리하는 겹을 이룬다.

## 가용성 관점

- 요청 처리 중 큐로 바로 발행하면 큐 장애 때 요청을 실패시키거나 이벤트를 잃어야 한다.
- outbox로 떼어 놓으면 요청은 DB 커밋만으로 성공하고, 큐가 복구된 뒤 릴레이가 밀린 이벤트를 보낸다. 그래서 큐를 응답 경로의 직렬 가용성 곱에서 빼는 것이 실제 동작과 맞는다.
- 큐 장애 시 outbox에 발행 못 한 이벤트가 쌓인다. 복구되면 한꺼번에 몰아 보내지 않도록 릴레이의 배치 크기를 제한한다.
- 주문 접수 최종 설계에서는 "API 서버 → 메시지 큐" 연결이 "SQL 데이터베이스 → 릴레이 → 메시지 큐"로 바뀐다.

# 면접 단골 질문

- Q: 주문을 DB에 저장한 직후, 이벤트 발행 전에 서버가 죽었습니다. outbox를 쓰고 있다면 어떻게 되나요?
  - 포인트: outbox 행이 주문과 함께 커밋되어 있어 릴레이가 다시 읽어 발행한다. 오답 보기: 주문 저장이 함께 취소된다, 이벤트가 영영 발행되지 않는다, 소비자가 주문 테이블을 직접 읽어 찾아낸다.
- Q: DB 저장과 메시지 발행을 왜 그냥 순서대로 하면 안 되나요?
  - 포인트: 서로 다른 시스템이라 원자적이지 않음, 두 방향의 불일치(유실, 유령 이벤트).
- Q: outbox를 쓰면 정확히 한 번 발행되나요?
  - 포인트: 아니다. 릴레이가 발행 후 표시 전에 죽으면 중복, 받는 쪽 inbox로 거른다.
- Q: 메시지 큐가 장애일 때 outbox 기반 시스템은 어떻게 동작하나요?
  - 포인트: 쓰기는 계속 성공, outbox에 쌓임, 복구 후 재발행, 배치 크기 제한.

# 헷갈리는 점 / 함정

- 큐를 DB 트랜잭션에 "같이 묶으면" 된다는 답은 틀리다. 두 시스템은 한 트랜잭션으로 묶이지 않으며, 그래서 이벤트를 DB 안에 먼저 적는 것이다.
- outbox는 유실 방지 장치이지 중복 방지 장치가 아니다. 중복은 inbox나 멱등 처리로 막는다.
- outbox를 쓰는데도 API 서버가 큐에 직접 발행하는 연결을 그리면 의미가 사라진다. 발행 주체는 릴레이다.
- [2단계 커밋](/database/two-phase-commit.md)처럼 두 자원을 함께 커밋하는 방식과 달리, outbox는 한 DB의 로컬 트랜잭션만 쓰고 나머지는 비동기 재시도로 결국 맞춘다.

# 관련 개념

- [메시지 큐와 전달 보장](/system-design/message-queue-delivery.md)
- [배포 후 상태 확인과 되돌리기](/system-design/deployment-health-and-rollback.md)
- [분산 트레이싱과 샘플링](/system-design/distributed-tracing-and-sampling.md)
- [구조화 로그와 로그 파이프라인](/system-design/structured-logging.md)
- [Inbox와 소비자 중복 제거](/system-design/inbox-deduplication.md)
- [사례: 배달 앱 주문 접수 시스템](/system-design/case-order-intake.md)
- [트랜잭션과 ACID](/database/transaction.md)
- [2단계 커밋](/database/two-phase-commit.md)
- [최종적 일관성](/database/eventual-consistency.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 3주차 1단계 "분산 메시지 큐" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=505 (원문 로컬 보관: sources/techcourse/system-design-basics/week-3/01-distributed-message-queue.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 3주차 5단계 "주문 접수 풀이와 Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=507 (원문 로컬 보관: sources/techcourse/system-design-basics/week-3/05-order-intake-solution-deep-dive.md)
