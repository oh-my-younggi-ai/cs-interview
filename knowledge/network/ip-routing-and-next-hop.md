---
type: CS Concept
title: IP 라우팅과 Next Hop
description: 라우터가 목적지 IP와 라우팅 테이블로 다음 hop을 고르고 ARP로 MAC 주소를 찾아 IP 패킷을 전달하는 과정.
tags: [network, ip, routing, next-hop, arp, ttl, nat]
difficulty: medium
frequency: high
timestamp: 2026-09-26T00:00:00Z
---

# 한 줄 정의

**IP 라우팅과 next hop**은 라우터가 목적지 IP와 라우팅 테이블을 바탕으로 다음 전달 경로를 선택하고, 해당 링크의 MAC 주소를 찾아 frame을 전송하는 과정이다.

# 핵심 개념

## 다른 네트워크로 보내는 흐름

1. 송신 호스트는 목적지 IP가 자신의 서브넷 밖에 있으면 기본 게이트웨이를 다음 hop으로 선택한다.
2. [ARP와 RARP](/network/arp-rarp.md)로 기본 게이트웨이의 MAC 주소를 알아내고, 목적지 MAC이 게이트웨이인 Ethernet frame에 IP Packet을 담아 보낸다.
3. 라우터는 들어온 frame을 제거하고 IP 헤더의 목적지 IP를 라우팅 테이블과 비교해 다음 hop을 선택한다.
4. 라우터는 TTL을 줄인 뒤, 다음 hop의 MAC 주소를 찾고 새 Ethernet frame으로 IP Packet을 전송한다.
5. 마지막 라우터가 목적지 네트워크에 도착하면 최종 서버의 MAC 주소를 찾아 frame을 전달한다.

## 주소의 변화

- 목적지 IP는 최종 서버를 나타내므로 일반 라우팅에서는 hop마다 유지된다.
- 출발지와 목적지 MAC은 링크마다 달라져, 각 frame은 현재 링크의 출발 인터페이스와 다음 hop을 나타낸다.
- NAT 장비는 IP 주소와 Port를 변환할 수 있으므로 IP 주소가 항상 유지된다고 단정하면 안 된다.

# 면접 단골 질문

- Q: 다른 네트워크의 서버로 보내는 첫 frame의 목적지 MAC은 무엇인가요?
  - 포인트: 최종 서버가 아니라 기본 게이트웨이의 MAC 주소.
- Q: 라우터는 목적지 IP만으로 어떻게 다음 hop을 고르나요?
  - 포인트: 라우팅 테이블의 네트워크 prefix와 비교해 경로 선택.
- Q: 라우터를 지날 때 IP와 MAC 주소는 어떻게 달라지나요?
  - 포인트: IP는 보통 유지, MAC은 새 링크마다 교체, NAT는 IP와 Port 변환 예외.

# 헷갈리는 점 / 함정

- **"라우팅 테이블로 MAC 주소를 바로 찾는다"** - 라우팅 테이블은 다음 hop IP 또는 인터페이스를 정하고, MAC 주소는 ARP로 해석한다.
- **"라우터가 받는 frame의 목적지 MAC은 최종 서버 MAC이다"** - 현재 링크의 다음 hop, 즉 그 라우터 인터페이스 MAC이다.

# 관련 개념

- [IP Address](/network/ip-address.md)
- [MAC Address](/network/mac-address.md)
- [ARP와 RARP](/network/arp-rarp.md)
- [캡슐화, 역캡슐화, PDU](/network/encapsulation-and-pdu.md)
- [네트워크 필수 면접 질문](/network/interview-questions.md)
