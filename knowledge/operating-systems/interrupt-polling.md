---
type: CS Concept
title: 인터럽트와 폴링
description: 장치가 CPU에 이벤트를 알리는 인터럽트와 CPU가 장치 상태를 반복 확인하는 폴링의 비교.
tags: [operating-systems, interrupt-polling]
difficulty: medium
frequency: high
timestamp: 2026-10-03T00:00:00Z
---

# 한 줄 정의

장치가 CPU에 이벤트를 알리는 인터럽트와 CPU가 장치 상태를 반복 확인하는 폴링의 비교.

# 핵심 개념

- 인터럽트: SSD/HDD, 네트워크 카드, 키보드 등 장치가 이벤트 발생을 알린다. CPU는 실행 흐름을 잠시 멈춰 커널의 처리 코드를 실행한다.
- 폴링: CPU가 장치 상태를 반복해서 확인한다. 확인에 CPU 시간이 든다.
- 인터럽트 방식에서는 장치의 완료를 기다리는 동안 CPU가 다른 작업을 할 수 있다.
- 이벤트가 아주 빈번하면 인터럽트 처리 비용 때문에 폴링이 유리할 수 있다.
- 블로킹 디스크 읽기 예: 요청 → 스레드 대기 → 완료 인터럽트 → 스레드 Ready → 스케줄러가 선택.

# 면접 단골 질문

- Q: 인터럽트와 폴링은 어떻게 다른가요?
  - 포인트: 알림 주체, 상태 확인 비용, 이벤트 빈도에 따른 선택.

# 헷갈리는 점 / 함정

- 모든 read()가 디스크 작업을 기다리지는 않는다. 페이지 캐시에 데이터가 있으면 디스크 I/O 없이 처리할 수 있다. 인터럽트가 항상 폴링보다 빠른 것도 아니다.

# 관련 개념

- [시스템 콜](/operating-systems/system-call.md)
- [CPU 스케줄링](/operating-systems/cpu-scheduling.md)
- [페이지 캐시와 write, fsync](/operating-systems/page-cache-write-fsync.md)
