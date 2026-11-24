---
type: CS Concept
title: Redis의 자료구조와 실행 모델
description: Redis는 메모리 중심 Key-Value 저장소로 여러 자료구조와 캐시, 세션 등의 기능을 제공한다.
tags: [database, redis]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

Redis는 메모리 중심 Key-Value 저장소로 여러 자료구조와 캐시, 세션 등의 기능을 제공한다.

# 핵심 개념

- String, Hash, List, Set, Sorted Set 등의 값 자료구조를 제공한다.
- Sorted Set은 점수를 기준으로 항목을 관리하여 순위와 상위 항목 조회에 활용할 수 있다.
- 캐시와 세션 등에 사용하며 TTL과 영속성 기능을 제공한다.
- 전통적인 Redis 서버의 명령 실행은 주로 단일 스레드에서 이루어지고 네트워크 I/O와 백그라운드 작업에는 다른 스레드나 프로세스를 사용할 수 있다.
- 오래 걸리는 명령은 다른 요청 처리를 지연시킬 수 있으므로 큰 자료구조에 대한 무거운 연산을 주의한다.

# 면접 단골 질문

- Q: Redis는 모든 작업이 싱글 스레드인가요?
  - 포인트: 명령 실행과 I/O 및 백그라운드 구분, 긴 명령의 지연.

# 헷갈리는 점 / 함정

- 메모리 저장소라는 이유만으로 영속성이 없다고 단정하지 않는다. 제품과 버전에 따른 실행 모델 차이를 확인한다.

# 관련 개념

- [Redis의 RDB와 AOF](/database/redis-persistence.md)
- [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md)
- [Redis와 Memcached 비교](/database/redis-vs-memcached.md)
- [재고 차감 전략 (조건부 UPDATE, 캐시 원자 연산, 예약 행 풀)](/system-design/inventory-decrement-strategies.md)

# Citations

[Redis 자료구조](https://redis.io/docs/latest/develop/data-types/)
- [RDBMS와 NoSQL 선택](/database/rdbms-vs-nosql.md)
