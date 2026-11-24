---
type: CS Concept
title: MongoDB와 문서 모델
description: MongoDB는 BSON 문서를 컬렉션으로 관리하며 임베딩과 참조로 데이터 접근을 설계한다.
tags: [database, mongodb]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

MongoDB는 BSON 문서를 컬렉션으로 관리하며 임베딩과 참조로 데이터 접근을 설계한다.

# 핵심 개념

| 관계형 표현 | MongoDB의 가까운 단위 |
|---|---|
| 데이터베이스 | Database |
| 테이블 | Collection |
| 행 | Document |
| 컬럼 | Field |

- BSON은 JSON과 유사한 구조를 바이너리로 표현하며 추가 데이터 타입을 지원한다.
- 문서는 중첩 객체와 배열을 가질 수 있고 같은 컬렉션에서도 필드 구성이 다를 수 있다. 스키마 검증도 설정할 수 있다.
- **임베딩**: 함께 읽는 정보를 한 문서에 포함해 추가 조회를 줄임. 중복과 문서 크기, 갱신 비용 고려.
- **참조**: 다른 문서 ID를 저장해 독립적으로 관리. 여러 곳에서 공유하고 자주 변경되는 정보에 유리할 수 있지만 추가 조회가 필요.
- 인덱스와 여러 문서 트랜잭션도 지원한다. 접근 패턴에 맞는 문서 경계 설계가 중요하다.

# 면접 단골 질문

- Q: 임베딩과 참조는 어떻게 선택하나요?
  - 포인트: 함께 읽는 범위, 크기와 중복, 공유와 변경 패턴.

# 헷갈리는 점 / 함정

- Document는 DB 전체가 아니라 개별 데이터 단위다. 임베딩이 항상 메모리 사용을 줄이는 것은 아니다.

# 관련 개념

- [RDBMS와 NoSQL 선택](/database/rdbms-vs-nosql.md)
- [엔티티, 관계와 데이터 모델링](/database/data-modeling.md)
- [반정규화](/database/denormalization.md)

# Citations

[MongoDB 데이터 모델링](https://www.mongodb.com/docs/manual/data-modeling/)
