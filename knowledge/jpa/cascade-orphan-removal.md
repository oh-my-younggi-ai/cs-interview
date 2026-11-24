---
type: CS Concept
title: cascade와 orphanRemoval
description: cascade는 영속성 작업을 전파하며 orphanRemoval은 관계에서 제거된 자식을 삭제한다.
tags: [jpa, cascade-orphan-removal]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

cascade는 영속성 작업을 전파하며 orphanRemoval은 관계에서 제거된 자식을 삭제한다.

# 핵심 개념

- cascade 기본값은 빈 목록이다. PERSIST, MERGE, REMOVE 등은 각각 별도 동작이다.
- REMOVE는 부모 엔티티 삭제 작업을 자식에게 전파한다.
- orphanRemoval은 부모 컬렉션에서 빠진 자식도 삭제 대상으로 만든다.
- orphanRemoval을 적용한 관계에서는 부모 삭제 시 자식 삭제도 적용된다.
- 이미 영속 상태인 엔티티의 변경 감지는 cascade 없이 동작한다.

# 면접 단골 질문

- Q: 컬렉션 remove와 EntityManager.remove의 차이로 두 설정을 설명하라.
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 컬렉션에서 참조 제거는 엔티티 자체의 삭제 요청과 다르다. 공유되는 자식에는 고아 삭제를 신중히 적용한다.

# 관련 개념

- [association-owner](/jpa/association-owner.md)
- [dirty-checking](/jpa/dirty-checking.md)
