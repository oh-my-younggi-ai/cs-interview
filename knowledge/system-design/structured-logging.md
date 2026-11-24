---
type: CS Concept
title: 구조화 로그와 로그 파이프라인
description: 로그는 필드를 정한 구조화 로그로 남기고, 개인정보를 거른 뒤 에이전트와 버퍼를 거쳐 저장소로 보내며, 서비스가 로그 때문에 멈추지 않게 비동기로 쓴다.
tags: [system-design, observability, logging, privacy]
difficulty: medium
frequency: medium
course: techcourse-system-design-basics
course_step: "4-2"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

분산 로깅은 여러 서버에 흩어진 로그를 구조화된 필드로 한곳에 모아, 요청 하나를 기준으로 이어 볼 수 있게 하는 관측 블록이다.

# 핵심 개념

## 왜 필요한가

- 서비스마다 서버가 여러 대이고 로그가 서버마다 쌓인다. 서버에 하나씩 들어가 뒤지면 오래 걸리고, 컴포넌트마다 식별자(outbox 행 번호, 메시지 id)도 달라 무엇으로 찾을지 정하기 어렵다.
- 컨테이너가 재시작하면 그 안의 로그는 사라진다.

## 구조화 로그

- "발송 실패: 시간 초과" 같은 문장은 기계가 서비스나 오류 종류로 골라 찾기 어렵다. 필드를 나눠 남긴다.
- 예시 필드: `ts`, `level`, `service`, `trace_id`, `span_id`, `member_id`, `mail_type`, `event`, `latency_ms`, `error`.
- **필드 이름을 서비스마다 같게** 맞춘다(`member_id` vs `memberNo`면 한 번에 못 찾는다).
- 로그 레벨: 운영은 INFO 이상, 문제가 생기면 그 서비스만 잠시 DEBUG로.
- 같은 오류가 초당 수천 건 쏟아지면 "같은 오류 N건"으로 묶는다. 로그 시스템이 멈추면 정작 필요한 순간에 아무것도 못 본다.

## 개인정보

- 로그는 개인정보가 흔히 새는 길이다. 요청 본문을 통째로 남기면 메일, 전화번호가 검색 가능한 상태로 몇 달 쌓인다.
- 남길 필드를 정하고 그 밖은 적지 않는다. 메일 주소가 필요하면 회원 id만 남기고, 권한 있는 사람이 id로 따로 조회한다.
- 저장 전에 메일/전화번호 모양의 값을 한 번 더 지운다. 비밀번호와 토큰은 어떤 경우에도 남기지 않는다.

## 로그 파이프라인

```text
서비스(표준 출력/파일에 쓰기만) -> 수집 에이전트(서비스명, 서버 정보 부착)
  -> 버퍼(메시지 큐) -> 처리기(개인정보 제거, 형식 맞춤) -> 저장소
```

- 버퍼는 [메시지 큐](/system-design/message-queue-delivery.md)와 같은 역할: 저장소가 잠시 멈추거나 로그가 몰려도 받아 두었다가 이어서 넣는다. 검색 저장소, 장기 보관, 실시간 오류 알림이 같은 버퍼를 각자 읽을 수 있다.
- 보관: 검색 저장소에는 최근 7일, Blob 저장소에는 압축해 90일([CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)).
- 감사 기록(환불 승인, 정산 조정처럼 누가 언제 무엇을 바꿨는지)은 별도 저장소에 트랜잭션으로 쓴다.

## 로그 때문에 서비스가 멈추지 않게

- 로그를 동기로 쓰면 로그가 몰리거나 디스크/로그 저장소가 느려질 때 요청 처리까지 함께 느려지고 멈출 수 있다.
- 서비스는 로그를 메모리의 작은 큐에 넣고 바로 다음 일을 한다. 별도 스레드가 큐를 표준 출력으로 내보낸다.
- 큐가 가득 차면 서비스를 기다리게 하지 않고 **로그를 버린다**. 일반 로그는 몇 건 잃어도 된다고 본다.
- 하나도 잃으면 안 되는 기록은 로그로 다루지 않는다(감사 기록은 트랜잭션으로).

## 정리 표

| 정할 것 | 기준 |
| --- | --- |
| 로그 형식 | 구조화 로그, 필드 이름 통일 |
| 개인정보 | 남길 필드를 정하고 저장 전 한 번 더 제거. 비밀번호, 토큰 금지 |
| 수집 경로 | 서비스는 쓰기만, 에이전트와 버퍼가 나른다. 메모리 큐가 차면 로그를 버린다 |
| 보관 | 검색 저장소 7일, Blob 저장소 압축 90일 |
| 추적 | trace_id를 헤더로 넘김 ([분산 트레이싱과 샘플링](/system-design/distributed-tracing-and-sampling.md)) |

# 면접 단골 질문

- Q: 구조화 로그란 무엇이고 왜 쓰나요?
  - 포인트: 필드로 나눈 로그. 서비스, 오류 종류, trace_id로 기계가 골라 찾을 수 있다. 필드 이름 통일.
- Q: 주문 1234가 사장님 화면에 안 떴다는 문의가 왔습니다. 주문 API부터 게이트웨이까지 어떤 필드를 남겨야 따라갈 수 있나요?
  - 포인트: 모든 서비스에 같은 이름의 `trace_id`, `order_id`, 서비스명, 이벤트명, 시각, 지연, 오류. 고객 연락처나 주소는 남기지 않는다. outbox와 메시지 헤더로 trace_id를 넘긴다.
- Q: 로그 저장소가 느려졌는데 서비스가 같이 멈췄습니다. 원인과 해결책은?
  - 포인트: 요청 처리 중 동기 로그 쓰기. 메모리 큐 + 별도 스레드, 큐가 차면 버리기. 에이전트/버퍼로 분리.
- Q: 로그에서 개인정보를 어떻게 다루나요?
  - 포인트: 허용 필드 목록, id만 남기고 원본은 권한 조회, 저장 전 마스킹, 비밀번호/토큰 금지.
- Q: 하나도 잃으면 안 되는 기록도 로그 파이프라인으로 보내면 되나요?
  - 포인트: 아니다. 로그는 유실을 허용하는 설계다. 감사 기록은 별도 저장소에 트랜잭션으로.

# 헷갈리는 점 / 함정

- "로그는 절대 잃으면 안 된다"고 동기로 쓰면 서비스 가용성을 로그 저장소에 묶게 된다. 일반 로그는 버릴 수 있게 설계한다.
- 요청 본문 전체 로깅은 개인정보 유출 경로다.
- 주문 id 같은 식별자는 로그 필드로는 좋지만 메트릭 라벨로는 안 된다([메트릭과 라벨](/system-design/metrics-and-labels.md)).
- 로그를 모아도 trace_id가 없으면 요청 하나의 로그를 골라내지 못한다.

# 관련 개념

- [분산 트레이싱과 샘플링](/system-design/distributed-tracing-and-sampling.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [메트릭, 골든 시그널과 라벨 카디널리티](/system-design/metrics-and-labels.md)
- [메시지 큐의 전달 보장](/system-design/message-queue-delivery.md)
- [트랜잭셔널 아웃박스](/system-design/transactional-outbox.md)
- [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)
- [주문 접수 시스템 설계 사례](/system-design/case-order-intake.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 4주차 2단계 "분산 로깅" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=538 (원문 로컬 보관: sources/techcourse/system-design-basics/week-4/02-distributed-logging.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 4주차 1단계 "서비스 모니터링" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=508 (원문 로컬 보관: sources/techcourse/system-design-basics/week-4/01-service-monitoring.md)
