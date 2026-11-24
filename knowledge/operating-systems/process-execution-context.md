---
type: CS Concept
title: 프로세스 실행 정보: PCB와 PC
description: OS가 프로세스를 관리하기 위해 저장하는 PCB와 다음 명령어 주소를 가리키는 PC의 역할.
tags: [operating-systems, process, pcb, program-counter, context-switch]
difficulty: easy
frequency: high
timestamp: 2026-09-27T00:00:00Z
---

# 한 줄 정의

**PCB**는 OS가 프로세스를 관리하기 위해 커널 메모리에 저장하는 정보 구조이고, **PC**는 다음에 실행할 명령어의 주소를 저장하는 레지스터다.

# 핵심 개념

## PCB

PCB(Process Control Block)는 프로세스의 사용자 주소 공간 안이 아니라 커널 메모리에 저장된다. OS는 PCB를 통해 프로세스를 식별하고 실행 상태를 바꾼다.

PCB에는 보통 다음 정보가 관리된다.

- PID와 프로세스 상태
- 스케줄링 정보와 우선순위
- PC, 레지스터, Stack Pointer 같은 CPU 실행 상태 정보
- 페이지 테이블 위치 같은 메모리 관리 정보
- 열린 파일과 I/O 상태 같은 자원 정보

## PC

PC(Program Counter)는 CPU 레지스터로, 다음에 실행할 **명령어**의 주소를 가리킨다. 컨텍스트 스위칭 때 OS가 A의 PC 값을 저장하고 B의 PC 값을 복원해야 B가 이전에 멈춘 지점부터 다시 실행할 수 있다.

# 면접 단골 질문

- Q: PCB에는 어떤 정보가 들어가나요?
  - 포인트: 식별과 상태, CPU 실행 상태, 스케줄링, 메모리 관리, I/O 자원 정보.
- Q: PC와 PCB의 차이는 무엇인가요?
  - 포인트: PC는 다음 명령어 주소를 담는 CPU 레지스터, PCB는 OS의 프로세스 관리 정보 구조.

# 헷갈리는 점 / 함정

- **"PCB는 프로세스의 Heap이나 Stack 안에 있다"** - PCB는 커널 메모리에 저장되는 OS 관리 정보다.
- **"PC는 다음 프로그램의 주소를 저장한다"** - PC는 다음에 실행할 명령어의 주소를 저장한다.
- **"Stack 전체가 PCB 안에 저장된다"** - Stack 데이터는 메모리에 있고 PCB에는 Stack Pointer 같은 실행 상태가 저장될 수 있다.

# 관련 개념

- [컨텍스트 스위칭](/operating-systems/context-switch.md)
- [가상 메모리](/operating-systems/virtual-memory.md)
- [프로세스 vs 스레드](/operating-systems/process-vs-thread.md)
