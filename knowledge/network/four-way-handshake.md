---
type: CS Concept
title: TCP 4-way Handshake
description: TCP 연결의 양 끝이 각자 송신 종료를 알리고 확인하는 FIN, ACK 기반 연결 해제 과정.
tags: [network, transport-layer, tcp, handshake, time-wait]
difficulty: medium
frequency: high
timestamp: 2026-09-21T00:00:00Z
---

# 한 줄 정의

**TCP 4-way handshake**는 TCP 연결의 양 끝이 독립적으로 송신을 종료하기 위해 FIN과 ACK를 교환하는 과정이다.

# 핵심 개념

## 연결 해제 순서

```text
클라이언트 -> 서버: FIN
서버 -> 클라이언트: ACK
서버 -> 클라이언트: FIN
클라이언트 -> 서버: ACK
```

- 첫 FIN을 보낸 쪽은 더 보낼 데이터가 없음을 알린다.
- FIN을 받은 쪽은 ACK를 보낸 뒤, 남은 응답 데이터를 모두 보낸 후 자신의 FIN을 보낼 수 있다.
- 마지막 ACK를 보낸 쪽은 `TIME_WAIT` 상태로 잠시 남아 최종 ACK 유실에 따른 FIN 재전송에 응답하고, 오래된 세그먼트가 새 연결에 섞일 위험을 줄인다.
- ACK와 FIN은 상황에 따라 한 TCP 세그먼트에 함께 실릴 수 있지만, 면접에서는 네 단계로 설명한다.

# 면접 단골 질문

- Q: TCP 연결 해제에 보통 네 단계가 필요한 이유는 무엇인가요?
  - 포인트: 양방향 통신에서 한쪽이 FIN을 보내도 반대쪽에 남은 송신 데이터가 있을 수 있음.
- Q: TIME_WAIT의 목적은 무엇인가요?
  - 포인트: 최종 ACK 재전송 대응과 오래된 세그먼트의 영향 감소.

# 헷갈리는 점 / 함정

- **"FIN을 받으면 즉시 연결 전체가 닫힌다"** - FIN은 한 방향의 송신 종료이며 반대쪽은 남은 데이터를 보낼 수 있다.
- **"항상 물리적으로 네 패킷이다"** - ACK와 FIN이 결합될 수 있으나 논리적 흐름은 네 단계다.

# 관련 개념

- [TCP](/network/tcp.md)
- [TCP 3-way Handshake](/network/three-way-handshake.md)
- [Socket](/network/socket.md)
