---
type: CS Concept
title: 일관성 모델 (최종, 인과, 순차, 선형화)
description: 복제본 사이에서 읽는 값과 순서를 얼마나 강하게 보장하는지에 따라 최종, 인과, 순차, 강한 일관성으로 나누고 데이터마다 필요한 수준을 고른다.
tags: [system-design, distributed-system, consistency, replication]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "2-2"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

일관성 모델은 복제된 데이터를 읽는 사람이 어떤 값과 어떤 순서를 보게 되는지에 대한 약속이며, 강할수록 쓰기 확인이 늦어지고 장애에 약해진다.

# 핵심 개념

- **쓰기 확인 시점의 차이** (서울에서 좋아요 100 → 101, 복제본은 서울과 도쿄)
  - 최종 일관성: 서울에 쓰자마자 "저장됐다"고 답한다. 도쿄에서는 잠깐 100이 보인다.
  - 강한 일관성: 도쿄까지 101이 된 뒤 답한다. 이후 어디서 읽어도 101. 대신 도쿄 왕복만큼 더 기다리고, 도쿄가 답하지 않으면 쓰기가 멈춘다.
- **약한 것부터 강한 것 순서**

| 모델 | 보장 | 쓰임 |
| --- | --- | --- |
| 최종 일관성 | 쓰기가 멈추면 시간이 지나 모든 복제본이 같아진다. 그전엔 예전 값 가능 | 좋아요 수, 조회수 |
| 인과 일관성 | 원인과 결과로 이어진 연산만 순서를 지킨다. 무관한 연산은 사람마다 순서가 다를 수 있다 | 댓글과 답글 |
| 순차 일관성 | 모두가 같은 하나의 순서로 본다. 각자 쓴 순서는 지키지만 실제 시각 순서와는 다를 수 있다 | 단체 채팅방 |
| 강한 일관성(선형화) | 언제 읽어도 가장 최근에 쓴 값. 쓰기 확인 뒤의 모든 읽기가 그 값을 본다 | 재고 수량, 계좌 잔액 |

- 게시판 예: 철수 글, 관리자 공지, 영희가 철수 글에 단 답글을 민수와 지영이 읽을 때, 아래 모델로 갈수록 두 사람이 보는 목록이 같아지고 선형화에서는 실제로 쓴 순서와도 같아진다.
- **ACID의 C와 CAP의 C**
  - ACID의 일관성: 데이터베이스 규칙(유일 제약, 외래 키)을 지키는 것.
  - CAP의 일관성: 어느 복제본에서 읽어도 최신 값을 받는 것 = 선형화.
- **데이터마다 다르게 고른다** (유튜브)

| 데이터 | 모델 | 이유 |
| --- | --- | --- |
| 영상 피드 | 최종 | 새 업로드를 모두가 같은 순간에 볼 필요 없다 |
| 사용자 데이터 | 강한 | 로그인과 권한. 영상 메타데이터와 따로 저장해 강하게 맞춰도 부담이 작다 |
| 댓글과 답글 | 인과 | 답글이 원 댓글보다 먼저 보이면 안 된다 |
| Blob의 영상 파일, CDN 캐시 | 최종 | 한 번 쓰면 바뀌지 않고, 캐시에 없으면 원본에서 가져온다 |

- 재고 관리에서는 수량 확보는 강한 일관성, 품절 표시는 최종 일관성으로 나눈다([재고 관리 사례](/system-design/case-inventory-reservation.md)).

# 면접 단골 질문

- Q: 답글이 원래 댓글보다 먼저 보이면 안 됩니다. 어떤 일관성 모델이 필요한가요?
  - 포인트: 정답 인과 일관성. 원인과 결과 순서만 지키면 됨. 최종 일관성은 답글이 먼저 보일 수 있음. 순차와 강한 일관성은 필요 이상으로 강함.
- Q: 강한 일관성의 비용은?
  - 포인트: 모든(또는 다수) 복제본 확인까지 쓰기 지연 증가, 복제본이 응답하지 않으면 쓰기 불가(가용성 저하).
- Q: ACID의 C와 CAP의 C는 같은가요?
  - 포인트: 다름. 무결성 규칙 준수 vs 복제본 간 최신 값(선형화).
- Q: 저장소마다 필요한 일관성 모델을 정해 보세요.
  - 포인트: 틀리면 안 되는 데이터인지, 잠깐 예전 값이 보여도 되는지부터 판단하고 이유를 붙임.

# 헷갈리는 점 / 함정

- 순차 일관성은 모두가 같은 순서를 보지만 그 순서가 실제 시각 순서일 필요는 없다. 실제 시각까지 지키는 것이 선형화다.
- 시스템 전체에 한 모델을 고르는 것이 아니라 데이터마다 다르게 고른다.
- "강한 일관성이면 안전하다"로 끝내면 안 된다. 지연과 쓰기 중단이라는 비용을 함께 말한다.

# 관련 개념

- [최종적 일관성](/database/eventual-consistency.md)
- [사례 - 유튜브 설계](/system-design/case-youtube.md)
- [CAP와 PACELC](/database/cap-and-pacelc.md)
- [트랜잭션과 ACID](/database/transaction.md)
- [복제와 복제 지연](/database/replication.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [실패 모델](/system-design/failure-models.md)
- [재고 차감 전략](/system-design/inventory-decrement-strategies.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 2단계 "추상화와 일관성, 실패 모델" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=400 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/02-abstraction-consistency-failure-models.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 7단계 "2주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=515 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/07-week-2-answers.md)
