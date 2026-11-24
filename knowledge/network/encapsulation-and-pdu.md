---
type: CS Concept
title: 캡슐화, 역캡슐화, PDU
description: 계층마다 제어 정보를 붙이고 제거하며 Data, Segment, Packet, Frame, Bits 형태로 전달하는 네트워크 통신 과정.
tags: [network, encapsulation, decapsulation, pdu, layering]
difficulty: medium
frequency: high
timestamp: 2026-09-26T00:00:00Z
---

# 한 줄 정의

**캡슐화와 역캡슐화**는 송신 측이 하위 계층으로 내려가며 제어 정보를 붙이고, 수신 측이 이를 해석하고 제거하며 상위 계층으로 올리는 과정이다.

# 핵심 개념

## 계층별 PDU

| 계층 | PDU | 대표 제어 정보 |
| --- | --- | --- |
| Application | Data | HTTP 메서드, 헤더, 본문 |
| Transport | TCP Segment, UDP Datagram | Port, Sequence Number, checksum |
| Network | IP Packet | 출발지 IP, 목적지 IP, TTL |
| Data Link | Ethernet Frame | 출발지 MAC, 목적지 MAC, trailer |
| Physical | Bits | 전기, 빛, 무선 신호 |

## 송신과 수신 흐름

```text
HTTP Data
-> TCP Segment 또는 UDP Datagram
-> IP Packet
-> Ethernet Frame
-> Bits
```

- 송신 측은 각 하위 계층의 헤더, 필요하면 trailer를 붙여 전송한다.
- 수신 측은 물리 계층부터 반대 방향으로 올라가며 자기 계층 헤더와 trailer를 해석한 뒤 제거하고 상위 계층 PDU를 넘긴다.
- 라우터는 Ethernet frame을 제거한 뒤 IP Packet을 기준으로 다음 hop을 고르고, 새 링크에 맞는 새 frame으로 다시 캡슐화한다.

# 면접 단골 질문

- Q: TCP와 UDP의 전송 단위는 무엇인가요?
  - 포인트: TCP는 Segment로 운반되는 바이트 스트림, UDP는 Datagram.
- Q: 캡슐화와 역캡슐화를 설명해 보세요.
  - 포인트: 송신은 상위에서 하위로 제어 정보를 붙이고, 수신은 하위에서 상위로 해석 후 제거.
- Q: PDU 이름을 애플리케이션 계층부터 물리 계층까지 말해 보세요.
  - 포인트: Data, Segment 또는 Datagram, Packet, Frame, Bits.

# 헷갈리는 점 / 함정

- **"모든 계층 PDU를 패킷이라고 부르면 충분하다"** - 일상 표현으로는 가능하지만 계층을 설명할 때는 정확한 PDU를 구분해야 한다.
- **"라우터는 IP Packet을 그대로 다음 링크로 보낸다"** - 링크 계층 frame은 제거하고 다음 hop MAC 주소를 담은 새 frame을 만든다.

# 관련 개념

- [OSI 7계층과 TCP/IP 4계층](/network/network-layer-models.md)
- [IP Address](/network/ip-address.md)
- [MAC Address](/network/mac-address.md)
- [IP 라우팅과 Next Hop](/network/ip-routing-and-next-hop.md)
- [네트워크 필수 면접 질문](/network/interview-questions.md)
