---
type: CS Concept
title: 최종적 일관성
description: 최종적 일관성은 새 변경이 멈추고 전파가 진행되면 복제본의 상태가 수렴하는 성질이다.
tags: [database, eventual-consistency]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

최종적 일관성은 새 변경이 멈추고 전파가 진행되면 복제본의 상태가 수렴하는 성질이다.

# 핵심 개념

- 저장 직후 다른 복제본은 아직 전파되지 않은 변경을 보지 못할 수 있다.
- 새로운 변경이 없고 전파와 충돌 해결이 정상 진행되면 복제본들이 같은 결과로 수렴한다.
- 즉시 최신 읽기나 수렴 시간을 항상 보장한다는 뜻은 아니다.
- 충돌 해결, 읽기 요구, 사용자에게 보여줄 지연 허용 범위를 설계해야 한다.

# 면접 단골 질문

- Q: 최종적 일관성에서 저장 직후 읽기는 무엇을 반환할 수 있나요?
  - 포인트: 오래된 값 가능, 전파와 수렴 조건, 즉시 보장과 구분.

# 헷갈리는 점 / 함정

- 일관성이 전혀 없다는 뜻이 아니다. 통신 장애가 영원히 계속되는데도 자동 수렴을 기대하지 않는다.

# 관련 개념

- [CAP와 PACELC](/database/cap-and-pacelc.md)
- [복제와 복제 지연](/database/replication.md)
- [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [일관성 모델 (최종, 인과, 순차, 선형화)](/system-design/consistency-models.md)
- [메시지 큐와 전달 보장](/system-design/message-queue-delivery.md)
- [Pub/Sub과 소비자 그룹](/system-design/pub-sub-and-consumer-groups.md)
- [Transactional Outbox 패턴](/system-design/transactional-outbox.md)
