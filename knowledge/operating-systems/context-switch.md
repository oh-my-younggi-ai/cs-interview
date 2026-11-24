---
type: CS Concept
title: 컨텍스트 스위칭
description: CPU가 실행 중인 실행 흐름의 상태를 저장하고 다른 실행 흐름의 상태를 복원해 실행 대상을 바꾸는 과정.
tags: [operating-systems, process, thread, context-switch]
difficulty: medium
frequency: high
timestamp: 2026-10-03T00:00:00Z
---

# 한 줄 정의

**컨텍스트 스위칭(Context Switching)**은 OS가 현재 실행 흐름의 CPU 상태를 저장하고 다른 실행 흐름의 상태를 복원해 CPU가 실행할 대상을 바꾸는 과정이다.

# 핵심 개념

## 전환 순서

1. 타이머 인터럽트, I/O 대기, 우선순위가 높은 작업의 도착 등을 계기로 OS가 현재 실행을 멈춘다.
2. OS는 A의 PC, 레지스터, Stack Pointer 같은 실행 상태를 커널 관리 정보에 저장한다.
3. 스케줄러가 다음에 실행할 B를 선택한다.
4. OS는 B의 실행 상태를 CPU 레지스터에 복원한다.
5. CPU는 B의 PC가 가리키는 다음 명령어부터 실행한다.

Stack 전체를 복사해 저장하는 것이 아니라 Stack Pointer를 포함한 CPU 실행 상태를 저장한다. Stack의 실제 데이터는 각 스레드의 Stack 영역에 남아 있다.

## 프로세스 전환과 주소 공간

서로 다른 프로세스의 스레드로 전환하면 실행 상태 복원에 더해 주소 공간도 바꿔야 한다. OS는 B의 프로세스 관리 정보에 연결된 페이지 테이블 위치를 CPU의 특수 레지스터에 설정한다. 이후 같은 가상 주소라도 B의 페이지 테이블 규칙으로 실제 RAM 위치를 찾는다.

같은 프로세스 안에서 스레드만 바꾸는 경우에는 Code, Data, Heap을 포함한 주소 공간이 같으므로 이 단계가 필요 없다. 이 차이 때문에 일반적으로 프로세스 전환의 비용이 더 크다.

## 전환 비용과 스레드 수

- 실행 상태를 저장하고 복원하는 동안 해당 CPU는 응용 프로그램의 작업을 진행하지 못한다.
- 실행 대상이 바뀌면 캐시 지역성과 TLB 활용 효율이 떨어질 수 있다.
- 실행 가능한 스레드가 지나치게 많으면 전환 비용이 늘 수 있고, 각 스레드의 스택 메모리도 필요해 처리량이 떨어질 수 있다.
- 같은 프로세스 내부 전환과 서로 다른 프로세스 사이 전환 모두 컨텍스트 스위칭이다.

# 면접 단골 질문

- Q: 컨텍스트 스위칭은 어떤 순서로 일어나나요?
  - 포인트: A 상태 저장, 스케줄러의 B 선택, 필요 시 주소 공간 전환, B 상태 복원, 실행 재개.
- Q: 프로세스 전환이 스레드 전환보다 비용이 큰 이유는 무엇인가요?
  - 포인트: 프로세스 전환에는 주소 공간과 페이지 테이블 관련 전환 비용이 추가됨.

- Q: 스레드를 무작정 늘리면 왜 처리량이 떨어질 수 있나요?
  - 포인트: 실행 전환 비용, 캐시 효율, 스택 메모리 사용.

# 헷갈리는 점 / 함정

- **"PC만 B의 것으로 바꾸면 전환이 끝난다"** - PC뿐 아니라 레지스터와 Stack Pointer 같은 실행 상태도 복원해야 한다.
- **"컨텍스트 스위칭 때 Stack 전체를 저장한다"** - Stack 데이터는 메모리에 있고, 실행에 필요한 Stack Pointer를 저장하고 복원한다.
- **"CPU가 전환을 스스로 결정한다"** - 인터럽트 같은 계기로 커널이 제어권을 얻고 스케줄러가 다음 실행 대상을 결정한다.

# 관련 개념

- [프로세스 vs 스레드](/operating-systems/process-vs-thread.md)
- [프로세스 실행 정보: PCB와 PC](/operating-systems/process-execution-context.md)
- [가상 메모리](/operating-systems/virtual-memory.md)
- [사용자 모드와 커널 모드](/operating-systems/execution-modes.md)
- [동시성과 병렬성](/operating-systems/concurrency-parallelism.md)
- [CPU 스케줄링](/operating-systems/cpu-scheduling.md)
- [페이지와 주소 변환](/operating-systems/paging-address-translation.md)
