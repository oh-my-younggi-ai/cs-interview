---
type: CS Concept
title: Elasticsearch와 역색인
description: Elasticsearch는 역색인과 분석을 활용하는 분산 검색 및 분석 엔진이다.
tags: [database, elasticsearch]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

Elasticsearch는 역색인과 분석을 활용하는 분산 검색 및 분석 엔진이다.

# 핵심 개념

- JSON 문서를 저장하고 검색하며 넓게는 문서 지향 NoSQL 저장소로 볼 수 있다. 핵심 역할은 검색과 분석이다.
- **역색인**은 단어/토큰에서 해당 토큰이 등장하는 문서 목록으로 연결한다.
- 모든 문서 텍스트를 훑지 않고 토큰에 연결된 문서 목록을 이용한다.
- 분석기는 토큰화와 정규화를 수행하고 관련도 점수로 검색 결과 순위를 계산할 수 있다.
- **ELK**는 Elasticsearch, Logstash(수집/가공), Kibana(탐색/시각화)의 구성이다. Beats는 수집과 전달에 함께 사용한다.
- RDB의 B-Tree는 키 순서와 범위 탐색, 역색인은 토큰별 문서 접근에 초점이 있다. RDB도 전문 검색 인덱스를 제공할 수 있다.

# 면접 단골 질문

- Q: 역색인은 왜 전문 검색에 유리한가요?
  - 포인트: 토큰에서 문서 목록으로 접근, 전체 문서 탐색 감소.

# 헷갈리는 점 / 함정

- 토큰화 자체가 관련도 정렬을 완성하는 것은 아니다. 검색용 인덱스와 RDB의 인덱스라는 용어의 범위를 구분한다.

# 관련 개념

- [Elasticsearch text와 keyword](/database/text-and-keyword.md)
- [전문 검색과 LIKE 비교](/database/full-text-vs-like.md)
- [RDBMS와 NoSQL 선택](/database/rdbms-vs-nosql.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
