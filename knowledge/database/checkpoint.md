---
type: CS Concept
title: 체크포인트와 복구 시작 지점
description: 체크포인트는 페이지 반영 진척과 복구에 필요한 로그 위치를 관리하여 복구 작업을 줄인다.
tags: [database, checkpoint]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

체크포인트는 페이지 반영 진척과 복구에 필요한 로그 위치를 관리하여 복구 작업을 줄인다.

# 핵심 개념

- 변경 페이지를 디스크에 반영한 진척을 바탕으로 필요한 복구 로그 시작 위치를 전진시킨다.
- 장애 후 로그 전체를 처음부터 처리하지 않고 필요한 구간을 복구할 수 있어 시간을 줄인다.
- InnoDB는 더티 페이지를 점진적으로 flush하는 방식으로 진척을 관리한다.
- 체크포인트 시각 전에 시작하거나 커밋한 모든 작업이 완료됐다는 뜻은 아니다. 복구 기준은 시간 문장보다 로그 위치와 미반영 변경으로 설명한다.

# 면접 단골 질문

- Q: 체크포인트가 복구 시간을 줄이는 이유는 무엇인가요?
  - 포인트: 복구할 로그 범위 축소, 페이지 반영 진척.

# 헷갈리는 점 / 함정

- 체크포인트가 항상 DB 전체를 정지하고 모든 페이지를 한 번에 저장하는 절차는 아니다.

# 관련 개념

- [WAL, Redo와 Undo](/database/wal-redo-undo.md)
- [페이지와 버퍼 풀](/database/pages-and-buffer-pool.md)
- [백업과 복제 비교](/database/backup-vs-replication.md)
