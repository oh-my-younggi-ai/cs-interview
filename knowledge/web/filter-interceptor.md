---
type: CS Concept
title: Filter, Interceptor, AOP의 경계
description: Filter는 서블릿 경계에서, Interceptor는 Spring MVC 핸들러 실행 경계에서 동작한다.
tags: [web, filter-interceptor]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Filter는 서블릿 경계에서, Interceptor는 Spring MVC 핸들러 실행 경계에서 동작한다.

# 핵심 개념

- 요청 흐름은 Tomcat, Filter, DispatcherServlet, HandlerMapping, Interceptor, 컨트롤러다.
- Filter는 chain을 진행하지 않고 응답해 차단할 수 있고 응답 후처리도 가능하다.
- Interceptor의 preHandle은 선택된 핸들러 정보를 확인할 수 있다.
- REST 본문은 핸들러 처리 중 작성될 수 있어 postHandle을 본문 수정 지점으로 가정하지 않는다.
- AOP는 서비스 등 HTTP 처리 밖의 메서드 경계에도 적용한다.

# 면접 단골 질문

- Q: 컨트롤러 애너테이션 기반 검사와 공통 서비스 시간 측정은 각각 어디에 두겠는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 요청 전처리와 응답 후처리 모두 가능하나 실행 경계와 제공 정보가 다르다.

# 관련 개념

- [spring-mvc](/web/spring-mvc.md)
- [spring-aop](/design-pattern/spring-aop.md)
