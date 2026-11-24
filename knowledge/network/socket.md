---
type: CS Concept
title: Socket
description: 애플리케이션이 운영체제의 네트워크 기능을 통해 TCP 또는 UDP 데이터를 송수신하도록 만드는 통신 endpoint 객체.
tags: [network, socket, endpoint, tcp, udp]
difficulty: medium
frequency: high
timestamp: 2026-09-14T00:00:00Z
---

# 한 줄 정의

**Socket**은 애플리케이션이 운영체제의 네트워크 기능을 통해 TCP 또는 UDP 데이터를 송수신하도록 만드는 통신 endpoint 객체다.

# 핵심 개념

## 주소와 Socket 객체의 역할

- IP 주소는 네트워크에서 호스트의 네트워크 인터페이스를 식별한다.
- [Port](/network/port.md)는 호스트 내부에서 수신할 전송 계층 endpoint를 구분하는 16비트 식별자다.
- Socket은 프로그램이 생성해 `bind`, `connect`, `send`, `receive`, `close` 같은 통신 동작을 운영체제에 요청하는 객체다.
- Socket과 Port는 같은 것이 아니다. Port는 주소의 일부이고, Socket은 그 주소와 프로토콜을 사용해 통신하는 운영체제 객체다.

## TCP 서버의 listening Socket과 connected Socket

TCP 서버는 `bind`로 Socket에 로컬 IP와 Port를 할당하고, `listen`으로 새 연결을 받을 준비를 한다.

| 구분 | listening Socket | connected Socket |
| --- | --- | --- |
| 역할 | 새 TCP 연결 접수 | 특정 클라이언트와 데이터 송수신 |
| 수명 | 서버가 새 연결을 받는 동안 유지 | 해당 클라이언트 연결이 닫힐 때까지 유지 |
| 생성 시점 | `bind`와 `listen` 이후 | `accept`가 완료된 연결을 반환할 때 |

- TCP 3-way handshake를 마친 연결은 운영체제가 listening Socket의 완료 대기열에 둔다.
- `accept`는 대기열에서 연결 하나를 꺼내 그 클라이언트 전용 connected Socket을 호출한 애플리케이션 코드에 반환한다.
- `accept`가 반환한 Socket의 서버 측 IP와 Port는 원래 listening Socket과 같다. 클라이언트마다 새 서버 Port를 만들지 않는다.
- 연결된 TCP Socket은 클라이언트 IP, 클라이언트 Port, 서버 IP, 서버 Port의 4개 값 조합으로 구분한다.

## TCP Socket과 UDP Socket

| 기준 | TCP Socket | UDP Socket |
| --- | --- | --- |
| 연결 | 3-way handshake로 연결 상태를 만듦 | 연결 설정과 연결별 상태가 없음 |
| 데이터 단위 | 메시지 경계가 없는 바이트 스트림 | 경계가 보존되는 데이터그램 |
| 전송 특성 | 순서, 전달, 중복 제거를 처리 | 순서, 전달, 중복 제거를 보장하지 않음 |
| 수신 분배 | 연결을 4개 값 조합으로 구분 | 보통 목적지 IP와 Port로 Socket을 찾음 |

- UDP도 양방향 통신과 요청-응답을 구현할 수 있다. 비연결형은 응답이 없거나 비동기라는 뜻이 아니다.
- TCP의 바이트 스트림은 애플리케이션 메시지 경계를 보존하지 않으므로 framing이 필요하다. UDP는 각 데이터그램의 경계를 보존한다.

# 면접 단골 질문

- Q: Socket과 Port는 어떻게 다른가요?
  - 포인트: Port는 호스트 내부 전송 계층 endpoint의 식별자, Socket은 애플리케이션이 운영체제 네트워크 기능을 사용하는 통신 객체.
- Q: `accept`는 무엇을 반환하나요?
  - 포인트: 새 Port가 아니라 완료 대기열의 TCP 연결 하나에 대응하는 connected Socket. listening Socket은 새 연결을 위해 계속 유지됨.
- Q: 서버가 8080 Port 하나로 여러 TCP 클라이언트를 처리할 수 있는 이유는 무엇인가요?
  - 포인트: 클라이언트마다 `accept`로 별도 connected Socket을 받고, 연결은 양쪽 IP와 Port의 4개 값 조합으로 구분됨.
- Q: TCP Socket과 UDP Socket의 데이터 단위 차이는 무엇인가요?
  - 포인트: TCP는 메시지 경계 없는 바이트 스트림, UDP는 경계가 보존되는 데이터그램.

# 헷갈리는 점 / 함정

- **"Socket과 Port는 같은 것이다"** - Port는 Socket이 사용할 수 있는 주소 일부이며, Socket은 운영체제가 제공하는 통신 객체다.
- **"`accept`가 클라이언트마다 새 서버 Port를 만든다"** - `accept`는 기존 서버 IP와 Port로 성립한 연결에 대응하는 connected Socket을 반환한다.
- **"`accept`는 API 요청마다 호출한다"** - `accept`의 단위는 HTTP API 요청이 아니라 TCP 연결이다. 하나의 TCP 연결은 여러 HTTP 요청을 전송할 수 있다.
- **"UDP는 단방향이라 응답을 받을 수 없다"** - UDP 애플리케이션도 데이터그램을 양방향으로 주고받을 수 있다.

# 관련 개념

- [웹 서버](/web/web-server.md)
- [Port](/network/port.md)
- [TCP](/network/tcp.md)
- [UDP](/network/udp.md)
- [TCP와 UDP](/network/tcp-vs-udp.md)
- [3-way Handshake](/network/three-way-handshake.md)
- [4-way Handshake](/network/four-way-handshake.md)
