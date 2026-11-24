---
type: CS Concept
title: 직렬 가용성 곱과 다운타임 환산
description: 요청이 차례로 거치는 동기 구성요소의 가용성을 곱해 전체 가용성을 구하고 연간 다운타임으로 바꾸는 계산, 2중화 시 1-(1-a)^2 공식.
tags: [system-design, availability, calculation]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "1-8"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

요청이 여러 구성요소를 차례로 거쳐야 하면 전체 가용성은 각 가용성의 곱이며, 구성요소가 하나 늘 때마다 장애 지점도 하나 는다.

# 핵심 개념

- 공식
  - 직렬: A = a₁ × a₂ × … × aₙ. 99.9% 두 개면 99.8%, 일곱 개면 99.3%.
  - 다운타임: (1 − A) × 8,760시간. 99.79%면 (1 − 0.9979) × 8,760 ≈ 18.4시간.
  - 2중화(병렬, 독립 실패 가정): 1 − (1 − a)². 99.9% 카드는 99.9999%가 되어 다운타임이 약 8.8시간 → 약 32초.
- 곱에 넣는 것과 빼는 것
  - 사용자에서 닿는 **동기** 카드만 곱한다. 곱한 카드 수가 "항 수".
  - 응답을 기다리지 않는 **비동기** 카드(유튜브 인코더)는 뺀다. 잠시 멈춰도 사용자는 응답을 받는다.
  - 사용자 노드는 카드가 아니므로 넣지 않는다.
- 유튜브 수치

| 구성 | 곱 | 다운타임/년 |
| --- | --- | --- |
| HLD 5항 | 0.9999³ × 0.999² = 99.7702% | 약 20.1시간 |
| Deep Dive 11항 | 0.9999⁵ × 0.999⁶ = 99.3518% | 약 56.8시간 |
| 99.9% 카드 6장 2중화 | 0.9999⁵ × 0.999999⁶ = 99.9494% | 약 4.4시간 |
| + 로드 밸런서 2중화 | 99.9594% | 약 3.6시간 |
| 나머지 99.99% 4장까지 2중화 | 99.9994% | 약 3분 |

- 2중화 전략: 곱을 가장 많이 깎는 가장 약한 카드부터 2중화하고, 목표에 닿으면 멈춘다(비용 두 배를 피함). 경로별 목표가 다르면 경로를 나눠 계산한다(시청 경로 CDN, Blob만이면 0.9999² = 99.98%, 이 둘만 2중화해도 99.99% 초과).
- 독립 실패 가정이 깨지면(같은 AZ, 같은 배포 파이프라인) 2중화 계산은 과대평가다. → [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md)

# 면접 단골 질문

- Q: 99.9% 구성요소 세 개를 직렬로 거치면 가용성은? 연간 다운타임은?
  - 포인트: 0.999³ ≈ 99.7%, (1−A)×8,760 ≈ 26시간.
- Q: 비동기 구성요소를 곱에서 빼도 되는 이유는?
  - 포인트: 사용자 응답 경로에 없음. 단, 그 작업의 완료(예: 시청 가능 상태)는 늦어질 수 있다.
- Q: 2중화하면 가용성이 어떻게 바뀌고, 무엇부터 2중화하나요?
  - 포인트: 1 − (1 − a)², 가장 약한 카드부터, 비용 고려.
- Q: Deep Dive에서 카드를 늘렸더니 가용성이 떨어졌다. 왜 늘렸나?
  - 포인트: 11항으로 곱이 내려갔지만 저장소 분리로 각자 확장, 읽기 지연 감소를 얻음.

# 헷갈리는 점 / 함정

- 99.9%를 0.99로 적는 실수.
- 로드 밸런서도 한 대면 단일 장애점이다.
- 2중화 공식은 두 대가 따로 죽는다는 가정 위에서만 맞다.
- 비동기라고 곱에서 뺀다고 해서 그 구성요소가 중요하지 않다는 뜻은 아니다.

# 관련 개념

- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [사례: 배달 앱 주문 접수 시스템](/system-design/case-order-intake.md)
- [사례 - 유튜브 설계](/system-design/case-youtube.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [실패 모델 (Fail-stop, Crash, Omission, Temporal, Byzantine)](/system-design/failure-models.md)
- [메트릭, 골든 시그널과 라벨 카디널리티](/system-design/metrics-and-labels.md)
- [High-Level Design](/system-design/high-level-design.md)
- [설계 평가](/system-design/design-evaluation.md)
- [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md)
- [지연 예산](/system-design/latency-budget.md)
- [복제와 복제 지연](/database/replication.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 8단계 "High-Level Design(HLD)" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=393 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/08-high-level-design.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 10단계 "설계 평가" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=395 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/10-design-evaluation.md)
[3] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
