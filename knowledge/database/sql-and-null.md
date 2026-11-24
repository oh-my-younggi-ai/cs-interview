---
type: CS Concept
title: SQL과 NULL
description: SQL은 데이터 질의를 표현하고 NULL은 값의 부재나 미지 상태를 나타내며 3값 논리를 사용한다.
tags: [database, sql-and-null]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

SQL은 데이터 질의를 표현하고 NULL은 값의 부재나 미지 상태를 나타내며 3값 논리를 사용한다.

# 핵심 개념

- SELECT는 조회, INSERT/UPDATE/DELETE는 조작, CREATE/ALTER/DROP은 구조 정의에 사용한다.
- **NULL**은 0이나 빈 문자열이 아니라 값의 부재 또는 알 수 없음을 표현한다.
- `age = NULL`, `age <> 20`에서 age가 NULL이면 결과는 UNKNOWN이다.
- NULL 검사에는 `IS NULL`, `IS NOT NULL`을 사용한다.
- WHERE는 TRUE인 행만 선택하고 FALSE와 UNKNOWN은 제외한다.
- `age <> 20 OR age IS NULL`은 20이 아닌 행과 NULL인 행을 포함한다.
- OR에서 UNKNOWN과 TRUE의 조합은 TRUE다.

# 면접 단골 질문

- Q: NULL과 비교할 때 왜 = 대신 IS NULL을 쓰나요?
  - 포인트: UNKNOWN, WHERE의 TRUE 선택, NULL과 값의 구분.

# 헷갈리는 점 / 함정

- NULL은 20이 아닌 것으로 확정된 값이 아니다. IS NOT NULL을 OR에 붙이면 20도 포함하고 NULL은 제외할 수 있다.

# 관련 개념

- [SQL 그룹화, 집계와 논리적 처리 순서](/database/sql-grouping-and-order.md)
- [JOIN과 ON, WHERE](/database/joins.md)
- [무결성과 제약 조건](/database/integrity-constraints.md)
