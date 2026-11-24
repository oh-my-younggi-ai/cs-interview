---
type: CS Concept
title: 서브쿼리와 EXISTS
description: 서브쿼리는 SQL 안의 질의이고 EXISTS는 그 결과 행이 있는지를 검사한다.
tags: [database, subquery-and-exists]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

서브쿼리는 SQL 안의 질의이고 EXISTS는 그 결과 행이 있는지를 검사한다.

# 핵심 개념

- 서브쿼리의 결과를 조건이나 조회 대상으로 사용할 수 있다. 평균 가격을 구해 그보다 비싼 상품을 조회하는 방식이 예다.
- **상관 서브쿼리**는 바깥 행의 값을 참조한다. 실제 실행이 행마다 그대로 반복되는지는 최적화에 따라 다르다.
- EXISTS는 결과 행이 하나라도 있으면 TRUE, 없으면 FALSE다. SELECT 값보다 행의 존재를 본다.
- 회원에 대한 주문 존재 여부를 EXISTS로 검사하면 주문이 여러 건이어도 바깥 회원 행이 늘어나지 않는다.
- NOT EXISTS는 일치하는 행이 없는 대상을 선택한다.

```sql
SELECT m.id, m.name
FROM member m
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.member_id = m.id
);
```

# 면접 단골 질문

- Q: JOIN과 EXISTS는 결과 행 수에서 어떻게 다를 수 있나요?
  - 포인트: 일치 조합 생성과 존재 검사, 바깥 행 중복 증폭 여부.

# 헷갈리는 점 / 함정

- SELECT 1의 숫자가 존재 여부를 결정하지 않는다. 서브쿼리가 JOIN보다 항상 느리거나 빠르다고 단정하지 않는다.

# 관련 개념

- [JOIN과 ON, WHERE](/database/joins.md)
- [실행 계획과 EXPLAIN](/database/query-plan.md)
