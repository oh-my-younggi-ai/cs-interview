---
type: CS Concept
title: MAC Address
description: Ethernet과 Wi-Fi 같은 링크 계층에서 네트워크 인터페이스와 다음 hop을 식별해 frame을 전달하는 주소.
tags: [network, mac-address, ethernet, data-link, switch]
difficulty: easy
frequency: high
timestamp: 2026-09-26T00:00:00Z
---

# 한 줄 정의

**MAC 주소**는 Ethernet과 Wi-Fi 같은 링크 계층에서 네트워크 인터페이스와 다음 hop을 식별해 frame을 전달하는 주소다.

# 핵심 개념

## 링크 계층 주소

- MAC 주소는 보통 48비트이며 `00:1A:2B:3C:4D:5E`처럼 6바이트 16진수로 표현한다.
- 기기 전체가 아니라 네트워크 인터페이스마다 MAC 주소가 있다.
- 제조사가 주소를 부여하는 경우가 많지만 운영체제가 변경하거나 임의 MAC 주소를 사용할 수 있으므로 보안 신원으로 사용하면 안 된다.

## 스위치와 다음 hop

- Ethernet frame에는 출발지와 목적지 MAC 주소가 들어간다.
- 스위치는 들어온 frame의 출발지 MAC과 포트를 학습하고, 목적지 MAC이 있는 포트로 frame을 전달한다.
- 다른 네트워크의 서버로 보내는 첫 frame의 목적지 MAC은 최종 서버가 아니라 보통 기본 게이트웨이의 MAC 주소다.

# 면접 단골 질문

- Q: IP 주소와 MAC 주소의 사용 범위를 비교해 보세요.
  - 포인트: IP는 end-to-end 라우팅, MAC은 같은 링크의 다음 hop 전달.
- Q: 라우터를 지날 때 MAC 주소와 IP 주소는 어떻게 달라지나요?
  - 포인트: 새 링크마다 frame과 MAC 주소를 교체하고, 목적지 IP는 일반적으로 유지.

# 헷갈리는 점 / 함정

- **"MAC 주소는 절대 바뀌지 않는 고유 번호다"** - 변경과 위조가 가능하고, Wi-Fi는 임의 MAC을 사용할 수 있다.
- **"인터넷 서버로 보내는 frame에는 서버 MAC 주소가 들어간다"** - 다른 네트워크라면 기본 게이트웨이의 MAC 주소를 사용한다.

# 관련 개념

- [IP Address](/network/ip-address.md)
- [ARP와 RARP](/network/arp-rarp.md)
- [IP 라우팅과 Next Hop](/network/ip-routing-and-next-hop.md)
- [네트워크 필수 면접 질문](/network/interview-questions.md)
