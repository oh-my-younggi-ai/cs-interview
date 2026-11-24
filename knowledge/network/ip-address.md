---
type: CS Concept
title: IP Address
description: 라우터가 네트워크를 넘어 목적지 인터페이스까지 IP 패킷을 전달하기 위해 사용하는 네트워크 계층 주소.
tags: [network, ip, ipv4, ipv6, routing]
difficulty: easy
frequency: high
timestamp: 2026-09-26T00:00:00Z
---

# 한 줄 정의

**IP 주소**는 네트워크에 연결된 인터페이스를 식별하고, 라우터가 목적지 네트워크까지 IP 패킷을 전달하는 데 사용하는 네트워크 계층 주소다.

# 핵심 개념

## 인터페이스와 주소

- IP 주소는 컴퓨터 한 대 전체보다 네트워크 인터페이스에 할당된다. 유선 LAN과 Wi-Fi 인터페이스에는 각각 IP 주소가 있을 수 있다.
- IPv4는 32비트 주소를, IPv6는 128비트 주소를 사용한다.
- 주소에는 네트워크를 나타내는 prefix와 그 네트워크 안의 인터페이스를 나타내는 부분이 있다.

## 라우팅에서의 역할

- 송신자는 목적지 IP가 같은 네트워크에 있으면 목적지 인터페이스로, 다른 네트워크에 있으면 기본 게이트웨이로 패킷을 보낸다.
- 라우터는 IP 헤더의 목적지 IP와 라우팅 테이블을 비교해 다음 hop을 선택한다.
- 일반적인 라우팅에서 최종 목적지 IP는 hop을 지나도 유지된다. NAT를 통과하면 IP 주소가 바뀔 수 있다.

# 면접 단골 질문

- Q: IP 주소와 MAC 주소의 역할은 어떻게 다른가요?
  - 포인트: IP는 네트워크를 넘어 최종 목적지까지의 라우팅, MAC은 같은 링크에서 다음 hop으로 frame 전달.
- Q: IP 주소만으로 애플리케이션까지 찾을 수 있나요?
  - 포인트: IP는 호스트 또는 인터페이스까지 식별하며, 호스트 안의 수신 Socket은 [Port](/network/port.md)가 구분.

# 헷갈리는 점 / 함정

- **"IP 주소는 기기마다 하나만 있다"** - 인터페이스마다 주소가 할당될 수 있다.
- **"라우터를 지날 때 목적지 IP도 매번 바뀐다"** - 일반 라우팅에서는 MAC 주소가 hop마다 바뀌고 IP는 보통 유지된다. NAT는 예외다.

# 관련 개념

- [MAC Address](/network/mac-address.md)
- [ARP와 RARP](/network/arp-rarp.md)
- [IP 라우팅과 Next Hop](/network/ip-routing-and-next-hop.md)
- [Port](/network/port.md)
- [네트워크 필수 면접 질문](/network/interview-questions.md)
