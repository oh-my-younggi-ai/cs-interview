---
type: CS Concept
title: RDBMS와 NoSQL 선택
description: 저장소 선택은 관계와 제약, 데이터 모델, 접근 패턴, 트랜잭션과 운영 비용에 따라 결정한다.
tags: [database, rdbms-vs-nosql]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

저장소 선택은 관계와 제약, 데이터 모델, 접근 패턴, 트랜잭션과 운영 비용에 따라 결정한다.

# 핵심 개념

| 모델 | 표현과 활용 |
|---|---|
| 관계형 | 릴레이션, JOIN, 명시적 스키마와 참조 무결성 |
| Key-Value | 키 기반 접근, 캐시와 세션 |
| Document | 문서와 중첩 구조, 문서 단위 접근 |
| Wide-Column | 행 키 중심의 컬럼 구조와 접근 패턴 |
| Graph | 노드와 연결, 관계와 경로 탐색 |

- 관계가 복잡하고 참조 무결성이 중요하면 RDBMS를 먼저 고려할 수 있다.
- NoSQL은 하나의 기능 집합이 아니고 서로 다른 모델과 제품들의 범주다.
- 스키마 유연성, 필요한 일관성, 트랜잭션 범위, 조회 패턴, 확장과 운영 능력을 함께 비교한다.
- 여러 저장소를 역할에 맞게 함께 쓰는 것도 가능하지만 동기화와 운영 비용이 추가된다.

# 면접 단골 질문

- Q: RDBMS와 NoSQL은 어떤 기준으로 선택하나요?
  - 포인트: 모델과 접근 패턴, 관계와 제약, 트랜잭션, 운영 비용.

# 헷갈리는 점 / 함정

- NoSQL은 트랜잭션이 없고 RDBMS는 수평 확장이 불가능하다는 구분은 틀리다.

# 관련 개념

- [관계형 모델과 릴레이션](/database/relational-model.md)
- [파티셔닝, 샤딩과 확장](/database/partitioning-and-sharding.md)
- [Redis의 자료구조와 실행 모델](/database/redis.md)
- [MongoDB와 문서 모델](/database/mongodb.md)
- [Elasticsearch와 역색인](/database/elasticsearch.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
