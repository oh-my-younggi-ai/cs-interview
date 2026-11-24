---
type: CS Concept
title: 웹 요청의 전체 흐름
description: 브라우저 URL 입력부터 DNS, TCP, TLS, HTTP 요청과 응답, 렌더링까지 이어지는 웹 통신의 큰 흐름.
tags: [network, web, dns, tcp, tls, http]
difficulty: medium
frequency: high
timestamp: 2026-09-21T00:00:00Z
---

# 한 줄 정의

**웹 요청의 전체 흐름**은 브라우저가 URL을 해석한 뒤 DNS, 전송 계층 연결, TLS, HTTP를 거쳐 응답을 받고 화면을 렌더링하는 과정이다.

# 핵심 개념

## HTTPS URL 접속 흐름

1. 브라우저가 URL의 scheme, host, path, query를 해석하고 HTTP 요청을 준비한다.
2. 브라우저와 운영체제의 캐시, `hosts` 파일에 없으면 DNS 리졸버가 도메인의 IP 주소를 찾는다. 캐시에도 없으면 리졸버는 루트, TLD, 권한 DNS 서버를 순서대로 질의한다.
3. 브라우저는 목적지 IP의 HTTPS 기본 포트 443에 [TCP 3-way Handshake](/network/three-way-handshake.md)로 연결을 수립한다.
4. TCP 연결 위에서 [TLS](/web/tls.md) handshake로 서버 인증과 세션 키 합의를 마친다.
5. TLS로 보호된 [HTTP](/web/http.md) 요청이 TCP, IP, 링크 계층으로 캡슐화되어 라우터를 거쳐 서버에 도착한다.
6. [웹 서버](/web/web-server.md)와 애플리케이션이 요청을 처리하고 HTTP 응답을 반환한다.
7. 브라우저는 응답의 HTML, CSS, JavaScript, 기타 리소스를 처리해 화면을 렌더링한다.

## 연결 종료

- HTTP의 무상태성은 연결을 매번 닫는다는 뜻이 아니다. HTTP/1.1 이후에는 연결 재사용이 일반적이다.
- 연결을 종료해야 할 때 [TCP 4-way Handshake](/network/four-way-handshake.md)를 수행한다.

# 면접 단골 질문

- Q: `https://www.google.com/`을 입력한 뒤 화면을 볼 때까지의 흐름을 설명해 보세요.
  - 포인트: URL 해석, DNS, TCP, TLS, HTTP 요청과 응답, 렌더링, 연결 재사용 또는 종료.
- Q: DNS와 TLS handshake의 순서는 어떻게 되나요?
  - 포인트: DNS로 IP를 찾고 TCP 연결을 수립한 뒤 TLS handshake를 수행.

# 헷갈리는 점 / 함정

- **"브라우저가 루트 DNS 서버에 직접 질의한다"** - 보통 브라우저는 DNS 리졸버에 질의하고, 리졸버가 필요할 때 계층 DNS를 탐색한다.
- **"화면을 띄우려면 TCP 연결을 먼저 닫아야 한다"** - 응답을 받은 뒤 렌더링하며 연결은 재사용할 수 있다.

# 관련 개념

- [TCP 3-way Handshake](/network/three-way-handshake.md)
- [TCP 4-way Handshake](/network/four-way-handshake.md)
- [IP 라우팅과 Next Hop](/network/ip-routing-and-next-hop.md)
- [TLS](/web/tls.md)
- [HTTP](/web/http.md)
- [HTTP 1.0, 1.1, 2](/web/http-versions.md)
- [웹 서버](/web/web-server.md)
- [네트워크 필수 면접 질문](/network/interview-questions.md)
