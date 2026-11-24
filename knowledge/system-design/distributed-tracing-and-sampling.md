---
type: CS Concept
title: 분산 트레이싱과 샘플링
description: 분산 트레이싱은 trace_id를 서비스와 비동기 경계 너머로 넘겨 요청 하나의 스팬을 잇고, 헤드 또는 테일 샘플링으로 남길 트레이스를 고른다.
tags: [system-design, observability, tracing, sampling]
difficulty: medium
frequency: medium
course: techcourse-system-design-basics
course_step: "4-2"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

분산 트레이싱은 요청이 들어올 때 만든 추적 id(trace_id)를 모든 서비스로 넘겨, 요청 하나가 어디서 얼마나 시간을 썼는지 한 장으로 잇는 방법이다.

# 핵심 개념

## trace_id와 스팬

- 요청이 처음 들어올 때 trace_id를 만들고, 서비스를 넘을 때마다 함께 넘긴다.
  - HTTP: 표준 헤더 `traceparent`.
  - 메시지 큐 이벤트: 메시지 헤더.
- 서비스마다 로그에 trace_id를 적으면 id 하나로 모든 서버의 기록을 모은다([구조화 로그](/system-design/structured-logging.md)).
- **스팬(span)**: 트레이스 안에서 서비스 하나가 한 일. 시작/끝 시각과 부모 스팬을 가진다. 펼치면 요청 하나의 시간 분포가 보인다.
- 예: 환영 메일이 보통 0.2초인데 1.4초 걸렸다. 서비스 스팬은 모두 50ms 안인데 메시지 큐에서 1,200ms 대기 → 서비스 코드보다 [메시지 큐](/system-design/message-queue-delivery.md)의 소비 지연부터 본다.

## 비동기 경계에서 끊긴다

- 비동기 경계: 일을 다른 스레드나 서비스에 맡기고 결과를 기다리지 않는 자리(스레드 간, 메시지 큐).
- trace_id를 따로 실어 보내지 않으면 거기서 끊긴다.
- 저장했다가 나중에 보내는 이벤트([트랜잭셔널 아웃박스](/system-design/transactional-outbox.md))는 **저장할 때 trace_id도 outbox 행에 남겨야** 릴레이가 메시지 헤더에 실을 수 있다. 남기지 않으면 릴레이가 새 트레이스를 시작해 가입 요청과 메일 발송이 두 조각으로 끊긴다.

## 샘플링

| 방식 | 언제 고르나 | 장점 | 단점 |
| --- | --- | --- | --- |
| 헤드 샘플링 | 요청 시작 시 정해 둔 비율(예: 1%) | 단순 | 결과를 모르고 고르므로 드문 오류 요청을 대부분 버린다 |
| 테일 샘플링 | 요청이 끝난 뒤 결과를 보고 | 오류와 느린 요청은 모두, 정상은 1%만 남길 수 있다 | 수집기가 요청이 끝날 때까지 스팬을 모두 붙잡아 둬야 한다 |

- 예: 요청 100건 중 오류 2건, 느린 요청 1건. 헤드 1%가 남긴 1건은 정상 요청이라 오류를 못 본다. 테일은 4건으로 조금 늘지만 봐야 할 3건이 모두 남는다.

## 세 신호 잇기

- 장애는 메트릭으로 알아채고, 트레이스로 좁히고, 로그로 확인한다([메트릭과 라벨](/system-design/metrics-and-labels.md)).
- 로그에는 trace_id를 꼭 넣는다. 메트릭에는 식별자 라벨 대신, 값이 튄 지점에 그때 요청의 trace_id를 예시로 붙여 그래프에서 트레이스로 곧장 넘어간다(시계열은 늘지 않는다).

# 면접 단골 질문

- Q: 헤드 샘플링 1%로는 하루 몇 번 없는 결제 실패 트레이스가 거의 남지 않습니다. 비용을 크게 늘리지 않고 고치려면?
  - 포인트: 정답은 "요청이 끝난 뒤 오류가 났거나 느린 요청은 모두 남기고 정상 요청만 1%"(테일 샘플링). 100%로 올리기(비용 폭증), 결제 id 메트릭 라벨(시계열 폭증), 전부 DEBUG(로그 폭증)는 오답.
- Q: 트레이스와 스팬은 무엇인가요?
  - 포인트: 트레이스는 같은 trace_id로 이은 요청 하나의 기록, 스팬은 그 안에서 서비스 하나가 한 일(시작/끝, 부모).
- Q: trace_id가 자주 끊기는 곳은 어디고 어떻게 막나요?
  - 포인트: 비동기 경계(스레드, 메시지 큐, outbox). HTTP는 traceparent, 큐는 메시지 헤더, outbox는 행에 함께 저장.
- Q: 메트릭 그래프에서 특정 요청의 트레이스로 넘어가려면 어떻게 하나요?
  - 포인트: 라벨이 아니라 exemplar로 trace_id를 붙인다.

# 헷갈리는 점 / 함정

- 헤드 샘플링 비율을 올리는 것은 드문 오류를 잡는 효율적인 해법이 아니다. 문제는 "언제 고르느냐"다.
- 테일 샘플링도 공짜가 아니다. 수집기가 요청 완료까지 스팬을 버퍼링해야 한다.
- outbox에 trace_id를 저장하지 않으면 "릴레이부터 새 트레이스"가 되어 원인 추적이 끊긴다.
- 서비스 스팬이 모두 짧은데 전체가 느리면 큐 대기 같은 서비스 사이 구간을 의심한다.

# 관련 개념

- [구조화 로그와 로그 파이프라인](/system-design/structured-logging.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [메트릭, 골든 시그널과 라벨 카디널리티](/system-design/metrics-and-labels.md)
- [트랜잭셔널 아웃박스](/system-design/transactional-outbox.md)
- [메시지 큐의 전달 보장](/system-design/message-queue-delivery.md)
- [주문 접수 시스템 설계 사례](/system-design/case-order-intake.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 4주차 2단계 "분산 로깅" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=538 (원문 로컬 보관: sources/techcourse/system-design-basics/week-4/02-distributed-logging.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 4주차 1단계 "서비스 모니터링" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=508 (원문 로컬 보관: sources/techcourse/system-design-basics/week-4/01-service-monitoring.md)
