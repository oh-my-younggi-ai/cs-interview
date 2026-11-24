---
type: CS Concept
title: MVCC와 스냅샷 읽기
description: MVCC는 여러 데이터 버전으로 읽기의 가시성을 관리하여 읽기와 쓰기의 간섭을 줄인다.
tags: [database, mvcc]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

MVCC는 여러 데이터 버전으로 읽기의 가시성을 관리하여 읽기와 쓰기의 간섭을 줄인다.

# 핵심 개념

- **Multi-Version Concurrency Control**. 읽기 기준에 맞는 버전을 선택하여 다른 트랜잭션의 변경 전 데이터를 읽을 수 있다.
- 스냅샷은 DB 전체 물리 복사본이 아니라 가시성 기준이다. InnoDB는 Undo 정보로 필요한 과거 버전을 구성한다.
- 비잠금 스냅샷 읽기는 쓰기 종료를 기다리지 않고 이전 버전을 읽을 수 있다.
- READ COMMITTED는 문장마다, REPEATABLE READ는 보통 첫 일관된 읽기 기준을 유지한다.
- 자신의 변경은 보일 수 있으므로 모든 결과가 과거 한 시점의 외부 복사본과 완전히 같다고 단정하지 않는다.
- 비용: 과거 버전 저장과 정리. 긴 트랜잭션은 필요한 이전 버전 정리를 지연시킬 수 있다.
- 쓰기 간 충돌과 갱신 손실은 별도의 잠금, 버전 검사 등으로 처리한다.

# 면접 단골 질문

- Q: MVCC가 읽기와 쓰기를 동시에 처리하는 원리는 무엇인가요?
  - 포인트: 가시성에 맞는 이전 버전, 비잠금 읽기, 버전 유지 비용.

# 헷갈리는 점 / 함정

- MVCC가 모든 잠금을 없애거나 갱신 손실을 자동 방지하지 않는다. 잠금 읽기와 일반 읽기를 구분한다.

# 관련 개념

- [격리 수준과 InnoDB 구현](/database/isolation-levels.md)
- [공유 잠금과 배타 잠금](/database/database-locks.md)
- [넥스트 키 잠금](/database/next-key-lock.md)
- [WAL, Redo와 Undo](/database/wal-redo-undo.md)
- [커버링 인덱스](/database/covering-index.md)
- [읽기 이상과 갱신 손실](/database/concurrency-anomalies.md)

# Citations

[InnoDB 스냅샷 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
