---
type: CS Concept
title: TCP 3-way Handshake
description: TCP 연결 수립 전에 양쪽의 송수신 가능 상태와 초기 순서 번호를 확인하는 SYN, SYN-ACK, ACK 교환 과정.
tags: [network, transport-layer, tcp, handshake]
difficulty: medium
frequency: high
timestamp: 2026-09-21T00:00:00Z
---

# 한 줄 정의

**TCP 3-way handshake**는 클라이언트와 서버가 TCP 연결을 수립하며 양쪽의 초기 순서 번호와 송수신 준비 상태를 확인하는 과정이다.

# 핵심 개념

## 연결 수립 순서

```text
클라이언트 -> 서버: SYN, client ISN
서버 -> 클라이언트: SYN + ACK, server ISN, client ISN + 1
클라이언트 -> 서버: ACK, server ISN + 1
```

- SYN은 TCP 헤더의 연결 수립 플래그다.
- ISN(Initial Sequence Number)은 이 연결에서 사용할 바이트 순서 번호의 시작값이다.
- 서버의 `SYN + ACK`는 클라이언트 SYN 수신 확인과 서버의 연결 수립 의사를 함께 나타낸다.

## 수립 뒤의 통신

- 연결이 수립되면 [TCP](/network/tcp.md)는 순서 있는 신뢰성 바이트 스트림을 제공한다.
- HTTPS에서는 TCP 연결 수립 뒤 [TLS](/web/tls.md) handshake를 수행하고, 그 위에서 HTTP 데이터를 전송한다.

# 면접 단골 질문

- Q: TCP 3-way handshake의 메시지 순서를 설명해 보세요.
  - 포인트: SYN, SYN + ACK, ACK와 양쪽의 초기 순서 번호 확인.
- Q: 두 번째 메시지가 ACK만이 아닌 SYN + ACK인 이유는 무엇인가요?
  - 포인트: 서버도 자신의 송신 준비 상태와 초기 순서 번호를 알려야 함.

# 헷갈리는 점 / 함정

- **"3-way handshake가 HTTP 요청마다 수행된다"** - TCP 연결 단위의 과정이며 지속 연결에서는 여러 HTTP 요청이 하나의 연결을 재사용할 수 있다.
- **"ACK는 마지막으로 받은 패킷 번호다"** - ACK는 다음으로 기대하는 바이트 번호를 나타낸다.

# 관련 개념

- [TCP](/network/tcp.md)
- [TCP 4-way Handshake](/network/four-way-handshake.md)
- [Socket](/network/socket.md)
- [TLS](/web/tls.md)
