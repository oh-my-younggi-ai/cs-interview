---
type: CS Concept
title: 2단계 커밋
description: 2PC는 준비와 결정 단계로 여러 참여자의 트랜잭션 커밋 여부를 조정하는 프로토콜이다.
tags: [database, two-phase-commit]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

2PC는 준비와 결정 단계로 여러 참여자의 트랜잭션 커밋 여부를 조정하는 프로토콜이다.

# 핵심 개념

1. **준비 단계**: 조정자가 참여자에게 커밋 준비 여부를 확인한다. 참여자는 복구 정보를 남기고 준비 상태를 유지한다.
2. **결정 단계**: 모두 준비되면 커밋을 결정하고, 조건을 만족하지 못하면 중단을 결정하여 전달한다.

- 목적은 여러 참여자에 걸친 원자적 커밋 결정이다.
- 준비한 참여자는 결정을 알 때까지 잠금 등의 자원을 유지할 수 있다. 장애 시 대기로 가용성이 저하될 수 있다.
- 상세 장애 복구는 구현에 따라 다르며 이미 기록한 결정을 임의로 바꾸면 안 된다.

# 면접 단골 질문

- Q: 2PC의 목적과 비용은 무엇인가요?
  - 포인트: 분산 원자적 커밋, 준비 후 자원 유지와 결정 대기.

# 헷갈리는 점 / 함정

- 2PC가 모든 분산 시스템 문제나 격리성까지 해결하는 것은 아니다.

# 관련 개념

- [트랜잭션과 ACID](/database/transaction.md)
- [파티셔닝, 샤딩과 확장](/database/partitioning-and-sharding.md)
- [CAP와 PACELC](/database/cap-and-pacelc.md)
- [Transactional Outbox 패턴](/system-design/transactional-outbox.md)
