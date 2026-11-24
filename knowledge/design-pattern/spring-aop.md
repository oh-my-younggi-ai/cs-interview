---
type: CS Concept
title: Spring AOP와 내부 호출
description: Spring AOP는 프록시를 이용해 대상 메서드에 공통 기능을 적용한다.
tags: [design-pattern, spring-aop]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Spring AOP는 프록시를 이용해 대상 메서드에 공통 기능을 적용한다.

# 핵심 개념

- 실행 시간 측정, 로깅 등을 업무 코드에서 분리한다.
- Around advice의 proceed는 다음 처리 또는 대상 호출을 진행한다.
- 프록시를 통과하고 적용 조건에 맞는 호출에 advice가 동작한다.
- this.method 내부 호출은 실제 객체에서 직접 진행되어 해당 메서드의 advice를 새로 적용하지 않는다.

# 면접 단골 질문

- Q: 외부 메서드가 프록시를 통과했는데도 내부 Transactional이 적용되지 않는 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 프록시를 한 번 통과했다고 이후 모든 내부 호출이 가로채지는 것은 아니다.

# 관련 개념

- [java-proxy](/design-pattern/java-proxy.md)

- [Filter, Interceptor, AOP의 경계](/web/filter-interceptor.md)

- [Spring Transactional과 롤백](/jpa/spring-transactional.md)
