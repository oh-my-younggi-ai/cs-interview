---
type: CS Concept
title: JPA 지연 로딩 프록시
description: 지연 로딩 프록시는 연관 엔티티 대신 참조되어 실제 데이터가 필요할 때 초기화되는 대리 객체다.
tags: [jpa, lazy-proxy]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

지연 로딩 프록시는 연관 엔티티 대신 참조되어 실제 데이터가 필요할 때 초기화되는 대리 객체다.

# 핵심 개념

- Order 조회 시 Order는 실제 엔티티이고 LAZY Member 참조에 프록시가 사용될 수 있다.
- 회원 이름 접근 시 컨텍스트를 통해 실제 엔티티를 구하고 프록시가 위임한다.
- 초기화 후 실제 엔티티를 관리하며 다시 프록시로 바꾸는 것이 아니다.
- 프록시와 실제 엔티티의 관리 방식은 구현 세부사항이다. 캐시에 프록시가 있다는 표현만으로 데이터를 조회했다고 판단하지 않는다.

# 면접 단골 질문

- Q: LAZY 주문 조회부터 회원 이름 접근까지 객체와 SQL 흐름을 설명하라.
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 식별자 접근이나 프록시 반환만으로 항상 초기화되는 것은 아니다.

# 관련 개념

- [fetch-type](/jpa/fetch-type.md)
- [first-level-cache](/jpa/first-level-cache.md)
- [lazy-initialization-exception](/jpa/lazy-initialization-exception.md)

- [OSIV와 영속성 컨텍스트 수명](/jpa/osiv.md)
