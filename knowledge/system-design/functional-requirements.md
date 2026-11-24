---
type: CS Concept
title: 기능 요구사항과 범위 밖
description: 시스템이 무엇을 하는지를 사용자 행동과 응답 문장으로 적고, P0 기능과 일부러 뺀 범위 밖을 이유와 함께 정하는 설계 첫 단계.
tags: [system-design, requirements]
difficulty: easy
frequency: high
course: techcourse-system-design-basics
course_step: "1-4"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

기능 요구사항은 "사용자가 어떤 행동을 하면 시스템이 무엇을 돌려주는가"를 적은 목록이며, 해야 할 일과 함께 일부러 하지 않을 일(범위 밖)을 이유와 함께 적는다.

# 핵심 개념

- 설계 전에 정할 세 가지

| 분류 | 뜻 |
| --- | --- |
| 기능 요구사항 | 시스템이 무엇을 하는가 |
| [비기능 요구사항](/system-design/non-functional-requirements.md) | 설계를 좌우하는 숫자 (DAU, QPS, p99 지연 등) |
| 범위 밖 | 초점을 지키려고 일부러 뺀 것 |

- **P0(priority 0)**: 빠지면 그 서비스라고 부를 수 없는 기능. 유튜브라면 영상 스트리밍과 영상 업로드.
- 유튜브 예: 여섯 기능(스트리밍, 업로드, 제목 검색, 좋아요/싫어요, 댓글, 썸네일)으로 좁힌다. 구독, 알림, 재생목록, 쇼츠, 광고, 라이브 등은 범위 밖.
- 범위 밖 항목마다 지금 하지 않는 이유를 붙인다. "나중에 하겠다"는 이유가 아니다.
  - 구독과 알림: 업로드 하나를 여러 구독자에게 퍼뜨리는 다른 문제라 업로드/시청 흐름을 보여 주는 데 불필요.
  - 라이브: 지연 목표와 전송 방식이 완전히 달라 따로 설계해야 한다.
  - 광고: 수익 모델이라 핵심 흐름과 무관.
- 기능 문장 예: "사용자가 재생을 누르면 서버는 기기와 대역폭에 맞는 해상도의 스트림 주소를 돌려준다."
- 기능 결함과 품질 문제를 구분한다. "재생까지 8초 걸린다"는 기능 결함이 아니라 적지 않은 지연 목표(비기능)를 어긴 것이다.

# 면접 단골 질문

- Q: 유튜브의 P0 기능과 범위 밖을 정해 보세요.
  - 포인트: P0은 스트리밍과 업로드(스트리밍만 고르면 영상 출처를 범위 밖에 명시). 범위 밖 세 개와 각각의 이유.
- Q: "영상 재생이 8초 걸린다"는 신고는 기능 결함인가요?
  - 포인트: 아니다. 재생 기능은 동작했고 비기능(지연 목표) 문제다.
- Q: 범위 밖을 왜 적나요?
  - 포인트: 나중에 "이건 왜 없냐"에 답할 근거, 설계자가 모르는 사이에 범위를 넘는 것 방지.

# 헷갈리는 점 / 함정

- 기능 문장에 "빠르게", "안정적으로" 같은 말을 섞지 않는다. 이런 말은 비기능 요구사항에서 숫자로 바꾼다.
- 범위 밖이 비어 있다면 아직 범위를 좁히지 않은 것이다 (흔한 실패 3번).
- 전부 설계하려 들면 시간 안에 아무것도 끝내지 못한다.

# 관련 개념

- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [Core Entities](/system-design/core-entities.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [설계 평가](/system-design/design-evaluation.md)
- [사례: 유튜브 설계](/system-design/case-youtube.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 4단계 "기능 요구사항" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=389 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/04-functional-requirements.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
