---
type: CS Concept
title: 실행 계획과 EXPLAIN
description: 실행 계획은 DBMS가 선택한 접근 경로와 연산 방식이며 EXPLAIN으로 이를 확인한다.
tags: [database, query-plan]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

실행 계획은 DBMS가 선택한 접근 경로와 연산 방식이며 EXPLAIN으로 이를 확인한다.

# 핵심 개념

- 옵티마이저는 조건, 통계, 예상 행 수와 비용을 바탕으로 인덱스, 스캔, JOIN 순서와 방법, 정렬 등을 결정한다.
- 인덱스를 만든 뒤 평소 SELECT를 사용하면 된다. 사용 여부는 비용에 따라 결정되며 자동 사용이 보장되는 것은 아니다.
- 전체 테이블 스캔은 테이블을 읽어 조건을 검사한다. 인덱스 접근도 전체 인덱스를 읽는 형태일 수 있다.
- **EXPLAIN**은 주로 예상 실행 계획을 확인한다.
- **EXPLAIN ANALYZE**는 실제 실행을 통해 실제 행 수, 시간 등의 정보를 제공한다. 지원 구문과 대상은 DBMS별로 확인한다.
- 예상과 실제의 차이는 통계나 데이터 분포, 연산 반복 등을 살펴볼 단서다.

# 면접 단골 질문

- Q: 인덱스를 만들었는데 조회가 느리면 무엇을 확인하나요?
  - 포인트: 실행 계획의 접근 방법, 실제 활용 여부, 읽는 행 수와 추가 접근.

# 헷갈리는 점 / 함정

- SQL의 논리적 처리 순서가 물리적 실행 순서를 강제하지 않는다. ANALYZE가 붙은 실행은 읽기만 하는 분석이라고 가정하지 않는다.

# 관련 개념

- [인덱스와 B-Tree, B+Tree](/database/b-tree-index.md)
- [인덱스 검색 범위와 조건](/database/sargable-conditions.md)
- [인덱스와 정렬 비용](/database/index-ordering.md)
- [OFFSET과 커서 페이지네이션](/database/pagination.md)
- [SQL 그룹화, 집계와 논리적 처리 순서](/database/sql-grouping-and-order.md)
- [서브쿼리와 EXISTS](/database/subquery-and-exists.md)
- [카디널리티와 선택도](/database/index-selectivity.md)
