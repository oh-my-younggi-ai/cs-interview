---
type: CS Concept
title: Elasticsearch text와 keyword
description: text는 분석된 토큰 검색에, keyword는 값 단위 정확 일치와 정렬, 집계에 사용한다.
tags: [database, text-and-keyword]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

text는 분석된 토큰 검색에, keyword는 값 단위 정확 일치와 정렬, 집계에 사용한다.

# 핵심 개념

- **text**는 분석기를 적용하여 문장을 토큰화한다. 상품 설명 등의 전문 검색에 적합하다.
- **keyword**는 기본적으로 분석하지 않은 단일 값으로 색인하며 상품 코드나 회원 등급 등의 정확 일치에 적합하다. 정규화 설정은 가능하다.
- 같은 원본 필드에 text와 keyword 하위 필드를 함께 구성하여 다른 접근에 활용할 수 있다.
- 관련도 계산은 쿼리 종류와 검색 문맥에도 달려 있다.

# 면접 단골 질문

- Q: 상품 설명과 상품 코드에는 어떤 타입을 선택하나요?
  - 포인트: 내용 분석은 text, 정확한 식별값은 keyword.

# 헷갈리는 점 / 함정

- 정확 검색이면 무조건 Elasticsearch를 선택해야 하는 것은 아니다. 데이터 타입과 쿼리를 함께 본다.

# 관련 개념

- [Elasticsearch와 역색인](/database/elasticsearch.md)
- [전문 검색과 LIKE 비교](/database/full-text-vs-like.md)

# Citations

[Elasticsearch text](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/text)
[Elasticsearch keyword](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/keyword)
