---
type: CS Concept
title: 커버링 인덱스
description: 커버링 인덱스는 특정 쿼리의 조건과 반환에 필요한 컬럼을 모두 포함하는 인덱스다.
tags: [database, covering-index]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

커버링 인덱스는 특정 쿼리의 조건과 반환에 필요한 컬럼을 모두 포함하는 인덱스다.

# 핵심 개념

- 커버링은 인덱스 자체의 고정 종류보다 특정 쿼리와의 관계를 뜻한다.
- `(city, age)`에서 city와 age만 조회하면 필요한 값을 인덱스에서 얻을 수 있다.
- name까지 요구하지만 인덱스에 없으면 테이블 행을 추가로 읽어야 한다.
- 테이블 접근을 줄이는 이점이 있지만 인덱스 컬럼을 무작정 늘리면 공간과 쓰기 비용이 커진다.
- 값은 인덱스에 있어도 DBMS의 MVCC 가시성 확인 등으로 테이블 접근이 필요할 수 있다.

# 면접 단골 질문

- Q: 커버링 인덱스는 왜 조회 비용을 줄이나요?
  - 포인트: 필요 컬럼을 인덱스에서 획득, 추가 테이블 접근 감소.

# 헷갈리는 점 / 함정

- 모든 인덱스 사용이 커버링 조회는 아니다. 넓은 인덱스가 항상 최선인 것도 아니다.

# 관련 개념

- [인덱스와 B-Tree, B+Tree](/database/b-tree-index.md)
- [복합 인덱스와 선두 컬럼](/database/composite-index.md)
- [MVCC와 스냅샷 읽기](/database/mvcc.md)
- [카디널리티와 선택도](/database/index-selectivity.md)
