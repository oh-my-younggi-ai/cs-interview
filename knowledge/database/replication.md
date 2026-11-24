---
type: CS Concept
title: 복제와 복제 지연
description: 복제는 여러 DB에 같은 데이터 사본을 유지하여 장애 대응과 읽기 분산을 돕는다.
tags: [database, replication]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

복제는 여러 DB에 같은 데이터 사본을 유지하여 장애 대응과 읽기 분산을 돕는다.

# 핵심 개념

- 원본의 변경을 복제본에 전달하여 사본을 유지한다.
- 읽기를 분산하거나 장애 시 다른 노드로 전환할 수 있다. 장애 전환에는 노드 판단과 역할 전환 설계가 필요하다.
- 비동기 전파에는 지연이 있으므로 저장 직후 복제본에서 읽으면 이전 값이 보일 수 있다.
- 동기화 강도에 따라 지연, 가용성, 유실 가능성의 비용이 달라진다.
- 모든 서버가 서로 다른 데이터를 나눠 갖는 샤딩과 구분한다.

# 면접 단골 질문

- Q: 저장 직후 조회했는데 데이터가 안 보이는 원인은 무엇인가요?
  - 포인트: 복제 지연, 조회 대상 노드, 읽기 일관성 요구.

# 헷갈리는 점 / 함정

- 복제는 백업의 대체가 아니며 복제본을 추가한다고 원본 쓰기 처리량이 자동 증가하지 않는다.

# 관련 개념

- [백업과 복제 비교](/database/backup-vs-replication.md)
- [파티셔닝, 샤딩과 확장](/database/partitioning-and-sharding.md)
- [최종적 일관성](/database/eventual-consistency.md)
- [CAP와 PACELC](/database/cap-and-pacelc.md)
- [직렬 가용성 곱과 다운타임 환산](/system-design/serial-availability.md)
- [일관성 모델 (최종, 인과, 순차, 선형화)](/system-design/consistency-models.md)
- [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md)
