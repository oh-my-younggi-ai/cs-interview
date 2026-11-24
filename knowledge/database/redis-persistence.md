---
type: CS Concept
title: Redis의 RDB와 AOF
description: RDB는 시점 스냅샷을, AOF는 쓰기 로그를 저장하여 Redis의 복구를 지원한다.
tags: [database, redis-persistence]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

RDB는 시점 스냅샷을, AOF는 쓰기 로그를 저장하여 Redis의 복구를 지원한다.

# 핵심 개념

| 방식 | 원리 | 비용과 주의 |
|---|---|---|
| RDB | 특정 시점의 데이터 스냅샷 | 마지막 스냅샷 이후 장애 전 변경 유실 가능 |
| AOF | 쓰기 작업 기록을 재실행 | 동기화 정책과 로그 크기, 재작성 비용 |

- 영속성을 끄거나 RDB와 AOF를 함께 사용할 수도 있다.
- AOF의 fsync 정책에 따라 지연과 유실 범위의 절충이 달라진다.
- RDB의 유실 대상은 장애 이후 작업이 아니라 마지막 스냅샷 이후부터 장애 발생 전까지의 미보관 변경이다.
- 어떤 장애에서도 무조건 유실이 없다고 보장하지 않는다.

# 면접 단골 질문

- Q: RDB와 AOF의 차이는 무엇인가요?
  - 포인트: 스냅샷과 명령 기록, 유실 범위와 동기화 정책.

# 헷갈리는 점 / 함정

- 영속성 활성화 자체가 충분한 백업이나 무유실 보장을 뜻하지 않는다.

# 관련 개념

- [Redis의 자료구조와 실행 모델](/database/redis.md)
- [WAL, Redo와 Undo](/database/wal-redo-undo.md)
- [백업과 복제 비교](/database/backup-vs-replication.md)
- [Redis와 Memcached 비교](/database/redis-vs-memcached.md)

# Citations

[Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
