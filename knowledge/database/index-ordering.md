---
type: CS Concept
title: 인덱스와 정렬 비용
description: 인덱스 순서가 조회의 정렬 요구와 맞으면 별도 정렬 연산을 줄일 수 있다.
tags: [database, index-ordering]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

인덱스 순서가 조회의 정렬 요구와 맞으면 별도 정렬 연산을 줄일 수 있다.

# 핵심 개념

- B-Tree 계열 인덱스는 키 순서를 유지하므로 필요한 방향으로 읽어서 정렬 결과를 만들 수 있다.
- 별도 정렬은 CPU와 메모리를 사용하고 데이터가 크면 디스크 임시 작업이 필요할 수 있다.
- 복합 인덱스는 선두 조건과 전체 컬럼 순서, 정렬 방향을 고려한다.
- 인덱스 순서가 맞아도 테이블 접근 비용 때문에 옵티마이저가 다른 방법을 선택할 수 있다.

# 면접 단골 질문

- Q: 정렬 컬럼의 인덱스는 어떤 도움을 주나요?
  - 포인트: 이미 정렬된 키 순서 활용, 추가 정렬 감소, 실제 비용 판단.

# 헷갈리는 점 / 함정

- 인덱스가 존재한다고 ORDER BY가 없는 쿼리 결과 순서를 보장하지 않는다.

# 관련 개념

- [복합 인덱스와 선두 컬럼](/database/composite-index.md)
- [실행 계획과 EXPLAIN](/database/query-plan.md)
- [OFFSET과 커서 페이지네이션](/database/pagination.md)
- [SQL 그룹화, 집계와 논리적 처리 순서](/database/sql-grouping-and-order.md)
