---
type: CS Concept
title: 시스템 콜
description: 응용 프로그램이 파일, 네트워크, 프로세스 등 커널 서비스를 요청하는 인터페이스.
tags: [operating-systems, system-call]
difficulty: medium
frequency: high
timestamp: 2026-10-03T00:00:00Z
---

# 한 줄 정의

응용 프로그램이 파일, 네트워크, 프로세스 등 커널 서비스를 요청하는 인터페이스.

# 핵심 개념

- 예: read(), write(), fork().
- 흐름: 프로그램 요청 → 커널 모드 진입 → 커널이 검증하고 처리 → 사용자 모드 복귀.
- 일반 함수 호출보다 커널 진입과 복귀에 추가 비용이 든다.
- 작은 쓰기를 버퍼에 모으면 시스템 콜 횟수를 줄일 수 있다.

# 면접 단골 질문

- Q: 시스템 콜은 무엇이고 왜 필요한가요?
  - 포인트: 커널 서비스 요청 통로, 자원 접근의 통제.

# 헷갈리는 점 / 함정

- 일반 함수 호출과 다르다. 시스템 콜은 프로그램의 의도적인 요청이고 하드웨어 인터럽트는 장치의 비동기 알림이다.

# 관련 개념

- [커널](/operating-systems/kernel.md)
- [사용자 모드와 커널 모드](/operating-systems/execution-modes.md)
- [인터럽트와 폴링](/operating-systems/interrupt-polling.md)
- [페이지 캐시와 write, fsync](/operating-systems/page-cache-write-fsync.md)
