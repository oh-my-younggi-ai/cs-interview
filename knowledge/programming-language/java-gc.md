---
type: CS Concept
title: Java GC와 도달 가능성
description: GC는 루트에서 도달할 수 없어진 객체의 메모리를 회수한다.
tags: [programming-language, java-gc]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

GC는 루트에서 도달할 수 없어진 객체의 메모리를 회수한다.

# 핵심 개념

- 스택의 활성 참조와 static 필드 등에서 이어지는 참조 경로를 고려한다.
- null 대입은 참조 하나를 끊으며 즉시 회수를 보장하지 않는다.
- 사용하지 않는 객체도 static 컬렉션 등에 계속 연결돼 있으면 누수가 가능하다.

# 면접 단골 질문

- Q: GC가 있는데도 메모리 누수가 생길 수 있는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 개발자가 불필요하다고 판단한 것과 도달 불가능한 것은 다르다.

# 관련 개념

- [java-jvm-memory](/programming-language/java-jvm-memory.md)
