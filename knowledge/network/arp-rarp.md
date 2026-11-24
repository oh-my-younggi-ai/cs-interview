---
type: CS Concept
title: ARP와 RARP
description: IPv4 LAN에서 IP 주소를 MAC 주소로 해석하는 ARP와 MAC 주소로 IP 주소를 얻던 과거 RARP의 역할.
tags: [network, arp, rarp, mac-address, ipv4, dhcp]
difficulty: medium
frequency: high
timestamp: 2026-09-26T00:00:00Z
---

# 한 줄 정의

**ARP**는 IPv4 주소를 알고 있을 때 같은 LAN의 대응 MAC 주소를 찾는 프로토콜이고, **RARP**는 MAC 주소로 IP 주소를 얻던 과거 프로토콜이다.

# 핵심 개념

## ARP

1. 송신자는 다음 hop의 IPv4 주소는 알지만 MAC 주소를 모를 때 LAN에 ARP request를 broadcast한다.
2. 해당 IPv4 주소를 가진 인터페이스가 자신의 MAC 주소를 담아 ARP reply를 보낸다.
3. 송신자는 결과를 ARP cache에 저장하고 Ethernet frame의 목적지 MAC 주소로 사용한다.

- 목적지 서버가 다른 네트워크에 있으면 ARP 대상은 최종 서버가 아니라 기본 게이트웨이 같은 다음 hop이다.
- ARP는 IPv4 기반 LAN의 주소 해석 방식이다. IPv6은 Neighbor Discovery를 사용한다.

## RARP

- RARP는 MAC 주소만 아는 장치가 IP 주소를 얻기 위해 사용했다.
- RARP는 IP 주소 외 설정 정보를 충분히 제공하지 못해 BOOTP와 DHCP가 대체했다.

# 면접 단골 질문

- Q: ARP는 어떤 주소를 알고 있을 때 어떤 주소를 찾나요?
  - 포인트: known IPv4 address -> MAC address.
- Q: 다른 네트워크의 서버로 요청할 때 ARP는 누구의 MAC 주소를 찾나요?
  - 포인트: 최종 서버가 아니라 다음 hop, 보통 기본 게이트웨이.
- Q: RARP는 왜 지금 거의 사용하지 않나요?
  - 포인트: BOOTP와 DHCP가 IP 주소 외 설정까지 제공하며 대체.

# 헷갈리는 점 / 함정

- **"ARP는 MAC 주소로 IP 주소를 찾는다"** - 그것은 RARP의 방향이다.
- **"ARP request는 인터넷 전체에 broadcast된다"** - broadcast 범위는 같은 링크 또는 LAN이다.

# 관련 개념

- [IP Address](/network/ip-address.md)
- [MAC Address](/network/mac-address.md)
- [IP 라우팅과 Next Hop](/network/ip-routing-and-next-hop.md)
- [네트워크 필수 면접 질문](/network/interview-questions.md)
