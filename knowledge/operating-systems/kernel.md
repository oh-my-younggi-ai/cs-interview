---
type: CS Concept
title: 커널
description: CPU, 메모리, 장치 등의 자원을 관리하는 운영체제의 핵심 소프트웨어.
tags: [operating-systems, kernel]
difficulty: medium
frequency: high
timestamp: 2026-10-03T00:00:00Z
---

# 한 줄 정의

CPU, 메모리, 장치 등의 자원을 관리하는 운영체제의 핵심 소프트웨어.

# 핵심 개념

- 물리적인 장치가 아니라 코드로 작성된 프로그램이다. 메모리에 올라가 CPU에서 실행된다.
- CPU 스케줄링, 메모리 관리, 장치 접근 같은 핵심 기능을 담당한다.
- 응용 프로그램은 시스템 콜로 커널 서비스를 요청한다.
- 스케줄러는 커널 기능이며, 메인 커널 스레드 하나가 계속 작업을 고르는 구조로 이해하지 않는다.

# 면접 단골 질문

- Q: 커널은 운영체제와 어떤 관계인가요?
  - 포인트: 운영체제 전체와 핵심 부분의 관계.

# 헷갈리는 점 / 함정

- 커널은 하드웨어가 아니며, 운영체제 전체와 같은 의미도 아니다.

# 관련 개념

- [운영체제](/operating-systems/operating-system.md)
- [사용자 모드와 커널 모드](/operating-systems/execution-modes.md)
- [시스템 콜](/operating-systems/system-call.md)
- [CPU 스케줄링](/operating-systems/cpu-scheduling.md)
