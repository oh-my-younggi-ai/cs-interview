---
type: CS Concept
title: Tree, Binary Tree와 순회
description: 트리는 연결되어 있고 사이클이 없는 무방향 그래프이며, 이진 트리는 루트가 있고 각 노드의 자식이 최대 둘인 트리다.
tags: [data-structure, interview]
difficulty: medium
frequency: high
timestamp: 2026-10-10T00:00:00Z
---

# 한 줄 정의

트리는 연결되어 있고 사이클이 없는 무방향 그래프이며, 이진 트리는 루트가 있고 각 노드의 자식이 최대 둘인 트리다.

# 핵심 개념

- 루트 트리에서는 루트, 부모, 자식, 리프, 서브트리로 계층을 표현한다.
- 깊이는 루트에서 노드까지, 높이는 노드에서 가장 먼 리프까지의 거리다. 간선 수와 노드 수 중 기준을 먼저 정한다.
- 이진 트리는 최대 두 자식을 갖는다는 조건뿐이다. 값의 대소 관계는 BST의 추가 조건이다.
- 완전 이진 트리는 마지막 레벨을 제외한 레벨이 채워지고 마지막 레벨은 왼쪽부터 채워진다.
- 포화 이진 트리는 모든 레벨이 채워져 있다. 정 이진 트리는 각 노드의 자식이 0개 또는 2개다. 용어의 정의를 확인한다.
- 전위 순회는 노드-왼쪽-오른쪽, 중위는 왼쪽-노드-오른쪽, 후위는 왼쪽-오른쪽-노드다.
- 전체 순회는 노드 수 n에 대해 O(n), 재귀 보조 공간은 높이 h에 대해 O(h)이다. 레벨 순회는 큐를 사용한다.

# 면접 단골 질문

- Q: 이진 트리를 중위 순회하면 항상 정렬된 결과인가요?
  - 포인트: BST의 순서 불변식이 있어야 정렬된 결과가 됨을 설명한다.

# 헷갈리는 점 / 함정

- 완전 이진 트리와 균형 BST는 서로 다른 조건이다.

# 관련 개념

- [이진 탐색 트리와 최악의 경우](/data-structure/binary-search-tree.md)
- [Heap과 Priority Queue](/data-structure/heap-priority-queue.md)
- [재귀와 호출 스택](/algorithm/recursion.md)
- [그래프와 인접 행렬, 인접 리스트](/data-structure/graph-representation.md)
- [AVL 트리](/data-structure/avl-tree.md)
