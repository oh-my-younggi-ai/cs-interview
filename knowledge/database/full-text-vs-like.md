---
type: CS Concept
title: 전문 검색과 LIKE 비교
description: 전문 검색은 분석된 토큰과 관련도를, LIKE는 문자열 패턴 일치를 중심으로 처리한다.
tags: [database, full-text-vs-like]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

전문 검색은 분석된 토큰과 관련도를, LIKE는 문자열 패턴 일치를 중심으로 처리한다.

# 핵심 개념

| 방식 | 의미 |
|---|---|
| 전문 검색 | 분석기의 토큰과 검색 모델을 활용, 관련도 순위와 언어 분석 지원 |
| LIKE | 와일드카드로 문자열 패턴 일치 검사 |

- 접두사가 고정된 LIKE는 일반 B-Tree 구간을 활용할 수 있지만 앞에 와일드카드가 있으면 보통 범위 축소가 어렵다.
- Elasticsearch의 match 같은 전문 검색 쿼리는 분석을 활용한다. 모든 쿼리가 동일 분석을 사용하는 것은 아니다.
- RDBMS에도 전문 검색 기능이 있으므로 Elasticsearch와 일반 LIKE의 비교를 DB 전체 기능 비교로 확대하지 않는다.

# 면접 단골 질문

- Q: Elasticsearch 검색과 LIKE는 어떤 점이 다른가요?
  - 포인트: 토큰과 관련도, 문자열 패턴, 인덱스 구조와 쿼리 종류.

# 헷갈리는 점 / 함정

- Elasticsearch가 모든 검색 조건에서 RDBMS보다 빠르다고 보장하지 않는다.

# 관련 개념

- [Elasticsearch와 역색인](/database/elasticsearch.md)
- [Elasticsearch text와 keyword](/database/text-and-keyword.md)
- [인덱스 검색 범위와 조건](/database/sargable-conditions.md)
