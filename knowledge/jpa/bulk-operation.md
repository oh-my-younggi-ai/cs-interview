---
type: CS Concept
title: JPA 벌크 연산
description: 벌크 연산은 엔티티별 변경 감지를 거치지 않고 여러 행을 직접 UPDATE 또는 DELETE한다.
tags: [jpa, bulk-operation]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

벌크 연산은 엔티티별 변경 감지를 거치지 않고 여러 행을 직접 UPDATE 또는 DELETE한다.

# 핵심 개념

- 관리 중인 객체의 값은 자동으로 동기화되지 않아 DB와 달라질 수 있다.
- 기존 변경을 flush한 뒤 벌크를 실행하고 clear 후 재조회하는 흐름을 고려한다.

# 면접 단골 질문

- Q: 벌크 UPDATE 후 find로 같은 ID를 조회했는데 옛 값이 나오는 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- clear는 미반영 변경을 잃게 할 수 있으므로 선행 flush 필요성을 확인한다.

# 관련 개념

- [first-level-cache](/jpa/first-level-cache.md)
- [flush](/jpa/flush.md)
