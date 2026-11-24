---
type: CS Concept
title: 프로세스 동기화
description: 여러 프로세스가 공유 파일, 공유 메모리, 장치에 접근할 때 순서와 동시 접근 수를 제어하는 방법.
tags: [operating-systems, process, synchronization, shared-resource]
difficulty: medium
frequency: high
timestamp: 2026-09-27T00:00:00Z
---

# 한 줄 정의

**프로세스 동기화**는 여러 프로세스가 공유 자원에 접근할 때 접근 순서나 동시 접근 수를 제어해 Race Condition을 방지하고 데이터 일관성을 지키는 것이다.

# 핵심 개념

프로세스는 각자 주소 공간을 가지지만, 파일, 공유 메모리, 프린터 같은 장치는 함께 사용할 수 있다. 예를 들어 두 프로세스가 같은 파일에 동시에 쓰면 내용이나 순서가 깨질 수 있다.

공유 자원에 접근하는 코드 구간은 [임계 구역](/operating-systems/critical-section.md)이며, [Mutex](/operating-systems/mutex.md)나 [Semaphore](/operating-systems/semaphore.md)로 접근을 제어할 수 있다.

스레드 동기화는 같은 문제를 같은 프로세스 안의 여러 스레드에 적용한 경우다. 프로세스 동기화와 스레드 동기화 모두 동시 실행 흐름의 공유 자원 접근을 다룬다.

# 면접 단골 질문

- Q: 프로세스 동기화는 무엇이고 왜 필요한가요?
  - 포인트: 공유 파일, 메모리, 장치, 실행 순서 의존 오류, 데이터 일관성.
- Q: 프로세스는 주소 공간이 분리되는데도 왜 동기화가 필요한가요?
  - 포인트: 파일, 공유 메모리, 장치처럼 프로세스가 함께 쓰는 자원.

# 헷갈리는 점 / 함정

- **"프로세스는 주소 공간이 분리돼 있으므로 동기화가 필요 없다"** - 주소 공간과 별개로 공유 파일, 장치, IPC의 공유 메모리가 존재할 수 있다.
- **"임계 구역은 공유 자원 자체다"** - 임계 구역은 공유 자원에 접근하는 코드 구간이다.

# 관련 개념

- [Race Condition](/operating-systems/race-condition.md)
- [임계 구역](/operating-systems/critical-section.md)
- [Mutex](/operating-systems/mutex.md)
- [Semaphore](/operating-systems/semaphore.md)
