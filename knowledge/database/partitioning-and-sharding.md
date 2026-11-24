---
type: CS Concept
title: 파티셔닝, 샤딩과 확장
description: 파티셔닝은 데이터를 나누고 샤딩은 나눈 데이터를 여러 서버에 분산하는 수평 분할 방식이다.
tags: [database, partitioning-and-sharding]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

파티셔닝은 데이터를 나누고 샤딩은 나눈 데이터를 여러 서버에 분산하는 수평 분할 방식이다.

# 핵심 개념

- 파티셔닝은 데이터 관리와 접근 범위 축소를 위한 분할이다. 조건에 맞는 부분만 읽는 pruning이 가능할 수 있다.
- 샤딩은 여러 서버로 수평 분할하여 저장 용량과 작업 부하를 나눈다. 복제를 함께 사용할 수 있다.
- **샤드 키**는 데이터가 어느 샤드에 갈지 결정하는 기준이다.
- 고른 행 수뿐 아니라 저장 크기와 실제 요청량의 분산도 고려한다. 인기 데이터가 한 곳에 몰리면 핫스팟이 생긴다.
- 샤드 간 조회, JOIN, 트랜잭션과 재분배가 복잡해진다.
- 수직 확장은 한 서버의 자원을 늘리고, 수평 확장은 서버 수를 늘린다. 확장 비용과 운영 복잡성을 함께 본다.

# 면접 단골 질문

- Q: 샤드 키를 고를 때 무엇을 고려하나요?
  - 포인트: 데이터와 요청 분포, 조회 지역성, 재분배와 서버 간 연산.

# 헷갈리는 점 / 함정

- 파티셔닝이 항상 여러 서버를 뜻하지 않는다. RDBMS도 수평 확장이 가능하며 제품과 설계에 따라 방식이 다르다.

# 관련 개념

- [복제와 복제 지연](/database/replication.md)
- [RDBMS와 NoSQL 선택](/database/rdbms-vs-nosql.md)
- [2단계 커밋](/database/two-phase-commit.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [샤디드 카운터](/system-design/sharded-counter.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
