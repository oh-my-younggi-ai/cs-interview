---
type: CS Concept
title: List, Set, Map의 차이
description: List는 순서 있는 원소, Set은 중복 없는 원소, Map은 고유한 키에서 값으로의 대응 관계를 표현한다.
tags: [data-structure, interview]
difficulty: medium
frequency: high
timestamp: 2026-10-10T00:00:00Z
---

# 한 줄 정의

List는 순서 있는 원소, Set은 중복 없는 원소, Map은 고유한 키에서 값으로의 대응 관계를 표현한다.

# 핵심 개념

| 구분 | List | Set | Map |
|---|---|---|---|
| 핵심 의미 | 순서와 위치 | 원소의 유일성 | 키와 값의 대응 |
| 중복 | 허용 | 같은 원소 중복 불가 | 같은 키 중복 불가, 값 중복 가능 |
| 대표 Java 구현 | ArrayList, LinkedList | HashSet, TreeSet | HashMap, TreeMap |

- List의 순서는 삽입 순서나 위치를 의미하며, 값이 정렬된다는 뜻은 아니다.
- Set과 Map의 순서 보장은 구현에 따라 다르다. HashSet은 순서를 보장하지 않고 TreeSet은 비교 순서를 사용한다.
- 원소의 동일성 판단도 구현 계약을 확인한다. Java 해시 기반 구현은 equals와 hashCode, 트리 기반 구현은 비교 결과를 사용한다.
- HashMap의 평균 조회 O(1)은 적절한 해시 분포와 원소 비교 비용 등의 가정을 둔다. TreeMap 조회는 O(log n)이다.

# 면접 단골 질문

- Q: 중복 제거와 정렬이 모두 필요하면 어떤 구현을 선택하나요?
  - 포인트: Set의 의미, TreeSet의 비교 순서, 동일성 판단 기준을 설명한다.

# 헷갈리는 점 / 함정

- Map에서 값까지 유일해야 하는 것은 아니다. Set도 항상 해시 기반은 아니다.

# 관련 개념

- [추상 자료형과 구현](/data-structure/abstract-data-type.md)
- [해시 테이블과 충돌 처리](/data-structure/hash-table.md)
- [이진 탐색 트리와 최악의 경우](/data-structure/binary-search-tree.md)
- [해시 함수](/data-structure/hash-function.md)
