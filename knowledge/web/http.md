---
type: CS Concept
title: HTTP
description: 클라이언트와 서버가 리소스를 요청하고 응답하기 위해 메서드, 요청 대상, 헤더, 본문, 상태 코드를 정의한 애플리케이션 계층 프로토콜.
tags: [web, http, client-server, stateless, https]
difficulty: medium
frequency: high
timestamp: 2026-09-15T00:00:00Z
---

# 한 줄 정의

**HTTP(Hypertext Transfer Protocol)**는 클라이언트와 서버가 리소스를 요청하고 응답하기 위한 애플리케이션 계층 프로토콜이다.

# 핵심 개념

## 요청과 응답 메시지

- HTTP 요청은 메서드, 요청 대상, 헤더, 선택적 본문으로 구성된다.
- 요청 대상은 보통 경로와 쿼리 문자열로 표현한다. `/products/42?include=reviews`에서 `/products/42`는 경로이고 `include=reviews`는 추가 조건이다.
- HTTP 응답은 상태 코드, 헤더, 선택적 본문으로 구성된다.
- HTML, JSON, 이미지, 파일 등 여러 리소스 표현을 본문으로 전송할 수 있다. HTTP가 JSON 또는 HTML만을 위한 프로토콜은 아니다.

```http
PATCH /users/7 HTTP/1.1
Content-Type: application/json

{"nickname":"giyoung"}
```

## 메서드와 상태 코드

| 메서드 | 보통의 의도 |
| --- | --- |
| `GET` | 리소스 조회 |
| `POST` | 리소스 생성 또는 서버 처리 요청 |
| `PUT` | 리소스 전체 교체 |
| `PATCH` | 리소스 일부 수정 |
| `DELETE` | 리소스 삭제 |
| `OPTIONS` | 서버가 허용하는 통신 옵션 확인 |
| `HEAD` | GET과 같은 헤더만 조회 |

| 상태 코드 | 의미 |
| --- | --- |
| `200 OK` | 요청을 성공적으로 처리함 |
| `201 Created` | 새 리소스를 생성함 |
| `204 No Content` | 성공했지만 응답 본문이 없음 |
| `400 Bad Request` | 요청 형식 또는 값이 잘못됨 |
| `401 Unauthorized` | 인증 정보가 없거나 유효하지 않음 |
| `403 Forbidden` | 인증됐지만 작업 권한이 없음 |
| `404 Not Found` | 대상 리소스가 없음 |
| `409 Conflict` | 현재 리소스 상태와 충돌함 |
| `500 Internal Server Error` | 서버 내부에서 예상하지 못한 오류가 발생함 |

- `POST` 성공이 항상 `200 OK`인 것은 아니다. 새 리소스를 생성했다면 보통 `201 Created`가 더 정확하다.
- 상태 코드는 처리 결과를 나타내며, 메서드가 실제 구현을 강제하지는 않는다. API 설계자가 메서드의 통상적 의미와 일관되게 구현해야 한다.

## 멱등성과 요청 데이터

- GET은 리소스 조회에 사용하며 조건은 보통 path 또는 query string에 담는다. request body는 일반적으로 사용하지 않는다.
- POST는 처리할 데이터를 보통 request body에 담아 제출한다. REST API에서는 새 리소스 생성에 주로 사용한다.
- PUT과 DELETE는 같은 요청을 반복해도 최종 리소스 상태가 같으므로 보통 멱등적이다.
- PATCH는 일부 변경을 표현하며 구현 방식에 따라 멱등적일 수도, 아닐 수도 있다. `이름을 A로 변경`은 멱등적이지만 `조회 수를 1 증가`는 아니다.
- OPTIONS는 [CORS](/web/cors.md) preflight에서 실제 요청에 사용할 출처, 메서드, 헤더 허용 여부를 확인하는 데도 사용한다.

## 무상태성과 상태 관리

- HTTP 서버는 기본적으로 이전 요청의 로그인 여부나 장바구니 같은 애플리케이션 상태를 기억하지 않는다.
- 로그인 상태를 이어가려면 서버가 쿠키에 세션 ID 또는 서명된 토큰을 내려 주고, 클라이언트가 이후 요청의 `Cookie` 또는 `Authorization` 헤더로 식별 정보를 다시 보내야 한다.
- 쿠키에 비밀번호 같은 민감한 정보를 그대로 저장하지 않는다.

## 연결 관리과 HTTPS

- 무상태성은 이전 요청의 애플리케이션 상태를 보관하지 않는다는 뜻이며, 네트워크 연결을 매번 끊는다는 뜻은 아니다.
- HTTP/1.1은 지속 연결을 기본으로 사용하며 HTTP/2와 HTTP/3도 연결을 재사용한다. 따라서 현대 HTTP의 본질적 특성으로는 비연결성보다 무상태성이 더 중요하다.
- HTTPS는 HTTP에 TLS(Transport Layer Security)를 적용한 통신이다. 전송 중 데이터의 기밀성, 무결성, 서버 인증을 제공한다.

# 면접 단골 질문

- Q: HTTP 요청 메시지의 구성 요소를 설명해 보세요.
  - 포인트: 메서드, 요청 대상, 헤더, 선택적 본문. 경로와 쿼리 문자열의 구분.
- Q: `POST` 요청이 성공했을 때 언제 `201 Created`를 사용하나요?
  - 포인트: 새 리소스를 생성했을 때. 단순 처리 성공과 생성 결과를 구분.
- Q: HTTP의 무상태성 때문에 로그인 상태는 어떻게 유지하나요?
  - 포인트: 서버가 이전 요청을 자동으로 기억하지 않음. 쿠키, 세션 ID, 토큰을 다음 요청에 다시 전송.
- Q: HTTPS가 제공하는 보안 속성은 무엇인가요?
  - 포인트: TLS, 기밀성, 무결성, 서버 인증.

# 헷갈리는 점 / 함정

- **"GET과 POST는 헤더에 들어간다"** - 둘은 헤더가 아니라 요청 시작 줄의 HTTP 메서드다.
- **"HTTP는 HTML과 JSON만 전송한다"** - HTTP 본문은 다양한 리소스 표현을 담을 수 있다.
- **"무상태이므로 응답마다 연결을 끊는다"** - 상태 보관과 연결 재사용은 별개의 문제다.
- **"HTTPS는 데이터를 암호화하기만 한다"** - TLS는 기밀성뿐 아니라 무결성과 서버 인증도 제공한다.

# 관련 개념

- [URI](/web/uri.md)
- [쿠키](/web/cookie.md)
- [세션](/web/session.md)
- [토큰 기반 인증](/web/token.md)
- [HTTP 캐싱](/web/http-cache.md)
- [웹 서버](/web/web-server.md)
- [Socket](/network/socket.md)
- [TLS Handshake](/web/tls.md)
- [CORS](/web/cors.md)
- [REST와 HATEOAS](/web/rest.md)
- [HTTP 1.0, 1.1, 2](/web/http-versions.md)
- [서버 푸시: 폴링, 롱폴링, 웹소켓, 모바일 푸시](/system-design/server-push.md)
