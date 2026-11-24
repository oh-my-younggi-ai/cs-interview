---
type: CS Concept
title: Redis와 Memcached 비교
description: 두 저장소는 Key-Value 캐시에 쓰이며 자료구조, 실행 모델과 영속성 제공 범위가 다르다.
tags: [database, redis-vs-memcached]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

두 저장소는 Key-Value 캐시에 쓰이며 자료구조, 실행 모델과 영속성 제공 범위가 다르다.

# 핵심 개념

| 항목 | Redis | Memcached |
|---|---|---|
| 값 모델 | String, Hash, List, Set, Sorted Set 등 | 불투명한 바이트 값 |
| 명령 처리 | 주로 단일 스레드, 다른 작업 스레드도 존재 | 멀티스레드 |
| 영속성 | RDB와 AOF | 일반적인 서버 운영에서 내구성 있는 DB 용도가 아님 |
| 용도 | 캐시, 세션, 점수와 순위 등 | 캐시에 집중 |

- 순위 관리에는 Redis Sorted Set을 고려한다. Memcached는 계산한 결과를 캐시할 수 있지만 순위 관리 로직은 외부에 필요하다.
- Memcached 값은 문자열로만 제한되지 않는다. Redis처럼 값 내부 자료구조를 조작하는 기능과 구분한다.

# 면접 단골 질문

- Q: 순위 관리에는 무엇을 먼저 고려하나요?
  - 포인트: Redis Sorted Set, Memcached는 결과 캐시 가능, 운영 요구 비교.

# 헷갈리는 점 / 함정

- 멀티스레드이므로 항상 더 빠르거나 Redis가 항상 더 좋다고 단정하지 않는다.

# 관련 개념

- [Redis의 자료구조와 실행 모델](/database/redis.md)
- [Redis의 RDB와 AOF](/database/redis-persistence.md)
- [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md)
- [설계 평가와 단일 장애점](/system-design/design-evaluation.md)

# Citations

[Memcached 공식 문서](https://docs.memcached.org/)
[Redis 자료구조](https://redis.io/docs/latest/develop/data-types/)
