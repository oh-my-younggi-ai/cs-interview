---
type: CS Concept
title: N+1 문제
description: 연관 엔티티 조회 시 최초 쿼리 한 번과 결과 N건마다 추가 쿼리가 발생하는 성능 문제.
tags: [jpa, performance, n+1, association]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

N+1 문제는 엔티티를 조회하는 쿼리 1번 때문에, 그 결과 N건 각각의 연관 엔티티를 채우려고 **추가 쿼리가 N번** 더 나가는 성능 문제다 (총 1 + N번).

# 핵심 개념

## 학습에서 확인한 구분

LAZY는 연관 데이터 접근을 미룰 뿐 조회를 묶지 않는다. 모든 연관 데이터에 접근하면 추가 조회가 발생한다. EAGER 역시 JOIN 한 번을 보장하지 않는다.

- 원인: 연관 엔티티를 [지연 로딩(LAZY)](/jpa/fetch-type.md)으로 두고 루프에서 하나씩 접근하거나, [즉시 로딩(EAGER)](/jpa/fetch-type.md)이 각 건마다 개별 조회를 일으킬 때.
- [즉시 로딩이든 지연 로딩이든](/jpa/fetch-type.md) 둘 다 N+1이 발생할 수 있다. fetch 타입을 바꾸는 것만으로는 해결되지 않는다.
- N은 추가 조회를 유발하는 목록 항목 수다. 주문 100건의 회원을 각각 조회하면 최대 100번의 추가 조회가 생길 수 있다. 캐시와 배치 전략에 따라 실제 횟수는 달라진다.
- 개별 DB 통신 왕복, 쿼리 실행과 연결 점유가 반복되어 지연과 부하가 커질 수 있다. 실행 SQL과 횟수로 검증한다.

```java
// Member 10명 조회 → 쿼리 1번
List<Member> members = memberRepository.findAll();
for (Member m : members) {
    m.getTeam().getName();   // 각 멤버의 team 조회 → 쿼리 10번 추가
}
// 총 1 + 10 = 11번 쿼리 (N+1)
```

## 해결 방법

| 방법 | 설명 |
|------|------|
| **[Fetch Join](/jpa/fetch-join.md)** | `join fetch`로 해당 조회의 연관 엔티티를 함께 로딩 |
| **`@EntityGraph`** | 조회에 필요한 로딩 범위를 선언. 실제 SQL 방식은 구현과 쿼리에 따라 확인 |
| **`@BatchSize` / `default_batch_fetch_size`** | 연관 조회를 `IN (...)` 등으로 묶음. 배치 크기에 따라 추가 쿼리가 여러 번 실행될 수 있음 |
| **DTO 프로젝션** | 필요한 컬럼만 join해 조회 |

# 면접 단골 질문

- Q: N+1 문제란 무엇이고 왜 발생하나요?
  - 포인트: 1번 조회 + 연관 N번 추가 쿼리. 지연/즉시 로딩 모두에서 발생, 연관을 건건이 조회해서.
- Q: 어떻게 해결하나요?
  - 포인트: fetch join, `@EntityGraph`, `@BatchSize`(IN 절 묶기), DTO 프로젝션.
- Q: EAGER로 바꾸면 해결되나요?
  - 포인트: 아니다. EAGER도 N+1을 유발할 수 있고 예측 못한 조인을 만든다. LAZY + fetch join이 정석.
- Q: 컬렉션 fetch join 시 주의점은?
  - 포인트: SQL 결과 행 증가, 루트 엔티티 중복 처리는 구현과 버전 확인, 페이지네이션 시 메모리 처리 위험, 배치 조회 등 고려.

# 헷갈리는 점 / 함정

- fetch 타입(EAGER/LAZY)을 바꾸는 것은 N+1의 **근본 해결책이 아니다**. 로딩 시점만 바뀔 뿐.
- 컬렉션(`@OneToMany`)을 fetch join + 페이징하면 하이버네이트가 전부 메모리로 읽어 페이징하는 위험이 있다 → `@BatchSize`/`default_batch_fetch_size`로 풀어내는 편이 안전.

# 관련 개념

- [Fetch Type](/jpa/fetch-type.md)
- [LazyInitializationException](/jpa/lazy-initialization-exception.md)
- [영속성 컨텍스트](/jpa/persistence-context.md)
- [페치 조인](/jpa/fetch-join.md)
- [커넥션 풀과 고갈](/database/connection-pool.md)
- [DB 배치 처리와 트랜잭션 크기](/database/batch-processing.md)

# Citations

[Hibernate ORM 조회와 페칭](https://docs.hibernate.org/orm/7.1/userguide/html_single/)

- [컬렉션 fetch join과 페이징, 배치 조회](/jpa/collection-fetch-pagination.md)
