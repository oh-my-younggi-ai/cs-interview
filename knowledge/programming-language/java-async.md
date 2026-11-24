---
type: CS Concept
title: 스레드 풀, CompletableFuture, 가상 스레드
description: Java 비동기 도구는 실행 자원 관리와 나중에 완료될 결과의 연결을 지원한다.
tags: [programming-language, java-async]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Java 비동기 도구는 실행 자원 관리와 나중에 완료될 결과의 연결을 지원한다.

# 핵심 개념

- 스레드 풀은 스레드를 재사용하고 실행 동시성을 관리한다. 사전 생성 여부는 설정에 달린다.
- CompletableFuture는 완료 결과에 후속 처리와 조합을 연결한다.
- join/get은 결과가 준비되지 않았다면 호출자를 기다리게 한다.
- 가상 스레드는 JVM이 플랫폼 스레드에 스케줄링하는 가벼운 스레드다. 지원되는 I/O 대기에서 캐리어를 반환할 수 있다.
- 가상 스레드는 CPU 연산 자체를 빠르게 만들지 않는다.

# 면접 단골 질문

- Q: 비동기로 제출한 직후 join하면 호출자는 기다리지 않는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- thenAccept 실행 스레드는 완료 시점과 실행 방식에 따라 달라진다.

# 관련 개념

- [분야 인덱스](/programming-language/index.md)
