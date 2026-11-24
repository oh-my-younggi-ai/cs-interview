---
type: CS Concept
title: 외래키와 참조 무결성
description: 외래키는 참조 대상 키와의 유효한 연결을 보장하는 컬럼 집합과 제약이다.
tags: [database, foreign-key]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

외래키는 참조 대상 키와의 유효한 연결을 보장하는 컬럼 집합과 제약이다.

# 핵심 개념

- 다른 테이블이나 같은 테이블의 기본키 또는 참조 가능한 유일키를 참조한다. 세부 지원 조건은 DBMS에 따라 다르다.
- 주문의 `member_id`가 회원의 PK를 참조한다. 여러 주문이 같은 회원을 참조하므로 FK 값은 중복될 수 있다.
- 유효하지 않은 비NULL 참조값을 저장하면 제약 위반으로 거부한다.
- NULL 허용은 참조 대상 없음의 허용이지, 존재하지 않는 ID의 허용이 아니다.
- 모든 주문에 회원이 필수라면 FOREIGN KEY와 NOT NULL을 함께 적용한다.
- 부모 삭제나 키 변경 시 거부, 연쇄 처리 등의 정책을 요구사항에 맞게 정한다.

# 면접 단골 질문

- Q: 외래키 값은 중복되거나 NULL일 수 있나요?
  - 포인트: 중복 가능, NULL은 별도 제약에 따름, 유효한 참조를 유지.

# 헷갈리는 점 / 함정

- PK와 FK를 테이블마다 하나씩 나눠 두는 것이 아니다. 주문 테이블은 주문 PK와 회원 FK를 함께 가진다.

# 관련 개념

- [슈퍼키, 후보키, 기본키와 복합키](/database/keys.md)
- [무결성과 제약 조건](/database/integrity-constraints.md)
- [엔티티, 관계와 데이터 모델링](/database/data-modeling.md)
