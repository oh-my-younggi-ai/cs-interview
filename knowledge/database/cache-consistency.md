---
type: CS Concept
title: 캐시 TTL과 일관성, 동시 만료
description: TTL은 캐시를 만료시키며 원본 변경과 캐시 장애에 대한 별도 일관성 및 부하 제어가 필요하다.
tags: [database, cache-consistency]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

TTL은 캐시를 만료시키며 원본 변경과 캐시 장애에 대한 별도 일관성 및 부하 제어가 필요하다.

# 핵심 개념

- TTL은 일정 시간 후 값의 사용을 만료시켜 오래된 캐시의 유지 시간을 제한한다.
- cache-aside에서는 캐시 미스 시 DB를 읽고 캐시를 채운다. 원본 변경 시 캐시 갱신이나 삭제를 고려한다.
- TTL 전에 이전 캐시를 읽을 수 있으므로 즉시 일관성을 보장하지 않는다. 동시 읽기/쓰기 경쟁도 고려한다.
- 캐시 장애나 대량 동시 만료는 DB 요청 급증을 유발할 수 있다.
- 만료 시점 분산, 같은 키의 재조회 합치기, 사전 채우기, 부하 제한 등으로 대응한다.
- 캐시는 보통 다시 만들 수 있는 데이터에 사용하며 원본 데이터의 생명주기와 구분한다.

# 면접 단골 질문

- Q: TTL만으로 DB와 캐시의 값이 항상 같아지나요?
  - 포인트: 만료 전 오래된 값, 갱신/무효화와 경쟁, 미스 시 원본 접근.

# 헷갈리는 점 / 함정

- TTL은 작업을 멈추거나 동기화를 실행하는 기능이 아니다. 캐시가 빠르더라도 원본 DB 부하 대비가 필요하다.

# 관련 개념

- [Redis의 자료구조와 실행 모델](/database/redis.md)
- [최종적 일관성](/database/eventual-consistency.md)
- [반정규화](/database/denormalization.md)
- [Redis와 Memcached 비교](/database/redis-vs-memcached.md)
- [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)
- [재고 차감 전략 (조건부 UPDATE, 캐시 원자 연산, 예약 행 풀)](/system-design/inventory-decrement-strategies.md)
- [사례 - 온라인 쇼핑몰 재고 관리](/system-design/case-inventory-reservation.md)
