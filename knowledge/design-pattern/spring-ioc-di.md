---
type: CS Concept
title: Spring IoC와 DI
description: IoC는 제어권을 외부에 맡기는 원리이며 DI는 의존 객체를 외부에서 전달하는 방식이다.
tags: [design-pattern, spring-ioc-di]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

IoC는 제어권을 외부에 맡기는 원리이며 DI는 의존 객체를 외부에서 전달하는 방식이다.

# 핵심 개념

- 외부는 사용하는 클래스 바깥을 뜻하며 애플리케이션 바깥이 아니다.
- 직접 연결하면 main 등이 생성자를 호출한다. Spring에서는 컨테이너가 생성과 연결을 담당한다.
- Payment 인터페이스를 주입받으면 구체 구현의 생성과 교체를 외부에서 결정할 수 있다.

# 면접 단골 질문

- Q: 생성자는 있는데 프로젝트 어디에도 new Controller가 없어도 동작하는 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- DI와 IoC는 같은 범위의 개념이 아니다.

# 관련 개념

- [분야 인덱스](/design-pattern/index.md)

- [Spring 컨테이너와 빈](/design-pattern/spring-bean.md)
