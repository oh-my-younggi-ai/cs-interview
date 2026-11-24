---
type: CS Concept
title: 넥스트 키 잠금
description: 넥스트 키 잠금은 인덱스 레코드와 그 직전 빈 구간을 함께 잠가 범위 내 삽입을 제어한다.
tags: [database, next-key-lock]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

넥스트 키 잠금은 인덱스 레코드와 그 직전 빈 구간을 함께 잠가 범위 내 삽입을 제어한다.

# 핵심 개념

- **레코드 잠금**은 인덱스 항목을, **갭 잠금**은 인덱스 항목 사이의 구간을 보호한다.
- 넥스트 키 잠금은 두 잠금을 결합한다. 키 10과 20 사이에서 20의 넥스트 키 범위는 개념적으로 `(10, 20]`이다.
- 범위 읽기가 보호하는 여러 구간에 새 행을 삽입하지 못하게 하여 팬텀을 방지한다.
- InnoDB REPEATABLE READ의 잠금 범위 읽기와 쓰기에서 사용한다. 유일 인덱스의 유일값 검색은 보통 레코드 잠금만 필요하다.
- 일반 스냅샷 읽기는 변경을 막는 대신 이전 버전을 읽는다. 두 방식을 구분한다.

# 면접 단골 질문

- Q: 넥스트 키 잠금은 레코드 잠금과 어떻게 다른가요?
  - 포인트: 레코드와 앞의 빈 구간, 새 항목 삽입 제한.

# 헷갈리는 점 / 함정

- 항상 모든 조회에 넥스트 키 잠금을 사용하지 않는다. 실제 범위는 인덱스 탐색 경로와 조건에 따른다.

# 관련 개념

- [공유 잠금과 배타 잠금](/database/database-locks.md)
- [격리 수준과 InnoDB 구현](/database/isolation-levels.md)
- [MVCC와 스냅샷 읽기](/database/mvcc.md)

# Citations

[InnoDB 격리 수준과 잠금](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
