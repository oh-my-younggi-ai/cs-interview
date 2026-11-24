---
type: CS Concept
title: Java 예외 처리
description: Checked 예외는 처리 또는 전파 선언을 컴파일러가 강제하고 Unchecked 예외는 강제하지 않는다.
tags: [programming-language, java-exceptions]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

Checked 예외는 처리 또는 전파 선언을 컴파일러가 강제하고 Unchecked 예외는 강제하지 않는다.

# 핵심 개념

- IOException은 Checked 예외의 예다. RuntimeException 계열은 Unchecked다.
- try-catch는 현재 위치에서 처리하고 throws는 호출부로 전파함을 선언한다.
- 복구나 의미 있는 대응이 가능한 계층에서 처리한다.
- 예외는 실행 중 발생하며 컴파일러는 처리 규칙 준수를 확인한다.

# 면접 단골 질문

- Q: Checked 예외와 컴파일 시점 오류를 같은 뜻으로 보면 안 되는 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- throws가 중앙 처리 클래스로 직접 보내는 것은 아니다.

# 관련 개념

- [분야 인덱스](/programming-language/index.md)

- [Spring Transactional과 롤백](/jpa/spring-transactional.md)
