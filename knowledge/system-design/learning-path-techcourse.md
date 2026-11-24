---
type: Learning Path
title: 시스템 디자인 기초 4주 학습 경로
description: 우아한테크코스 "시스템 디자인 기초" 미션의 주차와 단계 순서대로 시스템 설계 개념 페이지를 따라가는 학습 경로.
tags: [system-design, learning-path]
course: techcourse-system-design-basics
timestamp: 2026-11-24T00:00:00Z
---

# 시스템 디자인 기초 4주 학습 경로

이 페이지는 개념 페이지를 미션 순서대로 묶은 목차다. 개념 정의는 각 페이지가 소유하고, 여기에는 순서와 목표만 둔다.
원문은 로컬 전용 `sources/techcourse/system-design-basics/`에 있다(Git 제외). 각 단계의 원문 파일 경로를 함께 적었다.

## 학습 방법

1. 단계 원문을 읽는다.
2. 아래 개념 페이지로 정리 내용을 확인한다.
3. 주차가 끝나면 퀴즈 모드로 그 주차 문항을 푼다. 예: "시스템 디자인 1주차 퀴즈", "2주차 3단계 객관식만", "오답 다시". 문항과 채점 키는 로컬 전용 퀴즈 은행 `sources/techcourse/system-design-basics/quiz/`에 있고, 1, 2주차는 공식 "정답과 해설", 3, 4주차는 풀이 단계를 기준으로 채점한다.
4. 개념 페이지의 `# 면접 단골 질문`은 퀴즈의 개념 문항과 모의 면접 출제 범위가 된다. 예: "HLD 퀴즈", "시스템 설계 모의 면접".

## 1주차: 설계 절차와 유튜브 설계

목표: 요구사항, Core Entities, API, HLD, Deep Dive, 설계 평가의 순서로 하나의 서비스를 설계하고 가용성과 지연을 숫자로 말한다.

| 단계 | 개념 페이지 | 원문 |
| --- | --- | --- |
| 1-2 시스템 디자인을 배워야 하는 이유, 1-3 설계 절차와 흔한 실패 | [설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md) | `week-1/02`, `week-1/03` |
| 1-4 기능 요구사항 | [기능 요구사항](/system-design/functional-requirements.md) | `week-1/04` |
| 1-5 비기능 요구사항 | [비기능 요구사항](/system-design/non-functional-requirements.md) | `week-1/05` |
| 1-6 Core Entities | [Core Entities](/system-design/core-entities.md) | `week-1/06` |
| 1-7 API | [시스템 설계의 API](/system-design/system-design-api.md) | `week-1/07` |
| 1-8 High-Level Design | [High-Level Design](/system-design/high-level-design.md), [직렬 가용성](/system-design/serial-availability.md), [지연 예산](/system-design/latency-budget.md), [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md) | `week-1/08` |
| 1-9 Deep Dive | [Deep Dive와 병목](/system-design/deep-dive-and-bottlenecks.md) | `week-1/09` |
| 1-10 설계 평가 | [설계 평가](/system-design/design-evaluation.md) | `week-1/10` |
| 1-11 (선택) 자원 추정 | [자원 추정](/system-design/capacity-estimation.md) | `week-1/11` |
| 1-12 (선택) Back-of-the-Envelope | [봉투 뒷면 계산](/system-design/back-of-the-envelope.md) | `week-1/12` |
| 1주차 종합 | [사례: 유튜브](/system-design/case-youtube.md) | `week-1/13` 정답과 해설 |

## 2주차: 빌딩 블록과 재고 관리

목표: 블록을 고르고, 일관성 모델과 실패 모델로 그 블록이 어떻게 어긋나고 멈추는지 설명한다. 재고 관리 문제에서 초과 판매를 막는다.

| 단계 | 개념 페이지 | 원문 |
| --- | --- | --- |
| 2-1 빌딩 블록 | [빌딩 블록](/system-design/building-blocks.md) | `week-2/01` |
| 2-2 추상화와 일관성, 실패 모델 | [원격 호출의 실패](/system-design/remote-call-failures.md), [일관성 모델](/system-design/consistency-models.md), [실패 모델](/system-design/failure-models.md), [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md) | `week-2/02` |
| 2-3 데이터베이스와 분산 캐시, 샤디드 카운터 | [재고 차감 전략](/system-design/inventory-decrement-strategies.md), [샤디드 카운터](/system-design/sharded-counter.md) | `week-2/03` |
| 2-4, 2-5 재고 관리 문제와 풀이 | [사례: 재고 예약](/system-design/case-inventory-reservation.md) | `week-2/04`, `week-2/05` |
| 2-6 배포 전에 정해 둘 것 | [배포 판정과 되돌리기](/system-design/deployment-health-and-rollback.md) | `week-2/06` |
| 2주차 종합 | 정답과 해설로 채점 | `week-2/07` |

## 3주차: 비동기 경로와 주문 접수

목표: 메시지 큐, Pub/Sub, 스케줄러로 주문을 잃지 않고 한 번만 처리하는 비동기 경로를 설계한다.

| 단계 | 개념 페이지 | 원문 |
| --- | --- | --- |
| 3-1 분산 메시지 큐 | [메시지 큐의 전달 보장](/system-design/message-queue-delivery.md), [Transactional Outbox](/system-design/transactional-outbox.md), [Inbox 중복 제거](/system-design/inbox-deduplication.md) | `week-3/01` |
| 3-2 Pub/Sub | [Pub/Sub과 소비자 그룹](/system-design/pub-sub-and-consumer-groups.md), [서버 푸시](/system-design/server-push.md) | `week-3/02` |
| 3-3 분산 태스크 스케줄러 | [분산 태스크 스케줄러](/system-design/distributed-task-scheduler.md), [리스와 펜싱 토큰](/system-design/lease-and-fencing-token.md) | `week-3/03` |
| 3-4, 3-5 주문 접수 문제와 풀이 | [사례: 주문 접수](/system-design/case-order-intake.md) | `week-3/04`, `week-3/05` |
| 3-6 비동기 경로를 배포할 때 | [배포 판정과 되돌리기](/system-design/deployment-health-and-rollback.md) | `week-3/06` |

## 4주차: 관측 가능성과 메트릭 모니터링

목표: 메트릭, 로그, 트레이스로 장애를 따라가고, 메트릭 모니터링 시스템 자체를 설계한다.

| 단계 | 개념 페이지 | 원문 |
| --- | --- | --- |
| 4-1 서비스 모니터링 | [메트릭과 라벨](/system-design/metrics-and-labels.md), [알림 규칙](/system-design/alerting-rules.md) | `week-4/01` |
| 4-2 분산 로깅 | [구조화 로깅](/system-design/structured-logging.md), [분산 트레이싱과 샘플링](/system-design/distributed-tracing-and-sampling.md) | `week-4/02` |
| 4-3, 4-4 메트릭 모니터링 문제와 풀이 | [사례: 메트릭 모니터링](/system-design/case-metric-monitoring.md) | `week-4/03`, `week-4/04` |
