---
type: CS Concept
title: High-Level Design (HLD)
description: 시스템의 큰 구성요소와 그 사이 요청 흐름을 한 장에 그려 P0 기능의 요청이 사용자에서 저장소까지 끊기지 않고 흐르는지 확인하는 설계 단계.
tags: [system-design, hld, architecture]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "1-8"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

HLD(고수준 설계)는 상자(구성요소)와 화살표(통신, 데이터 흐름)로 시스템을 한 장에 그린 설계로, 클래스나 컬럼 같은 세부는 정하지 않고 P0 기능의 요청이 끊김 없이 저장소까지 흐르는지만 확인한다.

# 핵심 개념

- 그리는 순서: [API](/system-design/system-design-api.md) 하나를 골라 요청이 들어와 처리, 저장되고 응답으로 돌아가는 길을 그리고, 다른 API에 필요한 구성요소를 하나씩 더한다.
- HLD는 기능 요구사항을 채우는 단계다. 비기능 숫자는 [Deep Dive](/system-design/deep-dive-and-bottlenecks.md)에서 채운다. 결과물은 그림 한 장과 그 그림으로 계산한 [가용성](/system-design/serial-availability.md)과 [지연](/system-design/latency-budget.md).
- 유튜브 구성요소: 서버(인증, 검증, 일 분배), 데이터베이스(Video, User 메타데이터), 인코더(트랜스코딩), [Blob 저장소와 CDN](/system-design/cdn-and-blob-store.md).
- 유튜브 두 경로

| 경로 | 흐름 |
| --- | --- |
| 업로드 POST /videos | 사용자 → 로드 밸런서 → API 서버 → SQL DB(Video 저장), API 서버 → 인코더(비동기) → Blob Store(VideoFile). 사용자에게는 바로 202 + video_id |
| 시청 GET /videos/{id}/stream | 스트림 주소는 LB와 API 서버가 돌려주고, 영상은 사용자 → CDN → Blob Store(CDN에 없으면 원본) |

- 트랜스코딩을 비동기로 두는 이유: 몇 분 걸리는 인코딩을 응답이 기다리면 사용자가 붙잡힌다. 그래서 인코더는 직렬 가용성 곱에서 빠진다.
- 서버를 거쳐 인코더로 보내는 이유: 인증, 검증, 메타데이터 저장은 서버가 먼저 해야 하고, 인코더는 무거운 작업만 맡는 편이 낫다.
- 기준 구성 수치 (카드: LB 99.99%, API 서버 99.9%, SQL DB 99.9%, 인코더 99.9%(비동기), CDN 99.99%, Blob 99.99%)

| 항목 | 계산 | 값 |
| --- | --- | --- |
| 직렬 곱 (5항) | 0.9999³ × 0.999² | 99.7702%, 약 20.1시간/년 |
| 인코더까지 넣으면 (6항) | × 0.999 | 99.6704%, 약 28.9시간/년 |
| 업로드 경로 지연 | 60 + 0.3 + 0.3 (사용자 → 인코더) | 60.6ms |
| 시청 경로 지연 | 60 + 0.3 (사용자 → Blob) | 60.3ms |

- 두 경로 모두 첫 모바일 구간 60ms가 99% 이상을 차지한다.
- CDN이 죽으면 시청 경로가 막혀 재생을 눌러도 로딩만 돈다. 업로드와 메타데이터 조회는 된다.

# 면접 단골 질문

- Q: 유튜브의 업로드 경로와 시청 경로를 설명하세요.
  - 포인트: 위 두 경로. 업로드는 202로 즉시 응답, 인코더는 비동기. 시청은 CDN → Blob.
- Q: 트랜스코딩을 비동기로 둔 이유와 그 효과는?
  - 포인트: 응답 대기 방지. 직렬 곱 항 수가 6에서 5로 줄어 가용성이 99.6704%에서 99.7702%로.
- Q: CDN이 죽으면 사용자는 무엇을 보나요?
  - 포인트: 시청 불가(로딩). 업로드와 메타데이터는 정상.
- Q: HLD에서 무엇까지 정하나요?
  - 포인트: P0 요청이 끊김 없이 흐르는지. 비기능 숫자는 Deep Dive.

# 헷갈리는 점 / 함정

- 곱에 사용자 노드나 비동기 인코더를 넣는 실수, 99.9%를 0.99로 옮기는 실수(정답 0.999).
- 업로드 경로 지연을 SQL DB까지만 더하는 실수. 이 문항에서 업로드 경로는 사용자에서 인코더까지.
- 202는 인코딩 완료가 아니다.
- HLD에서 비기능 요구를 다 채우려 하면 단계가 섞인다.

# 관련 개념

- [설계에서의 API 정의](/system-design/system-design-api.md)
- [빌딩 블록과 블록 고르는 순서](/system-design/building-blocks.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [직렬 가용성 곱](/system-design/serial-availability.md)
- [지연 예산](/system-design/latency-budget.md)
- [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [사례: 유튜브 설계](/system-design/case-youtube.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 8단계 "High-Level Design(HLD)" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=393 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/08-high-level-design.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
