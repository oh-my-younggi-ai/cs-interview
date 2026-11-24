---
type: CS Concept
title: 페치 조인
description: 페치 조인은 JPQL 조회에서 필요한 연관 엔티티를 함께 로딩하도록 지정하는 기능이다.
tags: [jpa, fetch-join, performance]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

페치 조인은 JPQL 조회에서 필요한 연관 엔티티를 함께 로딩하도록 지정하는 기능이다.

# 핵심 개념

## 학습에서 확인한 구분

일반 JOIN은 필터링과 결합에 쓰이며 연관 엔티티 초기화를 보장하지 않는다. fetch join은 조회별 로딩 계획이다. N:1은 보통 부모 행 수를 유지하고 컬렉션 JOIN은 행이 증가해 중복 전송과 페이징 문제가 생길 수 있다.

```java
SELECT o FROM Order o JOIN FETCH o.member
```

- 주문을 조회하면서 회원도 로딩하여 이후 회원 접근 시 개별 조회를 줄인다.
- 일반 JOIN은 연결과 조회 조건을 구성한다. FETCH는 반환 엔티티의 연관 객체도 초기화하도록 지정한다.
- SQL의 별도 JOIN 종류가 아니라 JPA 조회 기능이다.
- 지연 로딩을 기본으로 두고 조회별로 필요한 연관 데이터를 함께 로딩할 수 있다.
- 일대다 컬렉션은 SQL 결과 행이 늘어난다. 여러 컬렉션을 함께 가져오면 조합이 크게 증가할 수 있다.
- 컬렉션 페치 조인과 페이지네이션의 조합은 메모리 페이지네이션 등 구현상 비용을 확인해야 한다. ID 페이지 조회 후 별도 조회나 배치 조회 등을 고려한다.

# 면접 단골 질문

- Q: 페치 조인과 일반 JOIN의 차이는 무엇인가요?
  - 포인트: SQL 연결뿐 아니라 연관 엔티티 로딩을 지정하는 JPQL 기능.
- Q: 페치 조인의 주의점은 무엇인가요?
  - 포인트: 일대다 행 증가, 여러 컬렉션 조합, 페이지네이션과 실행 SQL 확인.

# 헷갈리는 점 / 함정

- EAGER를 지정했다고 항상 하나의 JOIN SQL로 조회되는 것은 아니다.
- 페치 조인을 모든 연관에 적용하는 것이 아니라 필요한 데이터 범위를 선택한다.

# 관련 개념

- [N+1 문제](/jpa/n-plus-one.md)
- [Fetch Type](/jpa/fetch-type.md)
- [JOIN과 ON, WHERE](/database/joins.md)
- [OFFSET과 커서 페이지네이션](/database/pagination.md)

# Citations

[Hibernate ORM 조회와 페칭](https://docs.hibernate.org/orm/7.1/userguide/html_single/)

- [컬렉션 fetch join과 페이징, 배치 조회](/jpa/collection-fetch-pagination.md)
