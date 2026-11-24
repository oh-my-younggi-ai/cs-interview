# 자료구조와 알고리즘 기술 면접 학습 계획

코딩 테스트 문제 풀이는 제외한다. 정의, 동작 원리, 연산 비용과 조건, 비교와 사용 사례를 자기 말로 설명하는 것을 목표로 한다. 문서 작성과 학습 완료는 별개다. 개인 답변과 학습 상태는 이 문서에 기록하지 않고 학습 대화에서 확인한다.

| 순서 | 학습 문서 | 완료 기준 |
|---|---|---|
| 1. 복잡도 분석 | [시간 복잡도](../knowledge/algorithm/time-complexity.md), [공간 복잡도](../knowledge/algorithm/space-complexity.md), [경우별 분석과 분할 상환](../knowledge/algorithm/complexity-cases.md) | 반복과 재귀의 비용을 계산하고 분석 조건을 설명한다 |
| 2. 인터페이스와 선형 자료구조 | [ADT](../knowledge/data-structure/abstract-data-type.md), [List, Set, Map](../knowledge/data-structure/list-set-map.md), [배열과 연결 리스트](../knowledge/data-structure/array-and-linked-list.md), [Stack, Queue, Deque](../knowledge/data-structure/stack-queue-deque.md) | 연산 계약과 구현을 구분하고 선택 기준을 설명한다 |
| 3. 해시 | [해시 함수](../knowledge/data-structure/hash-function.md), [해시 테이블](../knowledge/data-structure/hash-table.md) | 충돌과 리해싱, 평균 및 최악 비용의 조건을 설명한다 |
| 4. 트리 | [트리와 이진 트리](../knowledge/data-structure/tree-binary-tree.md), [BST](../knowledge/data-structure/binary-search-tree.md), [AVL](../knowledge/data-structure/avl-tree.md) | 순회와 편향 사례, 회전과 균형 유지 원리를 설명한다 |
| 5. 힙과 우선순위 큐 | [Heap과 Priority Queue](../knowledge/data-structure/heap-priority-queue.md) | 연산 비용과 BST와의 차이를 설명한다 |
| 6. 재귀와 피보나치 | [재귀](../knowledge/algorithm/recursion.md), [피보나치 구현](../knowledge/algorithm/fibonacci.md) | 호출 스택과 중복 계산, 구현 방식별 비용을 설명한다 |
| 7. 그래프와 순회 | [그래프 표현](../knowledge/data-structure/graph-representation.md), [DFS와 BFS](../knowledge/algorithm/dfs-bfs.md) | 방문 처리와 표현별 비용, BFS 최단 경로의 조건을 설명한다 |
| 8. 탐색과 정렬 | [탐색](../knowledge/algorithm/searching.md), [정렬](../knowledge/algorithm/sorting.md) | 이진 탐색의 전제와 정렬의 원리, 시간과 공간, 안정성을 비교한다 |

## 진행 방식

1. 각 단계의 학습 항목과 현재 위치를 대화에서 알린다.
2. 중심 용어의 정의부터 한 번에 한 질문씩 확인한다.
3. 답변을 바탕으로 이해한 부분, 빠진 조건, 오해를 확인한다.
4. 필요한 설명과 위키 보완 후 해당 항목을 다시 확인한다.
5. 이해가 확인된 항목만 학습 완료로 표시하고 다음 항목으로 이동한다.

## 범위 구분

사용자가 지정한 필수 범위는 시간 복잡도, 배열과 연결 리스트, List와 Set, 해시 함수와 테이블, Stack과 Queue, Heap과 Priority Queue, Tree와 Binary Tree와 BST와 AVL, BST 최악 사례, 피보나치 구현, DFS와 BFS, 정렬과 탐색이다.

추가 범위는 공간 복잡도, 경우별 분석과 분할 상환, ADT와 구현의 구분, Map과 Set, 그래프 표현, 재귀와 호출 스택이다. 동적 배열 확장, 해시 충돌, 트리 순회와 정렬별 비교는 기존 필수 질문의 답변을 완성하는 세부 항목으로 포함한다.
