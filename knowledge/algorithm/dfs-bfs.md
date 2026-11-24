---
type: CS Concept
title: DFS와 BFS
description: DFS는 한 경로를 깊게 탐색하고 되돌아오며, BFS는 시작점에서 가까운 레벨부터 탐색한다.
tags: [algorithm, interview]
difficulty: medium
frequency: high
timestamp: 2026-10-10T00:00:00Z
---

# 한 줄 정의

DFS는 한 경로를 깊게 탐색하고 되돌아오며, BFS는 시작점에서 가까운 레벨부터 탐색한다.

# 핵심 개념

- DFS는 재귀 호출 스택 또는 명시적 스택, BFS는 FIFO 큐를 사용한다.
- 그래프에서는 사이클과 중복 경로 때문에 방문 상태를 관리한다. BFS는 큐에 넣을 때 방문 표시하여 중복 삽입을 막을 수 있다.
- 인접 리스트로 모든 정점과 간선을 순회하면 O(V+E), 인접 행렬은 O(V²)이다. 시작 정점만 순회하면 도달 가능한 부분을 기준으로 센다.
- 방문 배열과 스택 또는 큐의 보조 공간은 일반적으로 O(V)이다. 재귀 DFS의 깊이는 최악 O(V)이다.
- BFS는 비가중 또는 모든 간선 비용이 동일한 그래프에서 최소 간선 수의 경로를 구한다. 서로 다른 가중치의 최소 비용은 일반 BFS로 보장하지 않는다.
- DFS는 경로 탐색, 사이클 검출 등의 기반이다. 사이클 검출에는 방향 그래프의 활성 경로 등 추가 상태가 필요할 수 있다.
- 트리 DFS의 전위와 중위와 후위 순회, 트리 BFS의 레벨 순회를 연결해서 설명한다.

# 면접 단골 질문

- Q: BFS가 최단 경로를 보장하는 이유와 조건은 무엇인가요?
  - 포인트: 거리 레벨 순서로 큐가 처리되며 동일 간선 비용이라는 전제를 설명한다.

# 헷갈리는 점 / 함정

- DFS는 먼저 찾은 경로가 최단 경로라고 보장하지 않는다.

# 관련 개념

- [그래프와 인접 행렬, 인접 리스트](/data-structure/graph-representation.md)
- [Stack, Queue와 Deque](/data-structure/stack-queue-deque.md)
- [재귀와 호출 스택](/algorithm/recursion.md)
