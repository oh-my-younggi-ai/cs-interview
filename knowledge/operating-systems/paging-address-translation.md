---
type: CS Concept
title: 페이지와 주소 변환
description: MMU가 페이지 테이블과 TLB를 이용해 가상 페이지를 물리 프레임에 연결하는 과정.
tags: [operating-systems, paging-address-translation]
difficulty: medium
frequency: high
timestamp: 2026-10-03T00:00:00Z
---

# 한 줄 정의

MMU가 페이지 테이블과 TLB를 이용해 가상 페이지를 물리 프레임에 연결하는 과정.

# 핵심 개념

- 페이지: 가상 주소 공간을 나눈 고정 크기 단위.
- 프레임: 물리 메모리를 나눈 같은 크기의 단위.
- 페이지 테이블: 가상 페이지가 연결되는 물리 프레임과 접근 권한 등을 기록한다.
- MMU: 주소 변환을 수행하는 CPU 하드웨어.
- 주소는 페이지 번호와 페이지 안의 위치인 오프셋으로 나뉜다. 페이지 번호를 프레임 번호로 바꾸고 오프셋은 유지한다.
- TLB: 최근 주소 변환 결과를 보관하는 캐시. 있으면 빠르게 변환하고, 없으면 페이지 테이블을 조회해 결과를 캐시한다.
- TLB는 페이지 테이블 조회에 필요한 추가 메모리 접근 비용을 줄인다.

# 면접 단골 질문

- Q: 페이지 테이블이 있는데 TLB를 사용하는 이유는 무엇인가요?
  - 포인트: 주소 변환 결과 캐시, 페이지 테이블 조회 비용 감소.

# 헷갈리는 점 / 함정

- TLB 미스가 곧 페이지 폴트는 아니다. RAM에 페이지가 있어도 TLB에 변환 결과가 없을 수 있다. 프로세스 전환 시 TLB 처리는 CPU 기능과 OS 구현에 따라 달라진다.

# 관련 개념

- [가상 메모리](/operating-systems/virtual-memory.md)
- [컨텍스트 스위칭](/operating-systems/context-switch.md)
- [단편화와 페이징, 세그먼테이션](/operating-systems/memory-fragmentation.md)
