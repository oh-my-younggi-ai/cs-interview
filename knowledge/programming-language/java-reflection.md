---
type: CS Concept
title: Java 리플렉션
description: 리플렉션은 실행 중 클래스와 메서드 정보를 조사하고 생성, 호출 등에 사용하는 기능이다.
tags: [programming-language, java-reflection]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

리플렉션은 실행 중 클래스와 메서드 정보를 조사하고 생성, 호출 등에 사용하는 기능이다.

# 핵심 개념

- getClass로 타입 정보를 얻고 getMethod로 메서드를 찾는다.
- Method.invoke(target, args)는 대상 객체에서 메서드를 실행한다.
- 프레임워크가 사용자 클래스를 일반화해 처리하는 데 활용한다.

# 면접 단골 질문

- Q: 컴파일 시점의 직접 호출과 리플렉션 호출은 어떤 차이가 있는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 런타임은 프로그램이 실제 동작하는 시간이다.

# 관련 개념

- [분야 인덱스](/programming-language/index.md)

- [프록시와 JDK 동적 프록시](/design-pattern/java-proxy.md)
