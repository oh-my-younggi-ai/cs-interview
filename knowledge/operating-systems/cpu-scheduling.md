---
type: CS Concept
title: CPU 스케줄링
description: 커널이 실행 가능한 스레드 중 다음에 CPU를 사용할 대상을 선택하는 기능.
tags: [operating-systems, cpu-scheduling]
difficulty: medium
frequency: high
timestamp: 2026-10-03T00:00:00Z
---

# 한 줄 정의

커널이 실행 가능한 스레드 중 다음에 CPU를 사용할 대상을 선택하는 기능.

# 핵심 개념

| 상태 | 의미 |
|---|---|
| Running | CPU에서 실행 중 |
| Ready | CPU를 받으면 실행 가능 |
| Blocked | I/O 완료나 다른 조건을 기다리는 중 |

- I/O 대기에 들어간 스레드는 Blocked가 되어 실행 대상에서 빠진다.
- I/O가 완료되면 Ready가 되며, 스케줄러가 선택해야 Running이 된다.
- 스케줄러는 커널 코드다. 선택 후 컨텍스트 스위칭으로 실행 대상을 바꾼다.
- 선점형: 운영체제가 실행 중인 작업을 중단하고 다른 작업을 선택할 수 있다.
- 비선점형: 종료, 대기, 자발적인 양보 전까지 현재 작업이 실행한다.

| 정책 | 기준 | 주의점 |
|---|---|---|
| FCFS | 먼저 도착한 작업 | 긴 작업 뒤의 짧은 작업도 기다림 |
| SJF | 짧은 실행 시간 | 긴 작업의 기아 가능 |
| 라운드 로빈 | 시간 할당량만큼 번갈아 실행 | 할당량이 작으면 전환 비용 증가 |

# 면접 단골 질문

- Q: I/O가 끝난 스레드는 즉시 실행되나요?
  - 포인트: Ready와 Running의 차이, 스케줄러의 선택 필요.

# 헷갈리는 점 / 함정

- Ready는 실행 중이라는 뜻이 아니다. 스케줄러는 별도의 메인 커널 스레드 하나를 뜻하지 않는다.

# 관련 개념

- [커널](/operating-systems/kernel.md)
- [인터럽트와 폴링](/operating-systems/interrupt-polling.md)
- [컨텍스트 스위칭](/operating-systems/context-switch.md)
- [동시성과 병렬성](/operating-systems/concurrency-parallelism.md)
