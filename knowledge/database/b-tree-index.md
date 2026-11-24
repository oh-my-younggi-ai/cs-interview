---
type: CS Concept
title: 인덱스와 B-Tree, B+Tree
description: 인덱스는 키와 행 접근 정보를 관리하는 자료구조이며 B+Tree는 낮은 높이와 연결된 리프로 탐색을 돕는다.
tags: [database, b-tree-index]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

인덱스는 키와 행 접근 정보를 관리하는 자료구조이며 B+Tree는 낮은 높이와 연결된 리프로 탐색을 돕는다.

# 핵심 개념

- 인덱스는 하나 이상의 컬럼 값과 행 접근 정보를 관리하여 필요한 데이터를 찾는다. ID 값을 붙이는 컬럼 자체가 아니다.
- 기본키 선언은 일반적인 관계형 DBMS에서 인덱스를 자동 구성한다. 일반 컬럼에는 필요에 따라 CREATE INDEX를 사용한다.
- INSERT/DELETE와 인덱스 키가 바뀌는 UPDATE에는 인덱스 유지 비용이 든다. 저장 공간과 캐시도 소비한다.
- B-Tree 계열은 한 노드에 여러 키와 경로를 담는 균형 트리다. 페이지당 많은 분기와 낮은 높이로 I/O를 줄인다.
- B-Tree는 내부와 리프에 데이터 또는 접근 정보를 둘 수 있다. B+Tree는 내부에 탐색용 키와 포인터, 리프에 데이터나 접근 정보를 둔다.
- B+Tree는 연결된 정렬 리프로 범위 탐색을 이어갈 수 있다. 모든 인덱스가 B+Tree인 것은 아니다.
- 커버링되지 않는 인덱스로 많은 행에 접근하면 인덱스와 테이블을 모두 읽는 비용 때문에 전체 스캔이 유리할 수 있다.

# 면접 단골 질문

- Q: 인덱스의 이점과 비용은 무엇인가요?
  - 포인트: 검색 범위 축소, 추가 공간, 쓰기 유지 비용, 실행 계획 확인.

# 헷갈리는 점 / 함정

- 자료형이 아니라 자료구조다. 인덱스 키 값은 실제 행의 물리적 위치와 같은 순서일 필요가 없다. 매 변경마다 트리 전체를 재구성하는 것은 아니다.

# 관련 개념

- [카디널리티와 선택도](/database/index-selectivity.md)
- [복합 인덱스와 선두 컬럼](/database/composite-index.md)
- [커버링 인덱스](/database/covering-index.md)
- [실행 계획과 EXPLAIN](/database/query-plan.md)
- [인덱스 검색 범위와 조건](/database/sargable-conditions.md)
- [페이지와 버퍼 풀](/database/pages-and-buffer-pool.md)
