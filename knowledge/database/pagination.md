---
type: CS Concept
title: OFFSET과 커서 페이지네이션
description: OFFSET은 앞 결과를 건너뛰고 커서 방식은 마지막 정렬 키 이후를 탐색한다.
tags: [database, pagination]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

OFFSET은 앞 결과를 건너뛰고 커서 방식은 마지막 정렬 키 이후를 탐색한다.

# 핵심 개념

| 방식 | 이점 | 비용 |
|---|---|---|
| OFFSET | 구현과 임의 페이지 이동이 쉬움 | 깊은 페이지에서 건너뛸 결과 처리 증가 |
| 커서 / Keyset | 인덱스로 다음 구간부터 탐색 가능 | 임의 페이지 번호 이동이 어려움 |

- 커서에는 마지막 조회의 정렬 기준값을 담는다.
- 생성 시각이 같을 수 있으면 ID를 함께 써서 순서가 유일하게 결정되도록 한다.
- 필터와 정렬에 적합한 인덱스가 있어야 범위를 효율적으로 탐색한다.
- 동시 삽입이나 삭제는 OFFSET의 중복, 누락을 일으킬 수 있다. 커서도 정렬 키 변경과 일관성 요구를 고려한다.

# 면접 단골 질문

- Q: 커서 방식이 뒤쪽 페이지에 유리한 이유는 무엇인가요?
  - 포인트: 많은 앞 행의 건너뛰기 대신 마지막 키 이후 접근, 인덱스와 유일한 순서.

# 헷갈리는 점 / 함정

- 커서 방식은 임의 페이지 이동을 쉽게 만드는 방식이 아니다.

# 관련 개념

- [페치 조인](/jpa/fetch-join.md)
- [실행 계획과 EXPLAIN](/database/query-plan.md)
- [복합 인덱스와 선두 컬럼](/database/composite-index.md)
- [인덱스와 정렬 비용](/database/index-ordering.md)
