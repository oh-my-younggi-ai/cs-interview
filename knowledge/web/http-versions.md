---
type: CS Concept
title: HTTP 1.0, 1.1, 2
description: 연결 재사용과 다중화의 발전으로 HTTP 요청과 응답의 연결 비용과 대기 문제를 줄여 온 버전별 차이.
tags: [web, http, http-1-0, http-1-1, http-2, multiplexing]
difficulty: medium
frequency: high
timestamp: 2026-09-26T00:00:00Z
---

# 한 줄 정의

**HTTP 1.0, 1.1, 2**는 요청과 응답을 전달할 때 연결 재사용과 다중화를 발전시켜 연결 비용과 응답 대기 문제를 줄여 온 버전들이다.

# 핵심 개념

| 버전 | 핵심 변화 | 한계 또는 특징 |
| --- | --- | --- |
| HTTP/1.0 | 요청 하나와 응답 하나 뒤 TCP 연결 종료가 기본 | 리소스마다 handshake 비용 반복 |
| HTTP/1.1 | 지속 연결을 기본으로 해 하나의 TCP 연결 재사용 | 앞선 응답이 늦으면 뒤 응답도 기다리는 HTTP 수준 HOL Blocking |
| HTTP/2 | 하나의 TCP 연결 안에서 여러 stream을 frame 단위로 다중화, 헤더 압축 | TCP 패킷 유실 시 연결의 모든 stream이 복구를 기다릴 수 있음 |

## HTTP/1.1의 지속 연결

- HTTP/1.0에서는 keep-alive가 확장 기능이었지만 HTTP/1.1에서는 지속 연결이 기본이다.
- HTML, CSS, JavaScript, 이미지처럼 여러 리소스를 받을 때 TCP 연결 수립 비용을 줄인다.
- HTTP pipelining이 정의됐지만 응답 순서 대기와 구현 호환성 문제로 널리 쓰이지 않았다.

## HTTP/2의 다중화

- 요청과 응답을 독립적인 stream으로 나누고, 각 stream을 작은 binary frame으로 나눠 섞어 전송한다.
- 느린 응답의 frame이 있어도 다른 stream의 frame은 먼저 전송할 수 있다.
- HTTP 계층의 대기 문제는 줄지만, TCP의 순서 보장 특성에 따른 연결 전체 대기는 남는다.

# 면접 단골 질문

- Q: HTTP/1.0과 HTTP/1.1의 연결 관리 차이는 무엇인가요?
  - 포인트: 요청마다 연결 종료 대 지속 연결 기본.
- Q: HTTP/1.1과 HTTP/2의 Head-of-Line Blocking 차이는 무엇인가요?
  - 포인트: HTTP/2는 다중화로 HTTP 수준 대기를 줄이지만 TCP 수준 대기는 남음.
- Q: HTTP/2의 다중화는 어떻게 동작하나요?
  - 포인트: 여러 stream의 binary frame을 한 TCP 연결에 섞어 전송.

# 헷갈리는 점 / 함정

- **"HTTP/2는 TCP를 사용하지 않는다"** - HTTP/2는 보통 TCP 위에서 동작한다.
- **"HTTP/2에서는 어떤 종류의 HOL Blocking도 없다"** - HTTP 계층 대기는 줄지만 TCP 패킷 유실의 영향은 남는다.

# 관련 개념

- [HTTP](/web/http.md)
- [TCP](/network/tcp.md)
- [웹 요청의 전체 흐름](/network/web-request-flow.md)
- [네트워크 필수 면접 질문](/network/interview-questions.md)
