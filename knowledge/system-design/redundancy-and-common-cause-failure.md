---
type: CS Concept
title: 2중화와 공통 원인 장애
description: 2중화 가용성 1 − (1 − a)²는 두 대가 서로 상관없이 죽고 실패를 즉시 감지한다는 가정에서만 맞으며, 같은 가용 영역이나 같은 배포 파이프라인은 이 가정을 깬다.
tags: [system-design, availability, redundancy, fault-tolerance]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "2-2"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

2중화는 같은 구성요소를 두 대 두어 둘이 동시에 죽을 때만 멈추게 하는 방법이며, 두 대를 함께 죽게 만드는 공통 원인이 있으면 효과가 사라진다.

# 핵심 개념

- **공식**: 한 대의 가용성이 a면 2중화한 가용성은 1 − (1 − a)². 둘이 동시에 죽을 확률 (1 − a)²만 남기 때문이다.
  - 99.9% 카드 → 99.9999%. 연간 다운타임 약 8.8시간 → 약 32초.
- **계산 예** (로드 밸런서 99.99%, API 서버 99.9%, SQL DB 99.9% 직렬. 사용자는 곱에서 제외)

| 구성 | 직렬 곱 | 연간 다운타임 |
| --- | --- | --- |
| 2중화 전 | 0.9999 × 0.999 × 0.999 = 99.7901% | 약 18.4시간 |
| API 서버, DB 2중화 | 0.9999 × 0.999999 × 0.999999 = 99.9898% | 약 54분 |
| 같은 AZ, 같은 배포 파이프라인 | 다시 약 99.79% | 다시 약 18.4시간 |

  - 2중화 뒤에도 2중화하지 않은 로드 밸런서가 전체 한계로 남는다.
- **두 가정** ([실패 모델](/system-design/failure-models.md))
  1. 서로 상관없이 죽는다 → 깨는 것: 같은 가용 영역(AZ)의 정전, 네트워크 장애, 같은 배포 파이프라인의 잘못된 배포 한 번.
  2. 죽으면 바로 알고 넘어간다(fail-stop) → 깨는 것: Crash, Temporal 실패. 감지와 전환 동안 사용자는 느린 응답을 받는다.
- **가용 영역(AZ)**: 한 리전 안에서 서로 떨어진 데이터센터 묶음. 영역마다 전원과 네트워크를 따로 쓴다.
- **대응**: AZ를 분리하고, 배포 시점과 장애 전파 범위를 나누며, 타임아웃, 헬스체크, 장애 전환, 서킷 브레이커를 둔다.
- **2중화 말고 필수 경로에서 빼기**: 재고 관리 최종 설계에서 2중화 뒤 가장 약한 카드는 두 캐시(각 99.9%)였다. 캐시를 2중화하는 대신 캐시가 죽으면 우회하도록 만들면 캐시 장애가 예약 장애로 번지지 않는다([재고 관리 사례](/system-design/case-inventory-reservation.md)).

# 면접 단골 질문

- Q: API 서버와 DB를 2중화하면 가용성이 얼마나 오르나요? 계산 과정을 말해 보세요.
  - 포인트: 1 − (1 − 0.999)² = 0.999999, 전체 99.7901% → 99.9898%, 다운타임 = (1 − 곱) × 8,760시간. 사용자 노드는 곱에서 제외.
- Q: 두 대가 같은 가용 영역에 있고 같은 배포 파이프라인을 쓰면 그 계산이 왜 틀리나요?
  - 포인트: 독립 실패 가정이 깨짐. 정전이나 잘못된 배포 한 번에 함께 죽음. 극단적으로는 한 대일 때 가용성으로 돌아감.
- Q: 2중화했는데도 장애 순간 사용자가 오래 기다린 이유는?
  - 포인트: Crash 실패는 fail-stop 가정을 깸. 타임아웃까지 대기. 타임아웃, 헬스체크, 서킷 브레이커.
- Q: 2중화 뒤에도 남는 가장 약한 카드는 어떻게 다루나요?
  - 포인트: 2중화하거나, 필수 경로에서 빼고 장애 시 우회(예: 캐시 장애 시 DB로 보내고 Rate Limiter로 보호).

# 헷갈리는 점 / 함정

- 2중화 공식이 주는 숫자는 상한이다. 공통 원인이 있으면 실제 가용성은 훨씬 낮다.
- 직렬 곱은 독립 가정만 필요하지만 2중화 계산은 독립과 즉시 감지 두 가정이 모두 필요하다.
- 하드웨어만 나누고 배포 파이프라인을 공유하면 잘못된 배포가 두 대를 동시에 죽인다.

# 관련 개념

- [직렬 가용성](/system-design/serial-availability.md)
- [알림 규칙과 알림 상태](/system-design/alerting-rules.md)
- [실패 모델](/system-design/failure-models.md)
- [설계 평가](/system-design/design-evaluation.md)
- [배포 후 상태 확인과 되돌리기](/system-design/deployment-health-and-rollback.md)
- [복제와 복제 지연](/database/replication.md)
- [재고 관리 사례](/system-design/case-inventory-reservation.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 2단계 "추상화와 일관성, 실패 모델" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=400 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/02-abstraction-consistency-failure-models.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 7단계 "2주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=515 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/07-week-2-answers.md)
