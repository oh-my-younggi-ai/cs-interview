---
type: CS Concept
title: IDENTITY와 SEQUENCE
description: IDENTITY는 INSERT 시 생성된 키를 받고 SEQUENCE는 DB 시퀀스에서 키를 먼저 확보한다.
tags: [jpa, identity-sequence]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

IDENTITY는 INSERT 시 생성된 키를 받고 SEQUENCE는 DB 시퀀스에서 키를 먼저 확보한다.

# 핵심 개념

- IDENTITY의 대표 예는 MySQL AUTO_INCREMENT다.
- SEQUENCE는 키 확보와 INSERT 시점을 분리할 수 있고 할당 최적화도 가능하다.

# 면접 단골 질문

- Q: IDENTITY가 INSERT 쓰기 지연에 제약을 주는 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- SEQUENCE의 시작값이 반드시 1인 것은 아니다.

# 관련 개념

- [write-behind](/jpa/write-behind.md)
