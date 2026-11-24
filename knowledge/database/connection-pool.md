---
type: CS Concept
title: 커넥션 풀과 고갈
description: 커넥션 풀은 DB 연결을 재사용하고 동시 연결 수를 제한하며 점유 시간과 DB 처리 능력에 맞춰 크기를 정한다.
tags: [database, connection-pool]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

커넥션 풀은 DB 연결을 재사용하고 동시 연결 수를 제한하며 점유 시간과 DB 처리 능력에 맞춰 크기를 정한다.

# 핵심 개념

- 미리 또는 필요에 따라 생성한 연결을 빌려 쓰고 반환하여 연결 생성 비용을 줄인다.
- 긴 트랜잭션이나 반환 누락은 연결을 오래 점유하여 신규 요청의 대기와 타임아웃을 유발한다.
- HikariCP의 maximumPoolSize는 사용 중과 유휴 연결의 합계 상한이며 기본값은 10이다.
- minimumIdle은 유지하려는 최소 유휴 연결 수다. 미지정 시 maximumPoolSize와 같아 고정 크기 운영을 지향한다.
- 가변 설정은 최대 크기 안에서 부족한 연결을 보충하고 오래된 유휴 연결을 정리한다. TCP AIMD처럼 혼잡에 따라 절반으로 줄이는 방식은 아니다.
- 인스턴스 5개에 풀 20개면 최대 100개 연결이다. 다른 서비스와 관리 연결도 고려한다.
- 풀 확대가 항상 처리량 증가를 뜻하지 않는다. DB 자원, 연결 점유 시간, 실제 부하를 측정한다.

# 면접 단골 질문

- Q: 커넥션 풀의 적정 최대 크기는 몇 개인가요?
  - 포인트: 정답 숫자 없음, 구현 기본값과 권장값 구분, 전체 연결 한도와 부하 측정.

# 헷갈리는 점 / 함정

- HTTP 스레드 수나 동시 사용자 수를 그대로 연결 수로 설정하지 않는다. HikariCP는 TCP 혼잡 제어 알고리즘과 다르다.

# 관련 개념

- [트랜잭션과 ACID](/database/transaction.md)
- [DB 배치 처리와 트랜잭션 크기](/database/batch-processing.md)
- [N+1 문제](/jpa/n-plus-one.md)

# Citations

[HikariCP 설정](https://github.com/brettwooldridge/HikariCP#configuration-knobs-baby)
[풀 크기 가이드](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
