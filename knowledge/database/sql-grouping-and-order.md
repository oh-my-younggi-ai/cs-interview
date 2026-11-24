---
type: CS Concept
title: SQL 그룹화, 집계와 논리적 처리 순서
description: WHERE는 개별 행을, HAVING은 그룹을 거르며 SQL에는 구문 순서와 다른 논리적 처리 순서가 있다.
tags: [database, sql-grouping-and-order]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

WHERE는 개별 행을, HAVING은 그룹을 거르며 SQL에는 구문 순서와 다른 논리적 처리 순서가 있다.

# 핵심 개념

- 핵심 논리 순서: **FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY**.
- 실제 물리적 실행은 옵티마이저가 선택하며 논리 순서와 같을 필요가 없다.
- GROUP BY는 지정 값이 같은 행들을 그룹으로 만든다. COUNT, SUM, AVG 등으로 집계한다.
- WHERE는 집계 전 행 조건, HAVING은 그룹 및 집계 결과 조건이다.
- ORDER BY의 ASC는 오름차순, DESC는 내림차순이다. ORDER BY 없이는 결과 순서를 보장하지 않는다.
- COUNT(*)는 행 수를, COUNT(컬럼)은 그 컬럼이 NULL이 아닌 행 수를 센다.

```sql
SELECT category, COUNT(*) AS product_count
FROM product
WHERE price >= 10000
GROUP BY category
HAVING COUNT(*) >= 10
ORDER BY product_count DESC;
```

# 면접 단골 질문

- Q: WHERE와 HAVING은 무엇이 다른가요?
  - 포인트: 행 필터와 그룹 필터, 논리적 순서, COUNT의 NULL 처리.

# 헷갈리는 점 / 함정

- GROUP BY 컬럼을 SELECT에 반드시 출력해야 하는 것은 아니지만 출력하지 않으면 어떤 그룹인지 구분하기 어렵다.

# 관련 개념

- [SQL과 NULL](/database/sql-and-null.md)
- [실행 계획과 EXPLAIN](/database/query-plan.md)
- [인덱스와 정렬 비용](/database/index-ordering.md)
