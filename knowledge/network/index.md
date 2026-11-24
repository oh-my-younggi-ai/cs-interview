# 네트워크 (Network)

## 네트워크 기초, 계층 모델, 캡슐화 (Network Foundations, Layering Models, and Encapsulation)

* [OSI 7계층과 TCP/IP 4계층](/network/network-layer-models.md) - 네트워크 통신의 책임을 계층으로 나누고 OSI 참조 모델과 실제 TCP/IP 모델의 대응을 설명하는 구조. (freq: high)
* [웹 요청의 전체 흐름](/network/web-request-flow.md) - 브라우저 URL 입력부터 DNS, TCP, TLS, HTTP 요청과 응답, 렌더링까지 이어지는 웹 통신의 큰 흐름. (freq: high)
* [네트워크 필수 면접 질문](/network/interview-questions.md) - 웹 통신, 전송 계층, 보안, HTTP, 계층 모델, 웹 서버를 빠르게 점검하는 네트워크 필수 면접 질문 모음. (freq: high)
* [캡슐화, 역캡슐화, PDU](/network/encapsulation-and-pdu.md) - 계층마다 제어 정보를 붙이고 제거하며 Data, Segment, Packet, Frame, Bits 형태로 전달하는 네트워크 통신 과정. (freq: high)

## 물리 계층과 전송 매체 (Physical Layer and Transmission Media)

## 데이터 링크 계층과 이더넷 (Data Link Layer and Ethernet)

* [MAC Address](/network/mac-address.md) - Ethernet과 Wi-Fi 같은 링크 계층에서 네트워크 인터페이스와 다음 hop을 식별해 frame을 전달하는 주소. (freq: high)

## 스위칭, 브리징, VLAN (Switching, Bridging, and VLAN)

## 무선 및 이동 네트워크 (Wireless and Mobile Networks)

## 주소 체계와 서브네팅 (Addressing and Subnetting)

## IP와 네트워크 계층 (IP and Network Layer)

* [IP Address](/network/ip-address.md) - 라우터가 네트워크를 넘어 목적지 인터페이스까지 IP 패킷을 전달하기 위해 사용하는 네트워크 계층 주소. (freq: high)

## 라우팅과 인터넷 경로 제어 (Routing and Internet Path Control)

* [IP 라우팅과 Next Hop](/network/ip-routing-and-next-hop.md) - 라우터가 목적지 IP와 라우팅 테이블로 다음 hop을 고르고 ARP로 MAC 주소를 찾아 IP 패킷을 전달하는 과정. (freq: high)

## 이름 해석, 설정, 이웃 발견 (Naming, Configuration, and Neighbor Discovery)

* [ARP와 RARP](/network/arp-rarp.md) - IPv4 LAN에서 IP 주소를 MAC 주소로 해석하는 ARP와 MAC 주소로 IP 주소를 얻던 과거 RARP의 역할. (freq: high)

## 전송 계층 (Transport Layer)

* [Port](/network/port.md) - 전송 계층이 하나의 호스트 안에서 데이터를 올바른 소켓 endpoint로 분배하기 위해 사용하는 16비트 식별자. (freq: high)
* [TCP](/network/tcp.md) - 연결을 설정한 뒤 순서 있는 신뢰성 바이트 스트림을 제공하는 전송 계층 프로토콜. (freq: high)
* [UDP](/network/udp.md) - 연결 설정 없이 독립된 데이터그램을 전송하며 전달, 순서, 중복 제거를 보장하지 않는 전송 계층 프로토콜. (freq: high)
* [TCP와 UDP](/network/tcp-vs-udp.md) - 신뢰성, 순서 보장, 지연 허용도, 데이터 경계를 기준으로 TCP와 UDP를 선택하는 비교 기준. (freq: high)
* [TCP 3-way Handshake](/network/three-way-handshake.md) - TCP 연결 수립 전에 양쪽의 송수신 가능 상태와 초기 순서 번호를 확인하는 SYN, SYN-ACK, ACK 교환 과정. (freq: high)
* [TCP 4-way Handshake](/network/four-way-handshake.md) - TCP 연결의 양 끝이 각자 송신 종료를 알리고 확인하는 FIN, ACK 기반 연결 해제 과정. (freq: high)

## 신뢰성, 흐름 제어, 혼잡 제어 (Reliability, Flow Control, and Congestion Control)

## 애플리케이션 계층 프로토콜 (Application Layer Protocols)

## 소켓과 네트워크 프로그래밍 (Sockets and Network Programming)

* [Socket](/network/socket.md) - 애플리케이션이 운영체제의 네트워크 기능을 통해 TCP 또는 UDP 데이터를 송수신하도록 만드는 통신 endpoint 객체. (freq: high)

## 멀티캐스트, 애니캐스트, P2P (Multicast, Anycast, and Peer-to-Peer)

## 서비스 품질과 트래픽 공학 (Quality of Service and Traffic Engineering)

## 네트워크 보안 (Network Security)

## 터널링, VPN, 오버레이 네트워크 (Tunneling, VPN, and Overlay Networks)

## 소프트웨어 정의 네트워킹과 네트워크 기능 가상화 (Software-Defined Networking and Network Function Virtualization)

## 클라우드 및 데이터센터 네트워킹 (Cloud and Data Center Networking)

## 프록시, 로드 밸런싱, 콘텐츠 전송 (Proxy, Load Balancing, and Content Delivery)

## 실시간 및 멀티미디어 네트워킹 (Real-Time and Multimedia Networking)

## 사물인터넷과 엣지 네트워킹 (Internet of Things and Edge Networking)

## 네트워크 성능과 측정 (Network Performance and Measurement)

## 네트워크 관측, 진단, 문제 해결 (Network Observability, Diagnostics, and Troubleshooting)

## 네트워크 운영과 자동화 (Network Operations and Automation)

## 인터넷 구조, 자율 시스템, 피어링 (Internet Architecture, Autonomous Systems, and Peering)

## 차세대 인터넷 프로토콜과 네트워크 연구 (Future Internet Protocols and Network Research)
