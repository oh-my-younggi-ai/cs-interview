---
type: CS Concept
title: OSI 7계층과 TCP/IP 4계층
description: 네트워크 통신의 책임을 계층으로 나누고 OSI 참조 모델과 실제 TCP/IP 모델의 대응을 설명하는 구조.
tags: [network, osi, tcp-ip, layering]
difficulty: easy
frequency: high
timestamp: 2026-09-21T00:00:00Z
---

# 한 줄 정의

**OSI 7계층과 TCP/IP 4계층**은 네트워크 통신 책임을 분리해 상호 운용성과 장애 진단을 돕는 계층 모델이다.

# 핵심 개념

## OSI 7계층

| 계층 | 주 역할 | 예시 |
| --- | --- | --- |
| Application | 애플리케이션 통신 규칙 | HTTP, DNS |
| Presentation | 형식 변환, 암호화, 압축 | TLS의 데이터 보호 역할 |
| Session | 세션 생성, 유지, 종료 | 대화 상태 관리 |
| Transport | 종단 간 전송 제어 | TCP, UDP, Port |
| Network | IP 기반 전달과 라우팅 | IP, Router |
| Data Link | 같은 링크 안의 프레임 전달 | Ethernet, MAC |
| Physical | 신호 전송 | 전기, 빛, 무선 |

## TCP/IP 4계층과 대응

| TCP/IP 계층 | OSI 대응 |
| --- | --- |
| Application | Application, Presentation, Session |
| Transport | Transport |
| Internet | Network |
| Network Access | Data Link, Physical |

- 계층을 나누면 각 계층의 책임을 독립적으로 바꾸고, 장애가 발생한 위치를 좁혀 진단할 수 있다.
- 실제 인터넷 통신에서는 TCP/IP 모델을 주로 사용하고, OSI 모델은 역할을 설명하는 참조 틀로 자주 쓴다.

# 면접 단골 질문

- Q: OSI 계층 모델이 필요한 이유는 무엇인가요?
  - 포인트: 책임 분리, 표준화, 상호 운용성, 계층별 장애 진단.
- Q: TCP/IP 4계층과 OSI 7계층을 어떻게 대응시키나요?
  - 포인트: TCP/IP Application은 OSI 5-7, Network Access는 OSI 1-2를 포함.

# 헷갈리는 점 / 함정

- **"OSI 7계층이 실제 인터넷의 구현 순서다"** - OSI는 참조 모델이고 실제 인터넷은 TCP/IP 계층 모델을 주로 사용한다.
- **"웹 서버는 전송 계층 소프트웨어다"** - HTTP를 처리하는 웹 서버는 애플리케이션 계층에서 동작하고 TCP를 활용한다.

# 관련 개념

- [TCP](/network/tcp.md)
- [UDP](/network/udp.md)
- [캡슐화, 역캡슐화, PDU](/network/encapsulation-and-pdu.md)
- [HTTP](/web/http.md)
- [웹 서버](/web/web-server.md)
