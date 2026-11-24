---
type: CS Concept
title: 복합 인덱스와 선두 컬럼
description: 복합 인덱스는 여러 컬럼을 지정 순서에 따라 정렬하여 조건 조합의 접근 경로를 만든다.
tags: [database, composite-index]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

복합 인덱스는 여러 컬럼을 지정 순서에 따라 정렬하여 조건 조합의 접근 경로를 만든다.

# 핵심 개념

- `(city, age)`는 city를 먼저, 같은 city 안에서 age를 정렬한다. `(age, city)`와 다른 접근 경로다.
- `city = 서울 AND age >= 25`는 서울 구간에서 나이 25 이상 구간을 탐색할 수 있다.
- age만 같은 항목은 도시별 구간에 흩어지므로 선두 컬럼 조건 없이 하나의 연속 구간으로 좁히기 어렵다.
- 동등 조건, 범위 조건, 정렬, 커버링과 실제 쿼리 사용 패턴을 함께 고려하여 순서를 선택한다.
- 범위 조건 이후 컬럼은 탐색 구간을 더 좁히는 데 제한이 생길 수 있지만 필터나 커버링에는 활용될 수 있다.
- DBMS가 skip scan이나 전체 인덱스 스캔 등을 사용하기도 하므로 선두 조건이 없으면 절대 사용 불가라고 말하지 않는다.

# 면접 단골 질문

- Q: 복합 인덱스의 컬럼 순서는 왜 중요한가요?
  - 포인트: 사전식 정렬, 선두 컬럼별 구간, 조건과 접근 패턴.

# 헷갈리는 점 / 함정

- 서로 다른 단일 인덱스 두 개가 복합 인덱스 하나와 항상 같은 효과를 내는 것은 아니다.

# 관련 개념

- [인덱스와 B-Tree, B+Tree](/database/b-tree-index.md)
- [커버링 인덱스](/database/covering-index.md)
- [인덱스와 정렬 비용](/database/index-ordering.md)
- [OFFSET과 커서 페이지네이션](/database/pagination.md)
