---
type: CS Concept
title: Stack, Queue와 Deque
description: Stack은 마지막 원소부터, Queue는 먼저 들어온 원소부터 꺼내며, Deque는 양쪽 끝에서 삽입과 제거를 제공한다.
tags: [data-structure, interview]
difficulty: medium
frequency: high
timestamp: 2026-10-10T00:00:00Z
---

# 한 줄 정의

Stack은 마지막 원소부터, Queue는 먼저 들어온 원소부터 꺼내며, Deque는 양쪽 끝에서 삽입과 제거를 제공한다.

# 핵심 개념

- Stack은 LIFO로 push, pop, peek를 제공한다. 호출 스택, 괄호 처리, DFS에 쓰인다.
- 일반 FIFO Queue는 enqueue, dequeue, peek를 제공한다. 대기 작업과 BFS에 쓰인다.
- Deque는 앞뒤 삽입과 제거를 지원하여 스택이나 FIFO 큐로 사용할 수 있다.
- 배열 기반 스택과 원형 큐, 연결 리스트 기반 구현이 가능하다. 배열 큐에서 매번 모든 원소를 이동할 필요는 없다.
- 원형 큐는 인덱스를 순환시켜 저장 공간을 재사용한다. 빈 상태와 가득 찬 상태를 구분해야 한다.
- 연결 리스트의 끝 연산은 적절한 머리와 꼬리 참조가 있으면 O(1), 동적 배열 기반 끝 삽입은 보통 분할 상환 O(1)이다.
- Java에서는 ArrayDeque를 스택 또는 FIFO 큐로 사용할 수 있다. PriorityQueue는 FIFO가 아닌 우선순위에 따라 꺼낸다.

# 면접 단골 질문

- Q: 큐를 배열로 구현하면 제거할 때마다 O(n)이 필요한가요?
  - 포인트: 원형 큐와 머리 인덱스 갱신을 설명한다.

# 헷갈리는 점 / 함정

- Queue라는 인터페이스 이름만으로 모든 구현이 FIFO라고 단정하지 않는다.

# 관련 개념

- [추상 자료형과 구현](/data-structure/abstract-data-type.md)
- [Heap과 Priority Queue](/data-structure/heap-priority-queue.md)
- [DFS와 BFS](/algorithm/dfs-bfs.md)
- [배열, 동적 배열과 연결 리스트](/data-structure/array-and-linked-list.md)
