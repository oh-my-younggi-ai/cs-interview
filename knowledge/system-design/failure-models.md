---
type: CS Concept
title: 실패 모델 (Fail-stop, Crash, Omission, Temporal, Byzantine)
description: 노드가 죽는 방식을 다루기 쉬운 순서로 나눈 분류로, 호출자가 실패를 언제 알 수 있는지에 따라 타임아웃과 서킷 브레이커 같은 대응이 달라진다.
tags: [system-design, distributed-system, failure-model, availability]
difficulty: medium
frequency: medium
course: techcourse-system-design-basics
course_step: "2-2"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

실패 모델은 노드가 어떻게 죽는지를 분류한 것으로, 아래로 갈수록 호출자가 실패를 알아채기 어려워 다루기 힘들다.

# 핵심 개념

| 모델 | 무슨 일이 일어나는가 | 왜 어려운가 | 실제 모습 |
| --- | --- | --- | --- |
| Fail-stop | 멈추고, 다른 노드가 바로 안다 | 가장 쉽다 | 프로세스가 내려가 헬스체크에서 바로 빠진다 |
| Crash | 신호 없이 멈춘다. 다른 노드는 모른다 | 멈췄다는 사실부터 알아내야 한다 | 전원이 나갔는데 상대는 응답을 기다린다 |
| Omission | 메시지를 못 보내거나 못 받는다 (send/receive omission) | 살아 있는데 대답이 없다 | 큐나 네트워크 장비가 가득 차 패킷을 버린다 |
| Temporal | 결과는 맞는데 너무 늦게 온다 | 답이 맞아서 알아채기 어렵다 | GC로 몇 초 멈춤, 비효율적 알고리즘, 서버 간 시계 어긋남 |
| Byzantine | 노드마다 다른 값을 말하는 등 앞뒤가 안 맞는다 | 가장 어렵다 | 버그, 디스크 손상, 공격으로 엉뚱한 값 |

- **호출자 입장**: Fail-stop은 바로 거절되니 곧장 다른 노드로 넘긴다. Crash는 타임아웃이 지나야 안다. Byzantine은 답이 제때 오니 틀린 줄 모르고 쓴다.
- **가용성 계산의 두 가정**
  1. 구성요소는 서로 상관없이 죽는다.
  2. 죽으면 바로 멈추고 다른 쪽이 곧바로 안다(fail-stop).
  - 직렬 곱은 1번만, 2중화 계산은 1번과 2번이 모두 맞아야 한다([2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md)).
- **Crash와 Temporal은 2번 가정을 깬다**: 옆에 멀쩡한 한 대가 있어도 호출자가 죽은 쪽을 기다리느라 넘어가지 못한다. 그래서 다음 장치가 있어야 실제 가용성이 계산에 가까워진다.
  - **타임아웃**: 얼마나 기다릴지 정한다.
  - **서킷 브레이커**: 실패가 이어지는 상대에게 한동안 요청을 보내지 않는다.

# 면접 단골 질문

- Q: 노드가 아무 신호 없이 멈춰서 다른 노드는 멈춘 줄도 모릅니다. 어떤 실패인가요?
  - 포인트: 정답 Crash. Fail-stop은 멈춘 것을 확실히 아는 경우, Omission은 살아 있지만 메시지 송수신 실패, Temporal은 맞는 답이 늦게 오는 경우.
- Q: 저장소가 Crash 방식으로 죽으면 사용자 화면에는 무엇이 보이나요?
  - 포인트: "오류가 난다"로는 부족. 예: SQL 데이터베이스가 Crash로 죽으면 API 서버가 타임아웃까지 붙잡히고, 사용자는 목록이 한참 로딩되다가 오류를 본다. 얼마나 기다리다 무엇을 보는지.
- Q: 2중화했는데도 장애 때 응답이 느려지는 이유는?
  - 포인트: 2중화 계산은 fail-stop을 가정. Crash/Temporal이면 감지와 전환 동안 기다림. 타임아웃, 헬스체크, 서킷 브레이커.
- Q: GC 멈춤은 어떤 실패 모델에 해당하나요?
  - 포인트: Temporal. 결과는 맞지만 늦어서 알아채기 어려움.

# 헷갈리는 점 / 함정

- Crash와 Fail-stop의 차이는 "멈췄다"가 아니라 "다른 노드가 그 사실을 바로 아느냐"다.
- Omission은 노드가 살아 있다. 죽은 것으로 오판하기 쉽다.
- 2중화 가용성 공식 1 − (1 − a)²는 실패를 즉시 감지해 전환한다는 가정을 품고 있다.

# 관련 개념

- [원격 호출의 실패와 재시도](/system-design/remote-call-failures.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md)
- [직렬 가용성](/system-design/serial-availability.md)
- [일관성 모델](/system-design/consistency-models.md)
- [리스와 펜싱 토큰](/system-design/lease-and-fencing-token.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 2단계 "추상화와 일관성, 실패 모델" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=400 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/02-abstraction-consistency-failure-models.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 7단계 "2주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=515 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/07-week-2-answers.md)
