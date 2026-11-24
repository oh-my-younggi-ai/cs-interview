---
type: CS Concept
title: Spring Transactional과 롤백
description: Transactional은 트랜잭션 매니저를 통해 메서드 실행 경계의 트랜잭션을 관리하도록 선언한다.
tags: [jpa, spring-transactional]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Transactional은 트랜잭션 매니저를 통해 메서드 실행 경계의 트랜잭션을 관리하도록 선언한다.

# 핵심 개념

- 프록시가 트랜잭션을 시작하거나 참여하고 정상 반환 시 커밋을 시도한다.
- 기본 롤백 대상은 밖으로 전파된 RuntimeException과 Error다. Checked 예외는 rollbackFor 등으로 지정한다.
- catch 후 정상 반환이면 보통 커밋하지만 이미 rollback-only라면 확정할 수 없다.
- 내부 호출은 별도 애너테이션을 적용하지 않는다. 바깥 트랜잭션이 있으면 그 안에서 실행된다.

# 면접 단골 질문

- Q: Checked 예외, 내부 호출, rollback-only에서 각각 어떤 결과가 나는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- Transactional이 체크포인트를 만드는 것은 아니다.

# 관련 개념

- [spring-aop](/design-pattern/spring-aop.md)
- [java-exceptions](/programming-language/java-exceptions.md)
- [transaction-propagation](/jpa/transaction-propagation.md)

- [JPA 낙관적 락과 비관적 락](/jpa/jpa-locking.md)
