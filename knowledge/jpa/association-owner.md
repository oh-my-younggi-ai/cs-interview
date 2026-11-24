---
type: CS Concept
title: 연관관계 방향과 주인
description: 연관관계 주인은 양방향 매핑에서 DB 관계의 외래 키 변경 기준이 되는 쪽이다.
tags: [jpa, association-owner]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

연관관계 주인은 양방향 매핑에서 DB 관계의 외래 키 변경 기준이 되는 쪽이다.

# 핵심 개념

- 1:N과 N:M은 개수 관계이고 단방향과 양방향은 객체 참조 방향이다.
- 일반적인 양방향 N:1에서는 FK가 있는 Order.member가 주인이다.
- 반대쪽 Member.orders는 mappedBy로 주인 필드를 지정한다.
- 반대쪽 컬렉션만 수정해서는 FK 변경이 반영되지 않는다. 편의 메서드로 양쪽을 설정한다.

# 면접 단골 질문

- Q: 회원 컬렉션에 주문만 추가하면 FK가 설정되지 않는 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 주인은 업무 권한이나 부모라는 명칭으로 결정하지 않는다.

# 관련 개념

- [entity-lifecycle](/jpa/entity-lifecycle.md)

- [cascade와 orphanRemoval](/jpa/cascade-orphan-removal.md)
