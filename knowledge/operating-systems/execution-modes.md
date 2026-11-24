---
type: CS Concept
title: 사용자 모드와 커널 모드
description: CPU가 실행 코드의 권한을 구분해 시스템 자원을 보호하는 실행 모드.
tags: [operating-systems, execution-modes]
difficulty: medium
frequency: high
timestamp: 2026-10-03T00:00:00Z
---

# 한 줄 정의

CPU가 실행 코드의 권한을 구분해 시스템 자원을 보호하는 실행 모드.

# 핵심 개념

- 사용자 모드: 응용 프로그램을 제한된 권한으로 실행한다.
- 커널 모드: 커널 코드가 특권 명령과 자원 관리 기능을 수행한다.
- 시스템 콜로 커널에 진입해 요청을 처리한 뒤 사용자 모드로 돌아온다.
- 권한과 입력을 검사해 다른 프로그램의 메모리와 시스템을 보호한다.

# 면접 단골 질문

- Q: 사용자 모드와 커널 모드를 나누는 이유는 무엇인가요?
  - 포인트: 직접 접근 제한, 권한 검사, 프로그램과 시스템 보호.

# 헷갈리는 점 / 함정

- 모드 분리는 메모리 누수를 없애는 기능이 아니다. 모드 전환이 항상 다른 스레드로의 전환을 뜻하지도 않는다.

# 관련 개념

- [커널](/operating-systems/kernel.md)
- [시스템 콜](/operating-systems/system-call.md)
- [컨텍스트 스위칭](/operating-systems/context-switch.md)
