---
type: CS Concept
title: 페이지와 버퍼 풀
description: 페이지는 저장과 I/O의 단위이고 버퍼 풀은 디스크 페이지를 메모리에 캐시하는 영역이다.
tags: [database, pages-and-buffer-pool]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

페이지는 저장과 I/O의 단위이고 버퍼 풀은 디스크 페이지를 메모리에 캐시하는 영역이다.

# 핵심 개념

- 페이지는 여러 행이나 인덱스 항목 등을 담는 저장 단위다.
- InnoDB의 버퍼 풀은 읽은 페이지를 메모리에 보관하여 반복 디스크 접근을 줄인다.
- INSERT, UPDATE, DELETE가 페이지를 변경하면 메모리와 디스크 내용이 다른 더티 페이지가 생길 수 있다.
- 변경을 모아서 반영하면 같은 페이지의 반복 디스크 쓰기를 줄일 수 있다.
- 커밋 시 데이터 페이지 전체를 즉시 저장하지 않아도 로그를 먼저 내구성 있게 기록하여 복구할 수 있다.

# 면접 단골 질문

- Q: 더티 페이지는 무엇이고 왜 바로 디스크에 쓰지 않나요?
  - 포인트: 메모리 변경과 디스크 반영 차이, 변경 모으기와 로그 복구.

# 헷갈리는 점 / 함정

- 더티는 커밋되지 않았다는 뜻과 동일하지 않다. 로그의 확정과 데이터 페이지 반영 시점은 다를 수 있다.

# 관련 개념

- [WAL, Redo와 Undo](/database/wal-redo-undo.md)
- [체크포인트와 복구 시작 지점](/database/checkpoint.md)
- [인덱스와 B-Tree, B+Tree](/database/b-tree-index.md)
