---
type: CS Concept
title: Heap과 Priority Queue
description: 우선순위 큐는 우선순위가 가장 높은 원소를 먼저 꺼내는 추상 자료형이며, 이진 힙은 이를 구현하는 완전 이진 트리 기반 자료구조다.
tags: [data-structure, interview]
difficulty: medium
frequency: high
timestamp: 2026-10-10T00:00:00Z
---

# 한 줄 정의

우선순위 큐는 우선순위가 가장 높은 원소를 먼저 꺼내는 추상 자료형이며, 이진 힙은 이를 구현하는 완전 이진 트리 기반 자료구조다.

# 핵심 개념

- 최소 힙은 부모가 자식보다 작거나 같고 최대 힙은 크거나 같다. 형제와 서로 다른 서브트리 사이의 정렬은 보장하지 않는다.
- 완전 이진 트리이므로 배열로 저장할 수 있다. 0 기반 인덱스 i의 자식은 2i+1과 2i+2, 부모는 floor((i-1)/2)이다.
- 삽입은 끝에 추가하고 위로 올린다. 루트 제거는 마지막 원소를 루트로 옮기고 아래로 내린다.
- 원소 n개에서 최상위 조회 O(1), 삽입과 최상위 제거 O(log n), 임의 값 탐색 O(n)이다. 배열 확장 비용은 별도로 고려한다.
- 배열 전체를 아래에서 위로 heapify하면 O(n)이다. 원소를 n번 개별 삽입하는 O(n log n)과 구분한다.
- BST는 키의 좌우 순서를, 힙은 부모와 자식의 우선순위 관계를 보장한다.
- Java PriorityQueue를 순회한다고 정렬 순서가 나오지는 않는다. 동률 원소의 삽입 순서도 기본적으로 보장되지 않는다.

# 면접 단골 질문

- Q: 힙이 정렬되어 있다면 임의 값 검색도 O(log n)인가요?
  - 포인트: 부분적인 부모-자식 관계와 BST의 전체 키 분할 조건을 구분한다.

# 헷갈리는 점 / 함정

- 최소 힙은 루트가 최소라는 보장이지 배열 전체가 오름차순이라는 뜻이 아니다.

# 관련 개념

- [추상 자료형과 구현](/data-structure/abstract-data-type.md)
- [Tree, Binary Tree와 순회](/data-structure/tree-binary-tree.md)
- [정렬 알고리즘 비교](/algorithm/sorting.md)
- [Stack, Queue와 Deque](/data-structure/stack-queue-deque.md)
