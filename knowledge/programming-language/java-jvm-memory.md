---
type: CS Concept
title: JVM과 스택, 힙
description: JVM은 Java 바이트코드를 실행하고 메모리를 관리하는 가상 머신이다.
tags: [programming-language, java-jvm-memory]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

JVM은 Java 바이트코드를 실행하고 메모리를 관리하는 가상 머신이다.

# 핵심 개념

- javac가 소스를 바이트코드로 컴파일한다.
- JVM은 인터프리터와 JIT 컴파일러를 사용한다.
- 스택은 스레드별 메서드 실행 프레임을, 힙은 객체와 배열을 보관한다.
- 지역 참조 변수와 참조 대상 객체를 구분한다. 객체의 기본형 필드도 객체 안에 존재한다.

# 면접 단골 질문

- Q: 메서드가 종료돼도 그 안에서 생성한 객체가 살아 있을 수 있는 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 모든 변수가 스택에 있다는 설명은 틀리다.

# 관련 개념

- [분야 인덱스](/programming-language/index.md)

- [Java GC와 도달 가능성](/programming-language/java-gc.md)
