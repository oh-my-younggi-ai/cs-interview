---
type: CS Concept
title: URI
description: 웹에서 상품, 사용자, 문서처럼 식별 가능한 리소스를 가리키기 위해 scheme, authority, path, query 등을 조합한 문자열.
tags: [web, uri, url, resource, http]
difficulty: easy
frequency: high
timestamp: 2026-09-15T00:00:00Z
---

# 한 줄 정의

**URI(Uniform Resource Identifier)**는 웹에서 리소스를 식별하는 문자열이다.

# 핵심 개념

## 리소스와 식별

- 리소스는 서버의 파일만 뜻하지 않는다. 상품, 사용자, 게시글, 주문처럼 웹 애플리케이션이 다루는 대상도 리소스다.
- URI는 리소스를 식별하며, 같은 리소스를 가리키는 URI는 API 계약의 일부가 된다.
- URL은 리소스의 위치와 접근 방법을 함께 나타내는 URI의 흔한 형태다. 실무에서는 두 용어를 엄격히 구분하지 않는 경우도 많다.

## URI의 구성 요소

```text
https://api.example.com/products/42?include=reviews
```

| 구성 요소 | 예시 | 역할 |
| --- | --- | --- |
| scheme | `https` | 통신 방식 |
| authority | `api.example.com` | 서버 식별 정보 |
| path | `/products/42` | 리소스 경로 |
| query | `include=reviews` | 조회의 추가 조건 |

- 구성 요소가 모두 필수인 것은 아니다.
- HTTP 요청에서는 메서드와 URI를 함께 사용해 대상 리소스에 대한 의도를 나타낸다. 자세한 메시지 구조는 [HTTP](/web/http.md)를 따른다.

# 면접 단골 질문

- Q: URI와 리소스의 관계를 설명해 보세요.
  - 포인트: 리소스는 웹이 다루는 식별 가능한 대상이며 URI는 그것을 가리키는 문자열.
- Q: `/products/42?include=reviews`에서 path와 query를 구분해 보세요.
  - 포인트: `/products/42`는 대상 경로, `include=reviews`는 조회 조건.
- Q: URL과 URI는 어떻게 다른가요?
  - 포인트: URL은 위치와 접근 방법을 포함하는 URI의 형태이며 실무에서는 혼용되기도 함.

# 헷갈리는 점 / 함정

- **"리소스는 파일뿐이다"** - 도메인 객체나 API가 표현하는 대상도 리소스다.
- **"모든 URI에는 scheme, host, path, query가 있다"** - URI 형식에 따라 일부 구성 요소는 생략될 수 있다.
- **"query는 리소스의 이름이다"** - query는 보통 필터, 정렬, 포함할 관계 같은 추가 조건이다.

# 관련 개념

- [HTTP](/web/http.md)
