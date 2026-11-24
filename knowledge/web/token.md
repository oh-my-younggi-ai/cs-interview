---
type: CS Concept
title: Token-Based Authentication
description: 클라이언트가 access token을 요청마다 제출하고 서버가 서명 검증 또는 토큰 조회로 사용자 인증과 권한을 판단하는 방식.
tags: [web, authentication, token, jwt, authorization]
difficulty: medium
frequency: high
timestamp: 2026-09-15T00:00:00Z
---

# 한 줄 정의

**토큰 기반 인증**은 클라이언트가 access token을 매 요청에 제출하고 서버가 이를 검증해 사용자 인증과 권한을 판단하는 방식이다.

# 핵심 개념

## 전달과 검증

- 토큰은 보통 `Authorization: Bearer <access-token>` 헤더로 보낸다.
- JWT(JSON Web Token)는 사용자 ID, 권한, 만료 시각 같은 claim을 담고 서명으로 위변조를 검증할 수 있는 토큰 형식이다.
- opaque token은 의미를 해석할 수 없는 식별자만 담고, 서버 또는 인증 서버가 저장소 조회로 유효성과 사용자를 확인한다.
- 토큰이 항상 사용자 정보를 직접 담는 것은 아니다.

## 세션과의 비교

| 기준 | [세션](/web/session.md) | 토큰 |
| --- | --- | --- |
| 상태와 검증 정보 | 서버 세션 저장소 | JWT의 서명된 claim 또는 opaque token 조회 |
| 요청 전달 | 보통 Cookie의 세션 ID | 보통 Authorization 헤더의 Bearer token |
| 즉시 폐기 | 서버 세션 삭제로 가능 | JWT는 만료 전 즉시 폐기가 더 까다로움 |

- JWT도 만료, Refresh Token, 폐기 목록 같은 상태를 서버가 관리할 수 있다. 토큰 방식이 항상 완전한 무상태라는 뜻은 아니다.
- Bearer token을 가진 주체는 그 토큰을 사용할 수 있으므로 유출을 방지해야 한다.

# 면접 단골 질문

- Q: JWT와 opaque token의 차이는 무엇인가요?
  - 포인트: claim과 서명 검증 대 식별자와 서버 조회.
- Q: 세션 기반 인증과 JWT 기반 인증의 로그아웃 처리 차이는 무엇인가요?
  - 포인트: 서버 세션 삭제는 즉시 무효화 가능, JWT는 만료 전 폐기 정책이 필요.
- Q: access token은 보통 어떻게 전달하나요?
  - 포인트: `Authorization: Bearer` 헤더.

# 헷갈리는 점 / 함정

- **"모든 토큰은 JWT다"** - opaque token처럼 식별자만 담는 형식도 있다.
- **"JWT는 서버 상태가 전혀 없다"** - Refresh Token, 폐기 정책, 사용자 상태 확인이 필요할 수 있다.
- **"토큰을 쿠키에 저장하면 세션 방식이 된다"** - 전달 저장소와 인증 방식은 별개다.

# 관련 개념

- [세션](/web/session.md)
- [쿠키](/web/cookie.md)
- [HTTP](/web/http.md)
