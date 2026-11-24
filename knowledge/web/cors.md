---
type: CS Concept
title: CORS
description: 브라우저가 다른 출처의 응답을 JavaScript에서 읽도록 서버가 허용하는 HTTP 기반 보안 규칙.
tags: [web, cors, same-origin-policy, security, http]
difficulty: medium
frequency: high
timestamp: 2026-09-21T00:00:00Z
---

# 한 줄 정의

**CORS(Cross-Origin Resource Sharing)**는 서버가 HTTP 응답 헤더로 다른 출처의 브라우저 JavaScript에 자원 접근을 허용하는 규칙이다.

# 핵심 개념

## 출처와 동일 출처 정책

- 출처(origin)는 scheme, host, port의 조합이다.
- `http://localhost:3000`과 `https://api.example.com`은 서로 다른 출처다.
- 브라우저의 동일 출처 정책은 악성 사이트가 사용자의 인증된 다른 사이트 응답을 JavaScript로 읽는 일을 막는다.
- CORS는 서버가 `Access-Control-Allow-Origin` 같은 응답 헤더로 이 제한을 완화하는 방식이다.

## Preflight request

- 일부 교차 출처 요청은 실제 요청 전에 `OPTIONS` 요청을 보낸다.
- 서버는 허용할 출처, 메서드, 요청 헤더를 응답 헤더로 알려 준다.
- 브라우저는 허용된 경우에만 실제 요청을 보낸다.

# 면접 단골 질문

- Q: CORS는 무엇이며 왜 필요한가요?
  - 포인트: 서로 다른 출처의 응답 읽기를 서버가 허용하는 규칙, 동일 출처 정책의 보안 경계.
- Q: Preflight request는 무엇을 확인하나요?
  - 포인트: OPTIONS로 출처, 메서드, 헤더 허용 여부를 확인한 뒤 실제 요청 전송.

# 헷갈리는 점 / 함정

- **"CORS는 서버 간 요청을 막는다"** - CORS는 브라우저가 적용하는 정책이며 서버 간 HTTP 통신에는 적용되지 않는다.
- **"CORS는 요청 자체를 항상 차단한다"** - 상황에 따라 요청은 전송될 수 있지만, 브라우저 JavaScript의 응답 읽기가 제한된다.

# 관련 개념

- [HTTP](/web/http.md)
- [웹 서버](/web/web-server.md)
