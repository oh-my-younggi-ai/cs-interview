---
type: CS Concept
title: 멀티스레드 프로그래밍
description: 하나의 프로세스 안에서 여러 스레드가 주소 공간을 공유하며 여러 실행 흐름을 처리하는 프로그래밍 방식.
tags: [operating-systems, thread, multithreading, concurrency]
difficulty: medium
frequency: high
timestamp: 2026-09-27T00:00:00Z
---

# 한 줄 정의

**멀티스레드 프로그래밍**은 하나의 프로세스 안에 여러 스레드를 두고 여러 실행 흐름을 처리하는 방식이다.

# 핵심 개념

- 스레드는 프로세스의 Code, Data, Heap을 공유하고, 각자 PC, 레지스터, Stack을 가진다.
- 여러 CPU 코어가 있다면 서로 다른 스레드를 병렬로 실행할 수 있다.
- 프로세스 사이의 IPC보다 공유 메모리로 데이터를 전달하기 쉬우며, 일반적으로 프로세스 전환보다 스레드 전환 비용이 작다.

## 장단점

| 장점 | 단점 |
|---|---|
| 메모리 사용량과 생성 비용을 줄일 수 있음 | 공유 가변 상태에 Race Condition이 발생할 수 있음 |
| 공유 메모리로 통신하기 쉬움 | 동기화를 위한 Lock 경합이 성능을 낮출 수 있음 |
| 여러 코어를 활용해 병렬 처리 가능 | 한 스레드의 치명적 오류가 프로세스 전체에 영향을 줄 수 있음 |

# 면접 단골 질문

- Q: 멀티스레드 프로그래밍의 장점과 단점은 무엇인가요?
  - 포인트: 자원 공유, 메모리 효율, 전환 비용, 병렬 처리와 Race Condition, Lock 경합, 장애 전파.
- Q: 멀티프로세스 대신 멀티스레드를 선택하는 기준은 무엇인가요?
  - 포인트: 효율과 통신 편의성, 격리와 안정성의 트레이드오프.

# 헷갈리는 점 / 함정

- **"여러 스레드는 항상 병렬로 실행된다"** - 코어 수와 스케줄링에 따라 번갈아 실행될 수도 있다.
- **"동시성 문제는 여러 코어에서만 발생한다"** - 단일 코어에서도 실행 순서가 바뀌며 발생할 수 있다.

# 관련 개념

- [프로세스 vs 스레드](/operating-systems/process-vs-thread.md)
- [Thread-safe](/operating-systems/thread-safety.md)
- [Race Condition](/operating-systems/race-condition.md)
- [컨텍스트 스위칭](/operating-systems/context-switch.md)
