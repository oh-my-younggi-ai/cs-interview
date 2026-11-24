---
type: CS Concept
title: Java 람다와 Stream
description: 람다는 함수형 인터페이스의 동작을 표현하고 Stream은 데이터 처리 파이프라인을 구성한다.
tags: [programming-language, java-lambda-stream]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

람다는 함수형 인터페이스의 동작을 표현하고 Stream은 데이터 처리 파이프라인을 구성한다.

# 핵심 개념

- 함수형 인터페이스는 추상 메서드가 하나인 인터페이스다.
- filter, map은 Stream을 반환하는 중간 연산이다.
- toList, count, forEach, findFirst는 최종 연산이다.
- 최종 연산이 실행을 유발하지만 최적화로 일부 중간 연산은 생략될 수 있다.
- 순차 filter-map은 원소별로 진행할 수 있다. sorted는 데이터를 모아야 한다.

# 면접 단골 질문

- Q: Stream은 모든 원소를 모든 단계에서 항상 처리하는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 최종 연산이 항상 값을 모아 반환하는 것은 아니다. 병렬 Stream도 가능하다.

# 관련 개념

- [java-generics](/programming-language/java-generics.md)
