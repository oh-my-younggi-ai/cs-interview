---
type: CS Concept
title: REST와 HATEOAS
description: URI로 리소스를 식별하고 HTTP 메서드로 의도를 표현하며, HATEOAS로 다음 가능한 행동을 링크로 제공하는 API 설계 원칙.
tags: [web, rest, hateoas, http, api]
difficulty: medium
frequency: high
timestamp: 2026-09-21T00:00:00Z
---

# 한 줄 정의

**REST**는 URI로 리소스를 식별하고 HTTP의 일관된 인터페이스를 활용해 리소스 상태 표현을 주고받는 아키텍처 스타일이다.

# 핵심 개념

## 리소스와 HTTP 메서드

- URI는 API 자체가 아니라 사용자, 주문, 상품 같은 리소스를 식별한다.
- HTTP 메서드는 리소스에 대한 의도를 표현한다. 예를 들어 `GET /users/42`는 조회, `DELETE /users/42`는 삭제를 요청한다.
- URI에는 보통 `getUser` 같은 동사보다 `/users/42` 같은 리소스 명사를 사용한다.

## REST 제약 조건과 RESTful

- REST는 HTTP 프로토콜 자체가 아니라 웹 아키텍처 스타일이다. HTTP는 REST 원칙을 표현하는 데 자주 사용한다.
- 클라이언트-서버 분리, 무상태성, 캐시 가능성, 계층화, 일관된 인터페이스가 핵심 제약이다. code-on-demand는 선택적 제약이다.
- 무상태성은 서버가 이전 요청의 상태를 자동으로 기억하지 않는다는 뜻이다. 요청에 필요한 인증 정보 같은 맥락을 포함해야 한다.
- RESTful API는 이런 제약을 모두 기계적으로 만족한다는 뜻보다, 리소스 URI와 HTTP 메서드의 의미를 일관되게 적용한다는 실무 표현으로 자주 쓰인다.

## HATEOAS

- HATEOAS(Hypermedia As The Engine Of Application State)는 서버가 응답에 현재 리소스에서 가능한 다음 행동과 URI를 링크로 제공하는 방식이다.
- 예를 들어 주문 상태가 `READY`일 때 응답은 결제와 취소 링크를 제공하고, 취소된 주문에는 결제 링크를 제공하지 않을 수 있다.
- 클라이언트는 다음 URI를 모두 하드코딩하지 않고 응답 링크를 따라갈 수 있다.

# 면접 단골 질문

- Q: RESTful API에서 URI와 HTTP 메서드는 각각 무엇을 표현하나요?
  - 포인트: URI는 리소스 식별, HTTP 메서드는 리소스에 대한 의도.
- Q: HATEOAS는 무엇인가요?
  - 포인트: 현재 상태에서 가능한 다음 행동과 그 URI를 응답 링크로 제공.

# 헷갈리는 점 / 함정

- **"REST는 HTTP API의 공식 규격이다"** - REST는 아키텍처 스타일이며 모든 HTTP API가 모든 제약을 완전하게 적용하는 것은 아니다.
- **"URI가 API 동작을 표현한다"** - 동작 의도는 HTTP 메서드가 표현하고 URI는 대상 리소스를 식별한다.
- **"REST는 HTTP 규격이다"** - REST는 아키텍처 스타일이고 HTTP는 이를 구현할 때 주로 사용하는 프로토콜이다.

# 관련 개념

- [HTTP](/web/http.md)
- [URI](/web/uri.md)
- [설계에서의 API 정의](/system-design/system-design-api.md)
