---
type: CS Concept
title: 임계 구역
description: 여러 실행 흐름이 공유 가변 상태에 접근할 때 상호 배제나 원자성으로 보호해야 하는 코드 구간.
tags: [operating-systems, concurrency, synchronization, critical-section]
difficulty: medium
frequency: high
timestamp: 2026-09-06T00:00:00Z
---

# 한 줄 정의

**임계 구역(Critical Section)**은 여러 실행 흐름이 공유 가변 상태에 접근할 때 동시 실행으로 정확성이 깨지지 않도록 보호해야 하는 코드 구간이다.

# 핵심 개념

## 보호 범위

- 공유 상태를 읽고, 판단하고, 변경하는 연산이 하나의 논리적 작업이라면 전체가 임계 구역에 포함되어야 한다.
- `count++`처럼 한 줄로 작성된 코드도 읽기, 수정, 쓰기로 나뉠 수 있다.
- Lock을 공유 상태를 읽은 뒤에 획득하면 이미 오래된 값을 사용했을 수 있으므로 임계 구역을 제대로 보호하지 못한다.

## 요구 조건

- **상호 배제(Mutual Exclusion)**: 한 실행 흐름이 임계 구역을 실행하는 동안 다른 실행 흐름은 같은 임계 구역에 진입하지 못한다.
- **진행(Progress)**: 임계 구역이 비어 있다면 진입할 실행 흐름을 불필요하게 무기한 미루지 않아야 한다.
- **한정 대기(Bounded Waiting)**: 특정 실행 흐름이 계속 진입하지 못하는 기아 상태를 방지해야 한다.

## 범위와 성능

- 임계 구역이 너무 좁으면 공유 상태의 불변식을 완전히 보호하지 못한다.
- 임계 구역이 불필요하게 넓으면 Lock 경합이 증가하고 병렬성이 감소한다.
- 보호해야 할 공유 상태와 그 불변식을 먼저 정한 뒤 최소한의 올바른 범위를 선택해야 한다.

# 면접 단골 질문

- Q: 임계 구역은 무엇이며 어디까지 설정해야 하나요?
  - 포인트: 공유 가변 상태, 논리적으로 원자적이어야 하는 읽기-판단-쓰기 전체, 불변식 보호.
- Q: 임계 구역을 넓게 설정하면 어떤 문제가 생기나요?
  - 포인트: Lock 경합 증가, 처리량 감소, 대기 시간 증가, 병렬성 저하.
- Q: 임계 구역 문제를 해결하기 위한 조건은 무엇인가요?
  - 포인트: 상호 배제, 진행, 한정 대기.

# 헷갈리는 점 / 함정

- **"Lock이 걸린 부분이 언제나 올바른 임계 구역이다"** - Lock의 위치가 공유 상태의 읽기-판단-쓰기 전체를 포함하지 않으면 Race Condition이 남는다.
- **"임계 구역은 공유 자원 자체다"** - 임계 구역은 공유 자원에 접근하는 코드 구간이다.
- **"임계 구역을 크게 잡을수록 안전하다"** - 정확성은 높일 수 있지만 경합과 대기 시간이 커지므로 필요한 범위만 보호해야 한다.

# 관련 개념

- [Race Condition](/operating-systems/race-condition.md)
- [Mutex](/operating-systems/mutex.md)
- [Semaphore](/operating-systems/semaphore.md)
- [뮤텍스와 세마포어](/operating-systems/mutex-semaphore.md)
- [프로세스 동기화](/operating-systems/process-synchronization.md)
- [교착 상태](/operating-systems/deadlock.md)
- [기아 상태](/operating-systems/starvation.md)
