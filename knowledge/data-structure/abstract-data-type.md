---
type: CS Concept
title: 추상 자료형과 구현
description: 추상 자료형은 데이터와 가능한 연산의 의미를 정의하고, 자료구조 구현은 그 연산을 저장 방식과 알고리즘으로 실현한다.
tags: [data-structure, interview]
difficulty: medium
frequency: high
timestamp: 2026-10-10T00:00:00Z
---

# 한 줄 정의

추상 자료형은 데이터와 가능한 연산의 의미를 정의하고, 자료구조 구현은 그 연산을 저장 방식과 알고리즘으로 실현한다.

# 핵심 개념

- List는 순서와 위치 기반 연산, Set은 중복 없는 원소, Map은 키와 값의 대응 관계를 표현한다.
- Stack, Queue, Priority Queue는 어떤 원소를 먼저 꺼내는지에 관한 연산 규칙을 정의한다.
- List는 배열이나 연결 리스트로 구현할 수 있다. 같은 추상 자료형이라도 연산 비용은 구현에 따라 다르다.
- Priority Queue는 이진 힙 등으로 구현할 수 있다. 우선순위 큐와 힙은 동의어가 아니다.
- Java의 인터페이스와 구현 클래스를 연결해서 설명할 수 있지만 ADT가 특정 언어의 인터페이스 문법 자체를 뜻하지는 않는다.

# 면접 단골 질문

- Q: List와 연결 리스트는 같은 개념인가요?
  - 포인트: 연산 계약과 저장 구조를 분리하고 ArrayList와 LinkedList를 예로 든다.

# 헷갈리는 점 / 함정

- 인터페이스 이름만 보고 시간 복잡도를 확정하지 않는다.

# 관련 개념

- [List, Set, Map의 차이](/data-structure/list-set-map.md)
- [배열, 동적 배열과 연결 리스트](/data-structure/array-and-linked-list.md)
- [Heap과 Priority Queue](/data-structure/heap-priority-queue.md)
- [Stack, Queue와 Deque](/data-structure/stack-queue-deque.md)
