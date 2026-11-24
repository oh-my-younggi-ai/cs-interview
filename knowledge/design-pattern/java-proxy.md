---
type: CS Concept
title: 프록시와 JDK 동적 프록시
description: 프록시는 실제 객체 대신 요청을 받아 부가 동작을 수행하고 위임하는 대리 객체다.
tags: [design-pattern, java-proxy]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

프록시는 실제 객체 대신 요청을 받아 부가 동작을 수행하고 위임하는 대리 객체다.

# 핵심 개념

- 직접 작성한 프록시는 개발자가 대리 클래스를 만든다.
- JDK 동적 프록시는 Proxy.newProxyInstance로 인터페이스 기반 프록시를 실행 중 생성한다.
- 인자는 클래스 로더, 구현할 인터페이스 목록, InvocationHandler다.
- 핸들러의 method와 args를 이용해 실제 객체로 위임한다.

# 면접 단골 질문

- Q: 동적 프록시에서 Java가 생성하는 부분과 개발자가 작성하는 부분은 무엇인가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 동적 프록시도 프록시의 한 종류다.

# 관련 개념

- [java-reflection](/programming-language/java-reflection.md)

- [Spring AOP와 내부 호출](/design-pattern/spring-aop.md)
