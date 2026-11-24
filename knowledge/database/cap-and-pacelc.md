---
type: CS Concept
title: CAP와 PACELC
description: CAP는 네트워크 분할 시 선형화 가능성과 가용성의 동시 보장 한계를 설명한다.
tags: [database, cap-and-pacelc]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

CAP는 네트워크 분할 시 선형화 가능성과 가용성의 동시 보장 한계를 설명한다.

# 핵심 개념

- **C**: 선형화 가능성. 연산을 실시간 순서와 맞는 하나의 순서로 설명하며 완료된 최신 쓰기를 읽기에 반영한다.
- **A**: 장애가 나지 않은 노드가 받은 요청에 응답한다. 오류만 반환하는 것을 성공적인 가용성으로 보지 않는다.
- **P**: 노드 간 메시지가 전달되지 않는 네트워크 분할 상황에서도 동작을 고려한다.
- 통신이 끊긴 노드는 다른 쪽 변경을 확인할 수 없다. 계속 응답하면 오래된 값을 줄 수 있고, 확인을 기다리면 가용성을 포기한다.
- 평상시 무조건 세 개 중 두 개를 고르는 규칙이 아니다. ACID의 일관성과 C의 의미도 다르다.
- **PACELC**: 분할 시 Availability/Consistency, 그 외 평상시 Latency/Consistency의 절충도 설명한다.

# 면접 단골 질문

- Q: CAP는 왜 세 가지 중 두 가지를 고른다는 설명만으로 부족한가요?
  - 포인트: 분할이 발생한 조건, 가용성과 선형화 가능성의 충돌, 평상시 지연 비용.

# 헷갈리는 점 / 함정

- 제품을 설정과 연산 구분 없이 항상 CP 또는 AP라고 고정하지 않는다.

# 관련 개념

- [복제와 복제 지연](/database/replication.md)
- [최종적 일관성](/database/eventual-consistency.md)
- [트랜잭션과 ACID](/database/transaction.md)
- [2단계 커밋](/database/two-phase-commit.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [일관성 모델 (최종, 인과, 순차, 선형화)](/system-design/consistency-models.md)
