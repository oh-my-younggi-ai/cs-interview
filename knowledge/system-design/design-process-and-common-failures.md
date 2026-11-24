---
type: CS Concept
title: 시스템 설계 절차와 흔한 실패
description: 요구사항, Core Entities, API, HLD, Deep Dive 순으로 모호한 요청을 좁혀 가는 설계 절차와 그 순서를 놓쳤을 때 반복되는 실패 유형.
tags: [system-design, design-process, interview]
difficulty: easy
frequency: high
course: techcourse-system-design-basics
course_step: "1-3"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

시스템 설계는 기능 요구사항과 비기능 요구사항을 만족하도록 구성요소, 연결 방식, API, 데이터 모델을 정하는 일이며, "기능을 먼저 돌아가게 만들고 비기능 요구사항은 그다음에 채운다"는 원칙 아래 다섯 단계 순서로 진행한다.

# 핵심 개념

- 바탕에 두는 두 생각
  - **빌딩 블록**: 로드 밸런서, 캐시처럼 어디에나 나오는 구성요소는 따로 깊게 공부해 두고, 문제를 풀 때는 가져다 쓰며 문제 고유의 로직에 집중한다. ([빌딩 블록](/system-design/building-blocks.md))
  - **반복**: 단순한 설계에서 시작해 성능을 재고 병목을 고치기를 되풀이한다.
- 설계 순서와 결과물

| 순서 | 하는 일 | 건너뛰면 |
| --- | --- | --- |
| 1. [요구사항](/system-design/functional-requirements.md) | 핵심 기능을 좁히고 범위 밖을 적는다. [비기능 요구사항](/system-design/non-functional-requirements.md)은 숫자로 | 엉뚱한 문제를 푼다 |
| 2. [Core Entities](/system-design/core-entities.md) | 주고받거나 저장할 핵심 객체의 이름과 뜻 (컬럼은 아직) | 상자 사이로 무엇이 오가는지 설명 못 한다 |
| 3. [API](/system-design/system-design-api.md) | 기능마다 호출과 입출력 | 인터페이스 없이 상자만 는다 |
| 4. [HLD](/system-design/high-level-design.md) | API 하나의 요청 경로를 그리고 구성요소를 하나씩 더한다 | 상자는 있는데 흐름이 없다 |
| 5. [Deep Dive](/system-design/deep-dive-and-bottlenecks.md) | 중요한 비기능 요구 두 곳을 골라 한계, 개선안, 대가를 설명 | 지적을 받고 나서야 방어한다 |

- 마무리로 [설계 평가](/system-design/design-evaluation.md)에서 요구사항과 설계를 대조한다.
- [자원 추정](/system-design/capacity-estimation.md)은 순서에 넣지 않는다. 저장소, 서버 대수, 큐 같은 선택이 계산 결과에 따라 달라질 때만 HLD나 Deep Dive 도중에 한다.
- 범위를 좁히는 것도 실력이다. 핵심 기능 두세 개만 깊게 해도 된다. 시작할 때 어디까지 다룰지 먼저 말한다.
- 데이터를 파악하는 일곱 질문: 현재 크기, 증가 속도, 사용 방식, 읽기/쓰기 비중, 강한 일관성 vs 최종 일관성, 신뢰성 목표, 개인정보와 규제.
- 하지 말 것: 코드 작성, 계획 없이 그리기, 혼자 조용히 설계, 근거(가정) 없는 숫자, 아는 척. 단, 체크리스트를 기계적으로 따르거나 처음 아이디어를 억지로 방어하는 것도 함정이다.
- 흔한 실패 열 가지

| # | 실패 | 증상 |
| --- | --- | --- |
| 1 | 분산 시스템 기초가 얕다 | 일관성, 복제, 샤딩을 용어로만 말한다 |
| 2 | 빌딩 블록을 검은 상자로 다룬다 | 부하와 장애에서 어떻게 움직이는지 모른다 |
| 3 | 요구사항 없이 설계부터 한다 | 범위 밖이 비어 있다 |
| 4 | 트레이드오프를 말하지 못한다 | 장점만 있고 포기한 것이 없다 |
| 5 | 규모 감각이 없다 | 트래픽, 데이터, 성장 속도에 숫자가 없다 |
| 6 | 장애와 성능 저하를 무시한다 | 무엇이 깨지고 사용자가 무엇을 보는지 모른다 |
| 7 | 정답 아키텍처에 매달린다 | 외운 구조를 이유 없이 그린다 |
| 8 | API와 데이터 모델 감각이 약하다 | 인터페이스와 스키마가 없다 |
| 9 | 발표처럼 진행한다 | 함께 검토할 자리가 일방적 브리핑이 된다 |
| 10 | 조건이 바뀌어도 방향을 못 바꾼다 | 처음 그림을 고집한다 |

# 면접 단골 질문

- Q: 설계 문제를 일부러 모호하게 내는 이유는?
  - 포인트: 실무 요청도 모호하므로 모호한 요청을 질문과 가정으로 좁히는 능력을 보려는 것. 출제자의 시간 절약, "정답이 하나라 힌트를 줄인다", "기능을 전부 설계할 수 있는지 본다"는 오답(정답은 하나가 아니고, 전부 설계하려는 것은 피해야 할 일).
- Q: 처음 보는 설계 문제를 받으면 무엇부터 하나요?
  - 포인트: 요구사항(기능, 범위 밖, 숫자로 된 비기능) → Core Entities → API → HLD → Deep Dive. 기능 먼저, 비기능은 나중.
- Q: "부하가 두 배로 늘었다"고 하면 바로 서버를 늘리나요?
  - 포인트: 아니다. 사용자 증가인지, DB 지연 상승인지, 캐시 히트율 하락인지 먼저 확인. 병목이 애플리케이션 계산인데 샤딩하는 식의 익숙한 해법 끼워 맞추기를 경계.
- Q: 저장소를 고를 때 무엇을 묻나요?
  - 포인트: 일곱 질문(크기, 증가 속도, 사용 방식, 읽기/쓰기, 일관성, 신뢰성, 규제).
- Q: 자원 추정은 언제 하나요?
  - 포인트: 고정 단계가 아니다. 선택이 계산 결과에 따라 달라질 때만.

# 헷갈리는 점 / 함정

- 비기능 요구사항을 숫자로 적으라는 말이 모든 자원을 미리 계산하라는 뜻은 아니다.
- 순서를 지키는 것 자체보다 그 순서로 생각을 정리하는 것이 중요하다. 준비한 질문만 하고 상대 말을 듣지 않으면 티가 난다.
- 숫자를 말할 때는 반드시 가정을 함께 말한다.

# 관련 개념

- [기능 요구사항](/system-design/functional-requirements.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [High-Level Design](/system-design/high-level-design.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [설계 평가](/system-design/design-evaluation.md)
- [빌딩 블록](/system-design/building-blocks.md)
- [사례: 유튜브 설계](/system-design/case-youtube.md)
- [시스템 디자인 기초 4주 학습 경로](/system-design/learning-path-techcourse.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 2단계 "시스템 디자인을 배워야 하는 이유" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=388 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/02-why-system-design.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 3단계 "설계 절차와 흔한 실패" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=399 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/03-design-process-and-common-failures.md)
[3] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
