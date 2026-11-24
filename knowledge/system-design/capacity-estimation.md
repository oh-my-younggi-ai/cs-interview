---
type: CS Concept
title: 자원 추정 (스토리지, 대역폭, 서버 대수)
description: 가정을 먼저 적고 스토리지, 대역폭, 서버 대수를 자릿수 수준으로 계산해 설계 선택의 근거로 쓰는 방법.
tags: [system-design, capacity-estimation, calculation]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "1-11"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

자원 추정은 시스템이 얼마나 커야 하는지를 가정 위에서 숫자로 만드는 일로, 정확한 값보다 자릿수(8대인가 8,000대인가)를 맞추는 것이 목표다.

# 핵심 개념

- 설계 순서의 고정 단계가 아니다. 선택이 계산 결과에 따라 달라질 때 HLD나 Deep Dive 도중에 한다.
- 자원을 많이 쓰는 요인부터 찾는다. 유튜브는 스토리지, 서버, 대역폭.
- 가정 (유튜브)

| 항목 | 값 |
| --- | --- |
| 총 사용자 / DAU | 15억 / 5억 |
| 평균 영상 길이 | 5분 |
| 원본 / 압축 (5분) | 600MB / 30MB → 압축 1분 6MB |
| 1분 업로드량 | 500시간 분량 |
| upload : view | 1 : 300 |

- 스토리지: (500 × 60분) × 6MB = 분당 180GB → 하루 약 259TB → 1년 약 94.6PB. 다섯 화질을 같은 크기로 단순화하면 분당 900GB(실제는 저화질이 작아 더 적다).
  - 압축본 하나만 센 값이라 실제는 더 크다(원본 보관, 해상도와 코덱별 결과). 썸네일, 사용자, 메타데이터는 무시할 만큼 작다.
- 대역폭: 업로드 480Gbps × 300 = 시청 약 144Tbps (주고받는 크기가 같다는 단순화).
- 서버 대수: 초당 요청 ÷ 서버 한 대 RPS. DAU 5억을 1초 요청으로 쓰면 5억 ÷ 64,000 ≈ 7,812.5 → 약 8,000대. "하루 사용자 전체가 같은 1초에 온다"는 최악 가정이 숨어 있다.
- 서버 대수를 정하는 것은 하루 총량이 아니라 동시에 몰리는 요청(피크) 가정이다. 가정에 따라 2만 배 가까이 차이 → [봉투 뒷면 계산](/system-design/back-of-the-envelope.md).

# 면접 단골 질문

- Q: 1분 500시간 업로드, 1분 6MB. 압축본만이면 하루 용량은?
  - 포인트: 30,000분 × 6MB = 180GB/분, × 1,440 = 약 259TB. (2.6TB, 26TB, 2.6PB는 오답)
- Q: 업로드 480Gbps, upload:view 1:300이면 시청 대역폭은?
  - 포인트: 약 144Tbps. 시청이 300배라 더 크다.
- Q: 위 스토리지 값이 실제보다 작게 나오는 이유는?
  - 포인트: 원본도 보관, 여러 해상도/코덱 저장. 메타데이터가 압도한다거나 6MB 환산이 틀렸다는 것은 오답.
- Q: 서버 대수 계산에 숨은 가정은?
  - 포인트: DAU 전원이 같은 1초에 요청.

# 헷갈리는 점 / 함정

- 가정을 적지 않은 숫자는 검증할 수 없다. 숫자 옆에 가정을 쓴다.
- 결과가 비현실적이면(DAU 수백만에 서버 2대) 계산을 의심한다.
- "압축본만 셌다"는 단서를 답에 남긴다.

# 관련 개념

- [봉투 뒷면 계산](/system-design/back-of-the-envelope.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [사례: 유튜브 설계](/system-design/case-youtube.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 11단계 "(선택) 자원 추정" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=391 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/11-optional-resource-estimation.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
