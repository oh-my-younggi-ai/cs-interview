---
type: CS Concept
title: 컬렉션 fetch join과 페이징, 배치 조회
description: 컬렉션 JOIN의 행 증가는 부모 기준 SQL 페이징을 어렵게 하며 배치 조회는 연관 조회를 묶는다.
tags: [jpa, collection-fetch-pagination]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

컬렉션 JOIN의 행 증가는 부모 기준 SQL 페이징을 어렵게 하며 배치 조회는 연관 조회를 묶는다.

# 핵심 개념

- 부모 하나에 자식 100개면 JOIN 결과가 100행으로 늘어난다.
- Hibernate는 메모리 페이징을 하거나 설정에 따라 실패할 수 있다.
- 부모를 먼저 페이징하고 필요한 자식을 IN 조건으로 묶어 조회할 수 있다.
- 쿼리 왕복 감소가 전체 객체 메모리 감소를 보장하지는 않는다.

# 면접 단골 질문

- Q: SQL LIMIT이 부모 2명을 온전히 가져오지 못하는 예를 설명하라.
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 모든 fetch join이 페이징 불가인 것은 아니다. 컬렉션 JOIN과 N:1 JOIN을 구분한다.

# 관련 개념

- [fetch-join](/jpa/fetch-join.md)
- [n-plus-one](/jpa/n-plus-one.md)
