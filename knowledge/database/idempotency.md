---
type: CS Concept
title: 멱등성 키와 중복 요청 방지
description: 멱등성 키와 유일성 제약으로 재전송 요청을 식별하고 동일 작업의 중복 효과를 방지한다.
tags: [database, idempotency]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

멱등성 키와 유일성 제약으로 재전송 요청을 식별하고 동일 작업의 중복 효과를 방지한다.

# 핵심 개념

- 네트워크 재시도와 중복 클릭 등으로 같은 논리 요청이 여러 번 전달될 수 있다.
- 요청 ID 또는 멱등성 키에 UNIQUE 제약을 걸어 같은 요청의 중복 저장을 DB에서 제어한다.
- 동일 키 재요청에는 기존 처리 결과를 반환하거나 진행 중 상태를 처리한다. 같은 키에 다른 입력이 오면 검증해야 한다.
- 먼저 SELECT로 존재 확인만 하면 두 요청이 모두 없다고 읽은 뒤 INSERT할 수 있다.
- 키 기록, 업무 변경, 결과 저장을 적절한 트랜잭션으로 구성한다. 외부 결제 같은 부수 효과는 DB 제약만으로 원자화되지 않으므로 해당 API의 멱등성 지원과 별도 실패 복구가 필요하다.

# 면접 단골 질문

- Q: 존재 확인 후 저장만으로 중복을 막기 어려운 이유는 무엇인가요?
  - 포인트: 확인과 쓰기 사이 경쟁, 유일 제약과 기존 결과 처리.

# 헷갈리는 점 / 함정

- 멱등성 키만 저장하고 업무 변경과 원자적으로 관리하지 않으면 중간 실패를 처리하지 못할 수 있다.

# 관련 개념

- [무결성과 제약 조건](/database/integrity-constraints.md)
- [읽기 이상과 갱신 손실](/database/concurrency-anomalies.md)
- [트랜잭션과 ACID](/database/transaction.md)
- [설계에서의 API 정의](/system-design/system-design-api.md)
- [원격 호출의 실패와 재시도](/system-design/remote-call-failures.md)
- [사례 - 온라인 쇼핑몰 재고 관리](/system-design/case-inventory-reservation.md)
- [Inbox와 소비자 중복 제거](/system-design/inbox-deduplication.md)
- [Transactional Outbox 패턴](/system-design/transactional-outbox.md)
- [분산 태스크 스케줄러](/system-design/distributed-task-scheduler.md)
- [사례: 배달 앱 주문 접수 시스템](/system-design/case-order-intake.md)
