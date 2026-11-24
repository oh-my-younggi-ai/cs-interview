---
type: CS Concept
title: Thread-safe
description: 여러 스레드의 동시 접근에도 공유 상태의 일관성과 연산 결과를 보장하는 성질.
tags: [operating-systems, thread, thread-safety, concurrency]
difficulty: medium
frequency: high
timestamp: 2026-09-27T00:00:00Z
---

# 한 줄 정의

**Thread-safe**는 여러 스레드가 동시에 같은 객체나 자원에 접근해도 공유 상태의 일관성과 연산 결과가 보장되는 성질이다.

# 핵심 개념

## 설계 방법

- 공유 가변 상태를 줄이고 지역 변수나 스레드별 상태를 사용한다.
- 객체를 불변으로 만들어 생성 뒤 상태가 바뀌지 않게 한다.
- 공유 상태의 임계 구역을 Mutex나 언어의 동기화 도구로 보호한다.
- 원자적 자료형과 동시성 컬렉션처럼 검증된 도구를 사용한다.

`count++`는 읽기, 증가, 쓰기로 나뉠 수 있으므로 원자적 연산이나 상호 배제가 없으면 Thread-safe하지 않다.

동시성 컬렉션은 보통 개별 연산의 안전성을 보장한다. 여러 연산을 묶어 하나의 논리적 작업으로 처리해야 한다면 별도의 원자성 보장이 필요할 수 있다.

# 면접 단골 질문

- Q: Thread-safe하다는 것은 무엇인가요?
  - 포인트: 여러 스레드의 동시 접근, 공유 상태 일관성, 정확한 결과 보장.
- Q: Thread-safe하게 설계하는 방법은 무엇인가요?
  - 포인트: 불변 객체, 공유 상태 축소, 임계 구역 보호, 원자적 연산과 동시성 컬렉션.

# 헷갈리는 점 / 함정

- **"Singleton이면 Thread-safe하다"** - Singleton은 공유 객체일 뿐이며 안전한 생성과 상태 변경 설계가 별도로 필요하다.
- **"동시성 컬렉션을 쓰면 복합 연산도 모두 안전하다"** - 개별 연산이 안전해도 확인 후 수정 같은 복합 연산은 추가 보호가 필요할 수 있다.

# 관련 개념

- [멀티스레드 프로그래밍](/operating-systems/multithread-programming.md)
- [Race Condition](/operating-systems/race-condition.md)
- [임계 구역](/operating-systems/critical-section.md)
- [Mutex](/operating-systems/mutex.md)
