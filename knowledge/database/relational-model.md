---
type: CS Concept
title: 관계형 모델과 릴레이션
description: 관계형 모델은 데이터를 속성과 튜플로 구성된 릴레이션으로 표현하는 모델이다.
tags: [database, relational-model]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

관계형 모델은 데이터를 속성과 튜플로 구성된 릴레이션으로 표현하는 모델이다.

# 핵심 개념

- **릴레이션(Relation)**: 속성들로 표현되는 튜플들의 집합. 관계형 DB에서는 테이블로 표현한다.
- **속성(Attribute)**은 열에, **튜플(Tuple)**은 행에 대응한다. 행 하나는 개별 대상이나 사실을 표현한다.
- 관계형이라는 이름의 relation은 테이블 사이의 연결만을 뜻하지 않는다.
- **도메인(Domain)**은 속성이 가질 수 있는 값의 집합이다. 업무 영역을 뜻하는 도메인과 구분한다.
- 이론의 릴레이션은 중복 튜플과 행 순서가 없지만, SQL 결과에는 중복이 가능하며 정렬은 ORDER BY로 지정한다.

# 면접 단골 질문

- Q: 관계형 데이터베이스에서 관계형은 무엇을 뜻하나요?
  - 포인트: 릴레이션 기반 표현, 행과 열, 테이블 간 관계와 구분.

# 헷갈리는 점 / 함정

- 행은 정보가 설명하는 개별 대상이나 사실이고, 열은 대상의 속성이다. 테이블을 연결할 수 있다는 이유만으로 관계형이라고 정의하지 않는다.

# 관련 개념

- [데이터베이스와 DBMS](/database/database-and-dbms.md)
- [엔티티, 관계와 데이터 모델링](/database/data-modeling.md)
- [슈퍼키, 후보키, 기본키와 복합키](/database/keys.md)
- [RDBMS와 NoSQL 선택](/database/rdbms-vs-nosql.md)
