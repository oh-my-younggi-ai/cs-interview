---
type: CS Concept
title: persist와 merge
description: persist는 새 객체 자체를 영속화하고 merge는 상태를 영속 객체에 복사해 반환한다.
tags: [jpa, persist-merge]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

persist는 새 객체 자체를 영속화하고 merge는 상태를 영속 객체에 복사해 반환한다.

# 핵심 개념

- 준영속 객체를 merge해도 원본이 영속 객체로 바뀌지 않는다.
- 반환 대상은 이미 관리 중인 엔티티일 수도 있어 항상 새 객체 생성은 아니다.
- Spring Data JPA save의 기본 구현은 새 엔티티 판단에 따라 persist 또는 merge를 호출한다.

# 면접 단골 질문

- Q: merge에 전달한 객체를 이후 수정하면 자동 변경 감지되는가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- save를 무조건 INSERT 또는 UPDATE 한 종류로 대응시키지 않는다.

# 관련 개념

- [entity-lifecycle](/jpa/entity-lifecycle.md)
- [spring-data-jpa](/jpa/spring-data-jpa.md)
