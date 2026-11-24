---
type: CS Concept
title: 네트워크 필수 면접 질문
description: 웹 통신, 전송 계층, 보안, HTTP, 계층 모델, 웹 서버를 빠르게 점검하는 네트워크 필수 면접 질문 모음.
tags: [network, web, interview, tcp, http]
difficulty: medium
frequency: high
timestamp: 2026-09-21T00:00:00Z
---

# 한 줄 정의

**네트워크 필수 면접 질문**은 웹 통신과 네트워크 기본기를 점검할 때 반복해서 사용하는 핵심 질문 모음이다.

# 핵심 개념

## 웹 통신 흐름

- [웹 요청의 전체 흐름](/network/web-request-flow.md): `https://www.google.com/` 접속 때 URL 해석부터 렌더링까지의 과정을 설명해 보세요.
- [TLS Handshake](/web/tls.md): HTTP와 HTTPS의 차이와 TLS handshake를 설명해 보세요.

## 전송 계층

- [TCP와 UDP](/network/tcp-vs-udp.md): TCP와 UDP의 차이와 선택 기준을 설명해 보세요.
- [TCP 3-way Handshake](/network/three-way-handshake.md): TCP 연결은 왜, 어떤 순서로 수립하나요?
- [TCP 4-way Handshake](/network/four-way-handshake.md): TCP 연결 해제에 왜 네 단계가 필요한가요?

## IP와 링크 계층

- [IP Address](/network/ip-address.md), [MAC Address](/network/mac-address.md): IP 주소와 MAC 주소의 역할과 사용 범위를 비교해 보세요.
- [ARP와 RARP](/network/arp-rarp.md): ARP와 RARP는 각각 어떤 주소를 알고 있을 때 어떤 주소를 찾나요?
- [캡슐화, 역캡슐화, PDU](/network/encapsulation-and-pdu.md): 계층별 PDU와 캡슐화, 역캡슐화 과정을 설명해 보세요.
- [IP 라우팅과 Next Hop](/network/ip-routing-and-next-hop.md): IP 주소만으로 다른 네트워크의 목적지까지 패킷이 전달되는 흐름을 설명해 보세요.

## HTTP와 웹 API

- [HTTP](/web/http.md): GET과 POST의 차이, PUT, PATCH, DELETE의 역할을 설명해 보세요.
- [REST와 HATEOAS](/web/rest.md): RESTful API에서 URI와 HTTP 메서드의 역할, HATEOAS를 설명해 보세요.
- [CORS](/web/cors.md): CORS와 preflight request를 설명해 보세요.
- [HTTP 1.0, 1.1, 2](/web/http-versions.md): HTTP 버전별 연결 관리와 다중화 차이를 설명해 보세요.
- [Cookie](/web/cookie.md), [Session](/web/session.md): 쿠키와 세션의 저장 위치, 요청 전송, 로그인 상태 유지 흐름을 비교해 보세요.

## 계층 모델과 웹 서버

- [OSI 7계층과 TCP/IP 4계층](/network/network-layer-models.md): 계층 모델의 목적과 두 모델의 대응을 설명해 보세요.
- [웹 서버](/web/web-server.md): Apache, Nginx 같은 웹 서버는 어느 계층에서 동작하며 어떤 역할을 하나요?
- [웹 서버](/web/web-server.md): L4와 L7 라우팅은 각각 어떤 정보를 기준으로 요청을 분기하나요?

# 면접 단골 질문

- Q: 답변을 시작할 때 어떤 구성을 사용하면 좋나요?
  - 포인트: 한 줄 정의, 핵심 흐름 또는 비교 기준, 사용 예시나 예외 순서로 짧게 구성.
- Q: 깊은 꼬리질문이 나오면 무엇을 먼저 구분하나요?
  - 포인트: 계층, 연결 단위와 요청 단위, 프로토콜 자체 보장과 애플리케이션 구현을 구분.

# 헷갈리는 점 / 함정

- **"네트워크 질문은 TCP와 IP만 다룬다"** - DNS, TLS, HTTP, CORS, 웹 서버도 실제 웹 통신 면접에서 함께 묻는다.
- **"질문집이 상세 설명을 대체한다"** - 질문집은 빠른 점검용이며 상세 개념과 면접 포인트는 연결된 페이지를 따른다.

# 관련 개념

- [웹 요청의 전체 흐름](/network/web-request-flow.md)
- [TCP와 UDP](/network/tcp-vs-udp.md)
- [TCP 3-way Handshake](/network/three-way-handshake.md)
- [TLS Handshake](/web/tls.md)
- [HTTP](/web/http.md)
