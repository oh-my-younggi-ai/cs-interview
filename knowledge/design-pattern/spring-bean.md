---
type: CS Concept
title: Spring 컨테이너와 빈
description: Spring 컨테이너는 객체의 생성, 연결, 생명주기를 관리하며 빈은 관리 대상 객체다.
tags: [design-pattern, spring-bean]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Spring 컨테이너는 객체의 생성, 연결, 생명주기를 관리하며 빈은 관리 대상 객체다.

# 핵심 개념

- Component와 그 특수화인 Service, Controller 등은 스캔 대상 빈 정의를 제공한다.
- Configuration의 Bean 메서드는 반환할 객체의 생성 방법을 등록한다. 외부 라이브러리에도 쓸 수 있다.
- 기본 singleton은 컨테이너 안에서 빈 정의별로 공유한다. prototype은 컨테이너에 요청할 때 새로 만든다.
- singleton 생성자에 prototype을 한 번 주입하면 그 참조를 계속 쓴다.
- 생성자 주입 후 PostConstruct로 준비 작업을 수행할 수 있다. PreDestroy는 종료 자원 정리에 사용한다.

# 면접 단골 질문

- Q: prototype 빈을 singleton 서비스에 주입하면 매 호출마다 새 객체인가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- prototype의 소멸 콜백은 컨테이너가 자동 관리하지 않는다. singleton은 스레드 안전성 보장이 아니다.

# 관련 개념

- [spring-ioc-di](/design-pattern/spring-ioc-di.md)

- [Spring Boot](/design-pattern/spring-boot.md)
