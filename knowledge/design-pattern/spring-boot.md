---
type: CS Concept
title: Spring Boot
description: Spring Boot는 자동 설정, 스타터, 내장 서버로 Spring 애플리케이션의 구성과 실행을 간편하게 한다.
tags: [design-pattern, spring-boot]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Spring Boot는 자동 설정, 스타터, 내장 서버로 Spring 애플리케이션의 구성과 실행을 간편하게 한다.

# 핵심 개념

- 자동 설정은 클래스패스, 빈, 프로퍼티 등의 조건으로 구성을 제공한다.
- 스타터는 목적별 의존성을 묶고 Boot의 의존성 관리는 호환 버전을 제공한다.
- 내장 Tomcat 등을 이용해 별도 서버 설치 없이 실행할 수 있다.

# 면접 단골 질문

- Q: 스타터와 자동 설정은 각각 어떤 문제를 해결하는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- Spring을 대체하는 별도 DI 원리가 아니라 Spring 기반 구성을 돕는다.

# 관련 개념

- [spring-bean](/design-pattern/spring-bean.md)
- [spring-mvc](/web/spring-mvc.md)
