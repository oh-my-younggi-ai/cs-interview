---
type: CS Concept
title: Spring MVC 요청과 응답 흐름
description: Spring MVC는 Servlet 기반으로 요청을 컨트롤러에 연결하고 응답을 처리하는 웹 프레임워크다.
tags: [web, spring-mvc]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Spring MVC는 Servlet 기반으로 요청을 컨트롤러에 연결하고 응답을 처리하는 웹 프레임워크다.

# 핵심 개념

- Tomcat은 HTTP 서버와 서블릿 컨테이너 역할을 수행한다. Servlet은 요청과 응답 처리 규약이며 DispatcherServlet은 그 구현이다.
- DispatcherServlet은 HandlerMapping으로 핸들러를 찾고 HandlerAdapter를 통해 실행한다.
- 컨트롤러 매핑은 보통 시작 시 등록되며 매 요청마다 전체 메서드를 스캔하지 않는다.
- RestController는 Controller와 ResponseBody를 포함한다. GetMapping은 경로와 HTTP 메서드 매핑이다.
- HttpMessageConverter는 반환 타입과 미디어 타입 등에 따라 선택된다. Jackson은 JSON 변환 라이브러리이고 JSON은 형식이다.

# 면접 단골 질문

- Q: ResponseBody가 있으면 항상 Jackson으로 JSON을 반환하는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- ResponseBody는 응답 본문으로 처리하라는 표시이며 JSON만을 뜻하지 않는다.

# 관련 개념

- [분야 인덱스](/web/index.md)

- [Filter, Interceptor, AOP의 경계](/web/filter-interceptor.md)

- [Spring Boot](/design-pattern/spring-boot.md)
