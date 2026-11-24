---
type: CS Concept
title: OSIV와 영속성 컨텍스트 수명
description: OSIV는 영속성 컨텍스트를 서비스 트랜잭션 이후 웹 요청 종료까지 유지하는 방식이다.
tags: [jpa, osiv]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

OSIV는 영속성 컨텍스트를 서비스 트랜잭션 이후 웹 요청 종료까지 유지하는 방식이다.

# 핵심 개념

- 일반적인 Spring MVC에서 OSIV를 끄면 컨텍스트는 트랜잭션 범위이고 켜면 요청 범위다.
- 같은 스레드에 영구적으로 컨텍스트 하나를 두는 것이 아니다. 요청이나 트랜잭션 종료 시 해제한다.
- 트랜잭션이 끝나도 OSIV 컨텍스트가 열려 있으면 응답 생성 중 지연 로딩이 가능하다.
- 예상치 않은 응답 변환 SQL과 커넥션 장기 점유 가능성을 고려한다.
- OSIV를 끄면 서비스 안에서 필요한 데이터를 조회하고 DTO로 반환하는 방법이 있다.

# 면접 단골 질문

- Q: OSIV를 껐는데도 이미 초기화한 연관 객체를 읽을 수 있는 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 새 컨텍스트를 열기만 해서는 기존 준영속 프록시가 자동으로 연결되지 않는다.

# 관련 개념

- [persistence-context](/jpa/persistence-context.md)
- [lazy-initialization-exception](/jpa/lazy-initialization-exception.md)
- [lazy-proxy](/jpa/lazy-proxy.md)
