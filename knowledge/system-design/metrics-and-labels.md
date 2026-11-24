---
type: CS Concept
title: 메트릭, 골든 시그널과 라벨 카디널리티
description: 메트릭은 시간에 따라 모은 숫자이며, 골든 시그널로 잴 것을 고르고 값의 가짓수가 정해진 라벨만 붙여 시계열 폭증을 막는다.
tags: [system-design, observability, metrics, monitoring]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "4-1"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

메트릭은 초당 요청 수, 오류율, p99 지연처럼 시간에 따라 모은 숫자이고, 이름과 라벨 값의 조합마다 시계열이 하나씩 생긴다.

# 핵심 개념

## 세 가지 신호

| 신호 | 담는 것 | 쓰임 | 양 |
| --- | --- | --- | --- |
| 메트릭 | 시간에 따라 모은 숫자 | 지금 전체가 괜찮은지, 언제부터 나빠졌는지 | 요청을 하나하나 남기지 않아 오래 두어도 가볍다 |
| 트레이스 | 요청 하나가 지난 경로와 구간별 시간 | 어느 서비스에서 문제가 시작됐는지 좁힌다 | 요청마다 남아 많다 |
| 로그 | 사건 하나하나의 기록 | 그 요청에 정확히 무슨 일이 있었는지 확인 | 요청마다 남아 많다 |

- 장애 추적 순서: 메트릭으로 알아채고, 트레이스로 범위를 좁히고, 같은 `trace_id`로 로그를 찾아 확인한다. 세부는 [분산 트레이싱과 샘플링](/system-design/distributed-tracing-and-sampling.md), [구조화 로그](/system-design/structured-logging.md).

## 무엇을 잴 것인가: 골든 시그널

- 지연, 트래픽, 오류, 포화 네 가지에서 시작하면 빠뜨리는 것이 적다.
  - 주문 접수 예: 주문 생성 p99(지연), 점심 피크 초당 300건(트래픽), 5xx 비율(오류), 커넥션 풀이나 큐처럼 한도가 있는 자원의 사용률(포화).
- 지연과 오류는 **사용자 쪽**에서 잰다. CPU가 낮아도 화면에 주문이 10초 늦게 뜨면 문제가 있다.
- **SLI**: 사용자가 겪는 일을 숫자로 잡은 지표. **SLO**: 그 지표의 목표치. SLO는 [비기능 요구사항](/system-design/non-functional-requirements.md)의 숫자를 그대로 쓴다.
  - 예: "주문 저장부터 화면 표시까지 p99 2초"라면 그 시간의 p99가 SLI, 2초가 SLO.
- 포화는 **자원 쪽**에서 재고, 사용자 지표가 나빠지기 전의 선행 신호로 쓴다. 커넥션 풀 사용률이 80%를 넘어 계속 오르면 곧 p99도 오른다.
- 트래픽은 사용자 지표와 함께 본다. 같은 p99라도 초당 300건일 때와 30건일 때 뜻이 다르다.

## 수집 방식

- 서버는 요청 처리 중 메모리에 숫자를 세어 두기만 하고, 몇 초마다 따로 수집기로 보낸다.
- 요청 처리가 메트릭 저장소를 기다리지 않으므로 저장소가 느려져도 서비스는 계속 돈다. 그래서 관측 카드는 [직렬 가용성 곱](/system-design/serial-availability.md)에 넣지 않는다.

## 라벨과 시계열

- 라벨: 메트릭을 나눠 보기 위한 이름표. 예: 메서드, 상태 코드 라벨로 GET의 500 응답만 본다.
- 시계열: 이름과 라벨 값이 같은 숫자를 시간 순으로 이은 한 줄. **라벨 값 조합마다 시계열 하나**.
- 시계열 수 = 라벨별 값 가짓수의 곱.
  - 메서드 4 × 상태 코드 5 × 경로 20 = 인스턴스당 400개.
  - 여기에 사용자 id(10만 명)를 더하면 4,000만 개.
  - 주문 id를 라벨로 붙이면 하루 주문 100만 건마다 시계열이 100만 개씩 늘어난다.
