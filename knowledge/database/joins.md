---
type: CS Concept
title: JOIN과 ON, WHERE
description: JOIN은 조건에 따라 행을 결합하며 외부 조인에서 ON과 WHERE는 보존되는 행에 다른 영향을 준다.
tags: [database, joins]
difficulty: medium
frequency: high
timestamp: 2026-10-07T00:00:00Z
---

# 한 줄 정의

JOIN은 조건에 따라 행을 결합하며 외부 조인에서 ON과 WHERE는 보존되는 행에 다른 영향을 준다.

# 핵심 개념

| 종류 | 행의 결합과 보존 |
|---|---|
| INNER | 조건에 맞는 행 조합만 반환 |
| LEFT | 왼쪽 행 유지, 상대가 없으면 오른쪽을 NULL로 채움 |
| RIGHT | 오른쪽 행 유지, 상대가 없으면 왼쪽을 NULL로 채움 |
| FULL OUTER | 양쪽의 매칭되지 않은 행도 유지, 지원 여부는 DBMS에 따름 |
| CROSS | 모든 행 조합, N행과 M행이면 N×M행 |
| SELF JOIN | 같은 테이블을 서로 다른 역할로 연결하는 사용 방식 |

- 회원 한 명에 주문 두 건이 맞으면 INNER JOIN 결과도 두 행이다.
- **ON**은 연결할 상대를 결정한다. LEFT JOIN의 ON에서 주문 101만 허용해도 왼쪽 회원은 모두 남는다.
- **WHERE**는 JOIN 결과를 거른다. `WHERE order_id = 101`이면 NULL로 채워진 행도 제외한다.
- JOIN은 원본 테이블을 실제로 병합하지 않고 조회 결과를 만든다.

# 면접 단골 질문

- Q: LEFT JOIN에서 오른쪽 조건을 ON과 WHERE에 둘 때 차이는 무엇인가요?
  - 포인트: 매칭 조건과 최종 필터, NULL 확장 행의 제거 여부.

# 헷갈리는 점 / 함정

- WHERE가 항상 LEFT JOIN을 INNER JOIN으로 바꾸는 것은 아니다. 오른쪽 NULL 행을 거부하는 조건인지 확인한다.

# 관련 개념

- [페치 조인](/jpa/fetch-join.md)
- [SQL과 NULL](/database/sql-and-null.md)
- [서브쿼리와 EXISTS](/database/subquery-and-exists.md)
- [엔티티, 관계와 데이터 모델링](/database/data-modeling.md)
