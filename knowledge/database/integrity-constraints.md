---
type: CS Concept
title: 무결성과 제약 조건
description: 무결성은 데이터가 정해진 규칙을 만족하도록 유지하는 성질이며 DB 제약으로 일부를 강제한다.
tags: [database, integrity-constraints]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

무결성은 데이터가 정해진 규칙을 만족하도록 유지하는 성질이며 DB 제약으로 일부를 강제한다.

# 핵심 개념

| 제약 | 역할 |
|---|---|
| PRIMARY KEY | 대표 행 식별, 중복과 NULL 금지 |
| UNIQUE | 지정한 컬럼 조합의 중복 제한 |
| NOT NULL | NULL 금지 |
| CHECK | 지정 조건 위반 거부 |
| FOREIGN KEY | 유효한 참조 유지 |

- `price INT NOT NULL CHECK (price >= 0)`는 필수 가격과 음수 금지를 표현한다.
- CHECK의 결과가 UNKNOWN인 NULL은 보통 거부되지 않으므로 NULL 금지는 별도로 지정한다.
- UNIQUE의 NULL 처리 방식은 DBMS마다 다르므로 후보키의 이론적 조건과 동일시하지 않는다.
- 무결성은 여러 복제본에서 같은 값을 읽는 분산 일관성과 다르다.

# 면접 단골 질문

- Q: CHECK가 있으면 NOT NULL이 필요 없나요?
  - 포인트: 조건 검사와 NULL 금지는 별개, UNKNOWN 처리.

# 헷갈리는 점 / 함정

- CHECK는 분기 코드를 실행하는 if문이 아니라 저장할 값이 조건을 위반하면 거부하는 선언적 제약이다.

# 관련 개념

- [외래키와 참조 무결성](/database/foreign-key.md)
- [트랜잭션과 ACID](/database/transaction.md)
- [멱등성 키와 중복 요청 방지](/database/idempotency.md)
- [데이터베이스와 DBMS](/database/database-and-dbms.md)
- [자연키와 대리키](/database/natural-and-surrogate-keys.md)
- [SQL과 NULL](/database/sql-and-null.md)