- 규칙: 라벨에는 값이 몇 가지로 정해진 것만 붙인다. 주문 id, 사용자 id처럼 하나하나 따라가야 하는 값은 로그와 트레이스에 남긴다.
- 그래프에서 특정 요청으로 넘어가고 싶다면, 라벨 대신 값이 튄 지점에 그때 처리한 요청의 `trace_id`를 예시(exemplar)로 붙인다. 예시는 시계열을 늘리지 않는다.

## 정리 표

| 정할 것 | 기준 |
| --- | --- |
| 무엇을 잴까 | 사용자 쪽은 지연과 오류를 트래픽과 함께, 자원 쪽은 포화 |
| 라벨 | 값이 몇 가지로 정해진 것만. 식별자는 로그와 트레이스로 |
| 언제 깨울까 | [알림 규칙](/system-design/alerting-rules.md) 참고 |
| 모니터링 지키기 | 다른 장애 도메인 + 데드맨 스위치 ([알림 규칙](/system-design/alerting-rules.md)) |

# 면접 단골 질문

- Q: 메트릭, 로그, 트레이스는 각각 무엇을 담고, 장애를 볼 때 어떤 순서로 쓰나요?
  - 포인트: 메트릭은 모은 숫자(전체 상태, 시작 시점), 트레이스는 요청 하나의 경로와 구간 시간(범위 좁히기), 로그는 사건 기록(확인). 같은 trace_id로 연결.
- Q: 메트릭에 주문 id를 라벨로 붙이면 어떤 문제가 생기나요?
  - 포인트: 정답은 "주문마다 시계열이 생겨 저장소가 감당하지 못한다". 라벨 조합마다 시계열이 생기는 원리. "조금 느려질 뿐", "숫자라서 라벨로 못 쓴다", "로그가 안 남는다"는 오답. 식별자는 로그/트레이스로 보낸다.
- Q: 골든 시그널 네 가지와 각각을 어느 쪽(사용자/자원)에서 재는지 설명하세요.
  - 포인트: 지연, 트래픽, 오류, 포화. 지연·오류는 사용자 쪽(SLI), 포화는 자원 쪽 선행 신호, 트래픽은 맥락으로 함께 본다.
- Q: SLI와 SLO의 차이는 무엇이고, SLO는 어디서 가져오나요?
  - 포인트: SLI는 사용자 경험을 잡은 지표, SLO는 목표치. 비기능 요구사항의 숫자를 그대로 쓴다.
- Q: 메트릭 수집이 서비스 가용성을 떨어뜨리지 않으려면 어떻게 보내야 하나요?
  - 포인트: 메모리에 세어 두고 주기적으로 따로 보낸다(요청 경로에서 기다리지 않음). 그래서 직렬 가용성 곱에서 관측 카드를 뺄 수 있다.

# 헷갈리는 점 / 함정

- CPU가 낮다고 서비스가 정상인 것은 아니다. 사용자 쪽 지표(SLI)로 판단한다.
- 시스템의 한계는 초당 샘플 수보다 **시계열 수**에서 먼저 오는 경우가 많다. 저장소는 활성 시계열마다 인덱스와 최근 값을 메모리에 둔다([메트릭 모니터링 사례](/system-design/case-metric-monitoring.md)).
- 메트릭에 식별자를 넣지 않는 대신 exemplar로 trace_id를 연결한다. 라벨과 exemplar를 혼동하지 않는다.
- 관측 블록을 동기로 호출하면 곱에서 뺄 수 없다. "곱에서 빼도 된다"는 비동기로 보낸다는 전제가 있어야 성립한다.

# 관련 개념

- [알림 규칙과 알림 상태](/system-design/alerting-rules.md)
- [구조화 로그와 로그 파이프라인](/system-design/structured-logging.md)
- [분산 트레이싱과 샘플링](/system-design/distributed-tracing-and-sampling.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [직렬 가용성](/system-design/serial-availability.md)
- [배포 후 판정과 되돌릴 조건](/system-design/deployment-health-and-rollback.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 4주차 1단계 "서비스 모니터링" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=508 (원문 로컬 보관: sources/techcourse/system-design-basics/week-4/01-service-monitoring.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 4주차 2단계 "분산 로깅" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=538 (원문 로컬 보관: sources/techcourse/system-design-basics/week-4/02-distributed-logging.md)
[3] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 4주차 4단계 "메트릭 모니터링 풀이와 Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=510 (원문 로컬 보관: sources/techcourse/system-design-basics/week-4/04-metric-monitoring-solution-deep-dive.md)
