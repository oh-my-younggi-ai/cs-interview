---
type: CS Concept
title: 운영체제 필수 면접 질문
description: 프로세스, 동기화, 메모리 관리까지 이번 학습 범위를 점검하는 운영체제 면접 질문 모음.
tags: [operating-systems, interview, process, synchronization, virtual-memory]
difficulty: medium
frequency: high
timestamp: 2026-09-27T00:00:00Z
---

# 한 줄 정의

**운영체제 필수 면접 질문**은 프로세스와 스레드, 동기화, 메모리 관리의 기본기를 빠르게 점검하는 질문 모음이다.

# 핵심 개념

## 기본 질문

1. [프로세스 vs 스레드](/operating-systems/process-vs-thread.md)의 차이를 메모리 구조와 실행 단위 기준으로 설명해 보세요.
2. [컨텍스트 스위칭](/operating-systems/context-switch.md)은 어떤 순서로 일어나며, 프로세스 전환이 더 비싼 이유는 무엇인가요?
3. [동기, 비동기, 블로킹, 논블로킹](/operating-systems/sync-async-blocking.md)의 기준을 각각 설명해 보세요.
4. [멀티스레드 프로그래밍](/operating-systems/multithread-programming.md)의 장점과 단점은 무엇인가요?
5. [Thread-safe](/operating-systems/thread-safety.md)의 의미와 설계 방법을 설명해 보세요.
6. [프로세스 동기화](/operating-systems/process-synchronization.md)가 필요한 상황과 [임계 구역](/operating-systems/critical-section.md)의 해결 조건을 설명해 보세요.
7. [교착 상태](/operating-systems/deadlock.md)와 [기아 상태](/operating-systems/starvation.md)의 차이와 해결 방법을 설명해 보세요.
8. [Mutex와 Semaphore](/operating-systems/mutex-semaphore.md)의 차이와 선택 기준을 설명해 보세요.
9. [가상 메모리](/operating-systems/virtual-memory.md)와 Page Fault 처리 흐름을 설명해 보세요.
10. [캐시의 지역성](/operating-systems/cache-locality.md)에서 시간 지역성과 공간 지역성을 비교해 보세요.
11. [PCB와 PC](/operating-systems/process-execution-context.md)의 역할을 설명해 보세요.

## 꼬리 질문

- 같은 프로세스의 두 스레드는 Stack도 공유하나요?
- 프로세스 A에서 B로 전환할 때 페이지 테이블은 왜 바뀌나요?
- 동기 논블로킹은 어떻게 가능한가요?
- 동시성 자체와 Race Condition은 어떻게 다른가요?
- Semaphore가 있으면 공유 데이터의 Race Condition이 항상 해결되나요?
- Deadlock의 네 필요 조건은 무엇인가요?
- Page Fault와 페이지 교체는 언제 각각 발생하나요?

# 면접 단골 질문

- Q: 답변을 어떤 순서로 구성하면 좋나요?
  - 포인트: 한 줄 정의, 동작 흐름이나 비교 기준, 장단점 또는 예시 순서.
- Q: 꼬리질문에서 무엇을 구분해야 하나요?
  - 포인트: 프로세스와 스레드, 주소 공간과 물리 RAM, 결과 전달과 제어권 반환, 자원 수 제한과 상호 배제.

# 헷갈리는 점 / 함정

- **"질문집만 외우면 된다"** - 질문집은 빠른 점검용이며 답변의 근거는 연결된 개념 문서에서 확인한다.

# 관련 개념

- [프로세스 vs 스레드](/operating-systems/process-vs-thread.md)
- [컨텍스트 스위칭](/operating-systems/context-switch.md)
- [가상 메모리](/operating-systems/virtual-memory.md)
- [교착 상태](/operating-systems/deadlock.md)
