---
type: CS Concept
title: WAL, Redo와 Undo
description: WAL은 페이지보다 복구 로그를 먼저 기록하는 원칙이며 Redo와 Undo는 재적용과 취소를 돕는다.
tags: [database, wal-redo-undo]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

WAL은 페이지보다 복구 로그를 먼저 기록하는 원칙이며 Redo와 Undo는 재적용과 취소를 돕는다.

# 핵심 개념

- **Write-Ahead Logging**: 변경 페이지를 영구 저장하기 전에 필요한 로그를 먼저 영구 저장한다.
- 커밋된 변경의 로그를 내구성 있게 남기면 아직 저장하지 않은 데이터 페이지를 장애 후 복구할 수 있다.
- **Redo**: 반영이 필요한 변경을 복구 과정에서 재적용한다.
- **Undo**: 트랜잭션 변경을 취소하고, InnoDB에서는 MVCC 이전 버전 구성에도 활용한다.
- 로그는 데이터 페이지의 여러 랜덤 쓰기를 즉시 수행하는 대신 변경 기록을 모아 내구성 있게 남기는 데 도움이 된다.
- 실제 내구성은 로그 flush 정책, 저장장치와 DBMS 설정에 좌우된다.

# 면접 단골 질문

- Q: 데이터 페이지보다 로그를 먼저 쓰는 이유는 무엇인가요?
  - 포인트: 페이지 미반영 장애에서 로그 기반 재구성, Undo와 Redo 역할.

# 헷갈리는 점 / 함정

- 메모리 로그 버퍼에 기록한 것과 디스크에 내구성 있게 기록한 것은 다르다. 모든 DBMS가 동일 복구 구조를 사용하는 것은 아니다.

# 관련 개념

- [트랜잭션과 ACID](/database/transaction.md)
- [페이지와 버퍼 풀](/database/pages-and-buffer-pool.md)
- [체크포인트와 복구 시작 지점](/database/checkpoint.md)
- [MVCC와 스냅샷 읽기](/database/mvcc.md)
- [Redis의 RDB와 AOF](/database/redis-persistence.md)
