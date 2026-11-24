---
type: CS Concept
title: 가상 메모리
description: 프로세스가 가상 주소를 사용하고 OS가 페이지 테이블로 이를 실제 RAM 위치에 연결하는 메모리 관리 방식.
tags: [operating-systems, virtual-memory, page-table, page-fault]
difficulty: medium
frequency: high
timestamp: 2026-09-27T00:00:00Z
---

# 한 줄 정의

**가상 메모리**는 프로세스가 물리 RAM 주소 대신 가상 주소를 사용하고, OS와 MMU가 이를 실제 RAM 위치에 연결하는 메모리 관리 기술이다.

# 핵심 개념

## 주소 변환

- 프로세스는 Code, Data, Heap, Stack이 포함된 가상 주소 공간에 접근한다.
- MMU는 현재 프로세스의 페이지 테이블을 조회해 가상 주소를 물리 RAM 주소로 변환한다.
- 프로세스마다 페이지 테이블이 달라 같은 가상 주소도 서로 다른 RAM 위치를 가리킬 수 있다. 이로써 프로세스 사이의 메모리 격리가 가능하다.

## Page Fault

프로세스가 참조한 유효한 페이지가 RAM에 없으면 Page Fault가 발생한다.

1. CPU와 MMU가 페이지가 RAM에 없음을 확인한다.
2. OS가 디스크의 스왑 영역이나 실행 파일에서 해당 페이지를 찾는다.
3. 페이지를 RAM에 올리고 페이지 테이블을 갱신한다.
4. 원래 명령을 다시 실행한다.

필요한 페이지를 RAM에 올리는 방식 덕분에 프로그램 전체를 한 번에 RAM에 올리지 않아도 된다. 다만 디스크는 RAM보다 느리므로 Page Fault가 잦으면 성능이 크게 떨어진다.

# 면접 단골 질문

- Q: 가상 메모리는 무엇이고 왜 사용하나요?
  - 포인트: 가상 주소와 물리 주소 변환, 프로세스 격리, 필요한 부분만 RAM 적재, 큰 주소 공간.
- Q: Page Fault가 발생하면 어떻게 되나요?
  - 포인트: 유효 페이지 확인, 디스크에서 적재, 페이지 테이블 갱신, 명령 재실행.

# 헷갈리는 점 / 함정

- **"가상 메모리는 디스크를 RAM처럼 쓰는 기술이다"** - 디스크의 스왑은 일부이며 핵심은 가상 주소와 물리 메모리의 매핑이다.
- **"RAM에 없는 모든 접근은 Page Fault다"** - 유효하지 않은 주소 접근은 페이지를 적재하는 대신 오류로 처리될 수 있다.

# 관련 개념

- [컨텍스트 스위칭](/operating-systems/context-switch.md)
- [페이지 교체 알고리즘](/operating-systems/page-replacement.md)
- [프로세스 실행 정보: PCB와 PC](/operating-systems/process-execution-context.md)
- [페이지와 주소 변환](/operating-systems/paging-address-translation.md)
