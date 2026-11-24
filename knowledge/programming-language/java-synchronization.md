---
type: CS Concept
title: synchronized, volatile, Atomic
description: Java 동기화 도구는 상호 배제, 가시성, 개별 연산의 원자성을 서로 다른 방식으로 제공한다.
tags: [programming-language, java-synchronization]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Java 동기화 도구는 상호 배제, 가시성, 개별 연산의 원자성을 서로 다른 방식으로 제공한다.

# 핵심 개념

- 경쟁 상태는 실행 순서에 따라 결과가 달라지는 상황이다.
- synchronized는 같은 모니터를 사용하는 구간에 상호 배제와 가시성을 제공한다.
- volatile은 가시성과 관련 순서 보장을 제공하지만 count++ 전체의 원자성을 보장하지 않는다.
- AtomicInteger.incrementAndGet은 개별 증가를 원자적으로 수행한다.

# 면접 단골 질문

- Q: AtomicInteger로 10 미만인지 확인한 뒤 증가하면 10 초과를 막는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 개별 메서드가 원자적이어도 확인 후 변경의 조합은 원자적이지 않다.

# 관련 개념

- [분야 인덱스](/programming-language/index.md)
