---
type: CS Concept
title: Cookie
description: 서버가 응답으로 설정하고 브라우저가 저장한 뒤 도메인과 경로 같은 조건에 맞는 이후 요청에 자동으로 전송할 수 있는 작은 상태 데이터.
tags: [web, cookie, browser, session, security]
difficulty: medium
frequency: high
timestamp: 2026-09-15T00:00:00Z
---

# 한 줄 정의

**쿠키(Cookie)**는 서버가 설정하고 브라우저가 저장해 조건이 맞는 이후 HTTP 요청에 자동으로 전송할 수 있는 상태 데이터다.

# 핵심 개념

## 저장과 전송

- 서버는 `Set-Cookie` 응답 헤더로 쿠키를 설정하고, 브라우저는 쿠키 저장소에 보관한다.
- 브라우저는 domain, path, 만료 시간, `SameSite` 등의 조건이 맞는 요청에 `Cookie` 헤더를 자동으로 넣는다.
- 쿠키 저장소는 [Local Storage](/web/browser-storage.md)와 별개다. Local Storage는 JavaScript가 직접 읽고 쓰며 요청에 자동 전송되지 않는다.

## 보안 속성

| 속성 | 역할 |
| --- | --- |
| `HttpOnly` | JavaScript의 쿠키 접근을 막아 XSS 노출 위험을 줄임 |
| `Secure` | HTTPS 연결에서만 전송하도록 제한 |
| `SameSite` | 교차 사이트 요청에서의 전송 정책을 제한 |
| `Max-Age` 또는 `Expires` | 쿠키의 만료 시점을 지정 |

- 쿠키에는 비밀번호처럼 민감한 값을 그대로 저장하지 않는다.
- 로그인 상태 관리에서는 보통 사용자 정보 전체가 아니라 [세션](/web/session.md)의 식별자 또는 토큰을 저장한다.

# 면접 단골 질문

- Q: 쿠키와 Local Storage의 차이는 무엇인가요?
  - 포인트: 서로 다른 브라우저 저장소이며 쿠키는 조건이 맞는 요청에 자동 전송되고 Local Storage는 JavaScript가 직접 다룸.
- Q: `HttpOnly`와 `Secure`는 각각 무엇을 막나요?
  - 포인트: JavaScript 접근 제한과 HTTPS 외 전송 제한.
- Q: 쿠키에 사용자 정보를 그대로 저장하면 안 되는 이유는 무엇인가요?
  - 포인트: 클라이언트 저장소 노출 위험. 식별자나 보호된 자격 증명만 다룸.

# 헷갈리는 점 / 함정

- **"쿠키는 Local Storage 안에 저장된다"** - 둘은 별도 저장소다.
- **"쿠키는 항상 모든 요청에 전송된다"** - domain, path, `Secure`, `SameSite` 등 조건에 따라 달라진다.
- **"HttpOnly 쿠키는 완전히 안전하다"** - JavaScript 접근을 제한할 뿐이며 CSRF 같은 별도 위협은 계속 고려해야 한다.

# 관련 개념

- [세션](/web/session.md)
- [토큰 기반 인증](/web/token.md)
- [HTTP](/web/http.md)
