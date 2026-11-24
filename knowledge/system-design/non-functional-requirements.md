---
type: CS Concept
title: 비기능 요구사항
description: 가용성, 확장성, 성능, 신뢰성을 숫자와 단위로 적고 일관성을 어디까지 양보할지(CAP, PACELC) 데이터마다 정하는 단계.
tags: [system-design, requirements, availability, consistency]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "1-5"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

비기능 요구사항은 시스템이 그 일을 "얼마나 잘" 해내야 하는지를 숫자와 단위로 적은 것이며, 같은 기능이라도 이 숫자가 구조를 바꾼다.

# 핵심 개념

- 사내 영상 게시판과 유튜브는 "재생" 기능은 같지만, 비기능 요구사항 때문에 구조가 완전히 다르다.
- "빠르게", "안정적으로"는 요구사항이 아니라 바람이다. 숫자가 있어야 서버 대수와 복제 수를 정한다.

| 항목 | 무엇을 재나 | 적는 법 | 유튜브 예시 답안 |
| --- | --- | --- | --- |
| 가용성 | 멈추지 않고 응답하는 시간 비율 | 퍼센트 + 1년 다운타임 | 시청 99.99%(약 52분/년), 업로드 99.9%(약 8.8시간/년) |
| 확장성 | 사용자, 데이터가 늘어도 같은 성능 유지 | DAU, 피크 QPS, 하루 데이터 증가량 | DAU 5억, 1분에 500시간 업로드. 10배가 돼도 서버를 더해 같은 지연 |
| 성능 | 사용자가 기다리는 시간 | p99 | 첫 화면 p99 2초 이하, 버퍼링은 시청 시간의 1% 이하 |
| 신뢰성 | 맡긴 것이 끝까지 무사한가 | 잃어도 되는 양 | 업로드 응답(202)을 받은 영상은 하나도 잃지 않는다 |

- 가용성과 다운타임

| 가용성 | 1년 | 한 달 |
| --- | --- | --- |
| 99% | 3.65일 | 7.2시간 |
| 99.9% | 8.76시간 | 43.2분 |
| 99.99% | 52.56분 | 4.32분 |
| 99.999% | 5.26분 | 25.9초 |

  - 9가 하나 늘 때마다 다운타임은 1/10. 99.99%부터는 사람이 알림을 받고 대응하기 전에 지나가므로 자동 복구가 필요하다.
  - 목표는 기능마다 다르게 둔다(시청 > 업로드).
- p99를 쓰는 이유: 1,000건 중 980건 0.5초, 20건 8초면 평균 0.65초지만 p99는 8초. 평균은 느린 사용자를 가린다.
- 가용성 vs 신뢰성: 가용성은 "지금 쓸 수 있나", 신뢰성은 "맡긴 것이 그대로 남아 있나". 잘 열리지만 영상이 깨져 있으면 가용성 높고 신뢰성 낮음.
- 일관성 양보: 복제본 사이 값 맞추기에 시간이 걸린다(서울 101, 도쿄 100).
  - [CAP](/database/cap-and-pacelc.md): 네트워크 파티션이 난 순간 C(최신 값 아니면 응답 안 함)와 A(가진 값으로라도 응답) 중 택일. 분산 시스템에서 P는 피할 수 없다.
  - PACELC: 파티션 시 A/C, 평소(Else)에는 지연(L)과 일관성(C) 사이 택일. PA/EL, PC/EC 등으로 부른다.
  - 데이터마다 다르게: 좋아요 수와 영상 피드는 PA/EL, 계정 정보는 PC/EC.

# 면접 단골 질문

- Q: 유튜브의 비기능 요구사항을 숫자로 적어 보세요.
  - 포인트: 네 항목 모두 숫자와 단위, 가용성은 다운타임으로 환산, 성능은 p99, 신뢰성은 잃어도 되는 양.
- Q: 영상 피드는 PACELC에서 무엇을 택하나요?
  - 포인트: PA/EL. 파티션 시 예전 목록이라도 보여 주고(A), 평소엔 가까운 복제본에서 바로 읽는다(L). PC/EC면 파티션 때 피드가 안 열리고 평소에도 느려진다. 계정 정보에 어울리는 선택.
- Q: 성능 목표를 평균으로 적으면 안 되는 이유는?
  - 포인트: 평균은 꼬리 지연을 가린다. p99 예시.
- Q: 99.9%와 99.99%의 차이를 설명하세요.
  - 포인트: 8.76시간 vs 52.56분/년. 99.99%는 자동 복구가 필요.
- Q: CAP의 A와 가용성 목표 99.99%의 A는 같은가요?
  - 포인트: 다르다. CAP의 A는 파티션 순간 살아 있는 서버가 오류 대신 응답하는지.

# 헷갈리는 점 / 함정

- 가용성을 99%로 적으면 1년 3.65일 다운이라 유튜브에는 낮다.
- 모든 기능에 최고 목표를 붙이면 무엇이 중요한지 알 수 없다.
- CAP을 "셋 중 둘 고르기"로만 설명하면 부족하다. P는 피할 수 없으니 파티션 시 C와 A 중 선택.
- 가용성과 신뢰성을 혼동하지 않는다.

# 관련 개념

- [기능 요구사항](/system-design/functional-requirements.md)
- [알림 규칙과 알림 상태](/system-design/alerting-rules.md)
- [봉투 뒷면 계산 (Back-of-the-Envelope)](/system-design/back-of-the-envelope.md)
- [빌딩 블록과 블록 고르는 순서](/system-design/building-blocks.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [사례 - 유튜브 설계](/system-design/case-youtube.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [메트릭, 골든 시그널과 라벨 카디널리티](/system-design/metrics-and-labels.md)
- [CAP와 PACELC](/database/cap-and-pacelc.md)
- [최종적 일관성](/database/eventual-consistency.md)
- [복제와 복제 지연](/database/replication.md)
- [직렬 가용성 곱](/system-design/serial-availability.md)
- [지연 예산](/system-design/latency-budget.md)
- [일관성 모델](/system-design/consistency-models.md)
- [자원 추정](/system-design/capacity-estimation.md)
- [설계 평가](/system-design/design-evaluation.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 5단계 "비기능 요구사항" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=390 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/05-non-functional-requirements.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
