---
type: CS Concept
title: 인덱스 검색 범위와 조건
description: 조건을 인덱스 키 범위로 표현할 수 있는지는 효율적인 접근 경로 선택에 영향을 준다.
tags: [database, sargable-conditions]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

조건을 인덱스 키 범위로 표현할 수 있는지는 효율적인 접근 경로 선택에 영향을 준다.

# 핵심 개념

- 정렬된 name 인덱스에서 `LIKE 김%`는 접두사 구간을 좁히기 쉽지만 `%김%`는 일반적으로 어렵다.
- `YEAR(created_at) = 2026`은 원래 날짜 키가 아니라 함수 결과 조건이다. 별도 함수 인덱스나 변환 최적화가 없으면 범위 탐색이 어려울 수 있다.
- `created_at >= 2026-01-01 AND created_at < 2027-01-01` 같은 반열린 범위는 원래 키를 활용하기 좋다.
- 함수, 암묵적 형 변환, 정렬 규칙 등도 고려한다. 인덱스 사용 여부는 실제 계획으로 확인한다.

# 면접 단골 질문

- Q: 컬럼을 함수로 감싸면 인덱스를 활용하기 어려운 이유는 무엇인가요?
  - 포인트: 원래 값의 정렬과 계산 결과의 조건 차이, 범위 표현과 함수 기반 인덱스.

# 헷갈리는 점 / 함정

- 접두사 LIKE가 반드시 인덱스를 사용하거나 모든 함수가 반드시 전체 스캔을 만드는 것은 아니다.

# 관련 개념

- [실행 계획과 EXPLAIN](/database/query-plan.md)
- [인덱스와 B-Tree, B+Tree](/database/b-tree-index.md)
- [전문 검색과 LIKE 비교](/database/full-text-vs-like.md)
