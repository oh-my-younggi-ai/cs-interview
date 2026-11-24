---
type: CS Concept
title: JPA 낙관적 락과 비관적 락
description: JPA의 낙관적 락은 버전으로 수정 충돌을 검출하고 비관적 락은 DB 잠금을 먼저 획득한다.
tags: [jpa, jpa-locking]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

JPA의 낙관적 락은 버전으로 수정 충돌을 검출하고 비관적 락은 DB 잠금을 먼저 획득한다.

# 핵심 개념

- Version 조건이 맞지 않으면 낙관적 잠금 예외로 충돌을 알린다.
- 재시도나 사용자 오류 응답 정책은 애플리케이션 책임이다.
- 비관적 잠금이 일반 조회까지 항상 막는 것은 아니다. DB와 잠금 모드에 따라 다르다.

# 면접 단골 질문

- Q: 충돌 빈도와 재시도 가능성을 기준으로 어떤 락을 선택하겠는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 낙관적 락이 충돌을 자동으로 해결하는 것은 아니다.

# 관련 개념

- [optimistic-and-pessimistic-locking](/database/optimistic-and-pessimistic-locking.md)
- [spring-transactional](/jpa/spring-transactional.md)
