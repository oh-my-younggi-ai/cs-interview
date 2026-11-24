---
type: CS Concept
title: 사례 - 유튜브 설계
description: 영상 업로드와 스트리밍을 P0으로 요구사항부터 HLD, Deep Dive, 설계 평가까지 1주차 설계 절차를 그대로 적용한 사례 요약.
tags: [system-design, case-study, youtube, video-streaming]
difficulty: hard
frequency: high
course: techcourse-system-design-basics
course_step: "1-13"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

유튜브 설계는 영상을 올리면 여러 화질로 바꿔 저장하고 전 세계에서 끊김 없이 보게 하는 서비스를, 업로드 비동기 인코딩과 CDN 기반 시청 경로를 뼈대로 설계한 1주차 기준 사례다.

# 핵심 개념

- [요구사항](/system-design/functional-requirements.md): 여섯 기능(스트리밍, 업로드, 제목 검색, 좋아요/싫어요, 댓글, 썸네일), P0은 스트리밍과 업로드. 범위 밖: 구독/알림, 라이브, 광고 등.
- [비기능](/system-design/non-functional-requirements.md): 시청 99.99%, 업로드 99.9%, DAU 5억, 1분 500시간 업로드, 첫 화면 p99 2초, 버퍼링 1% 이하, 202 받은 영상은 유실 없음. 피드는 PA/EL, 계정은 PC/EC.
- [Core Entities](/system-design/core-entities.md): User, Video(처리 상태), VideoFile, Thumbnail, Comment, Reaction.
- [API](/system-design/system-design-api.md): POST /videos(202), GET /videos/{id}/stream, GET /videos/search, GET /videos/{id}/thumbnails, PUT /videos/{id}/reaction(멱등), POST /videos/{id}/comments(201).
- [HLD](/system-design/high-level-design.md) (7노드): 업로드 사용자 → LB → API 서버 → SQL DB, API 서버 ⇢ 인코더(비동기) → Blob. 시청 사용자 → CDN → Blob. 직렬 곱 5항 99.7702%(약 20.1시간/년), 지연 업로드 60.6ms, 시청 60.3ms.
- [Deep Dive](/system-design/deep-dive-and-bottlenecks.md) (13노드 기준 구성): 사용자 → LB → 웹 서버 → 앱 서버 → {분산 캐시, 사용자 DB, 메타데이터 DB, 썸네일 참조(Bigtable), 업로드 저장소, 검색 엔진, 인코더}, 인코더 → 영상·썸네일 파일(Blob), 사용자 → CDN → Blob.
  - 고른 두 곳: 데이터베이스 구조(확장성, 신뢰성), 썸네일(성능).
  - 저장소는 접근 패턴으로 분리. 인기도별 CDN, 코로케이션, 원본 배치. 검색은 JSON 문서 색인.
  - 병목 예: 앱 서버, 피크 6,000 QPS, 용량 4,000 → 3대(이용률 50%). 처방 분산 캐시(대가: 무효화, 잠깐 다른 값).
  - 직렬 곱 11항 0.9999⁵ × 0.999⁶ = 99.3518%(약 56.8시간/년).
- [설계 평가](/system-design/design-evaluation.md)

| 구성 | 곱 | 다운타임/년 |
| --- | --- | --- |
| 2중화 전 | 99.3518% | 약 56.8시간 |
| 99.9% 6장 2중화 | 99.9494% | 약 4.4시간 |
| + LB 2중화 | 99.9594% | 약 3.6시간 (시청 99.99% 미달) |
| 나머지 99.99% 4장까지 | 99.9994% | 약 3분 (비용 두 배) |

  - 시청 경로만(CDN, Blob) 보면 99.98%, 이 둘만 2중화해도 목표 초과.
  - 남은 한계: 가용성 미달, 복제 수 미정, SQL 쓰기 한계, CDN 장애 시 원본 보호 없음, 검색 반영 지연, 좋아요/댓글 저장 구조 없음.
  - 트레이드오프: 일관성(피드 최종), 캐시(Memcached, LRU), 저장소 분리, 2중화 비용, 퍼블릭/프라이빗 CDN, 중복 영상 필터(1년 약 9.5PB 절약 가능).
- [자원 추정](/system-design/capacity-estimation.md): 하루 약 259TB(압축본만), 시청 대역폭 약 144Tbps, [서버 대수](/system-design/back-of-the-envelope.md)는 피크 가정에 따라 약 8,000대(최악) 또는 수십 대 미만.

# 면접 단골 질문

- Q: 유튜브를 설계해 보세요. (전체 흐름)
  - 포인트: 범위 좁히기(P0) → 숫자 비기능 → 엔티티 → API(202, PUT) → HLD 두 경로 → Deep Dive 두 곳 → 평가와 한계.
- Q: 업로드 직후 영상이 바로 안 보이는 이유는?
  - 포인트: 202는 저장 완료, 인코딩 완료는 Video 처리 상태로. 비동기 인코더.
- Q: 인기 영상에 시청이 몰리면?
  - 포인트: CDN 캐싱, 인기도별 배치, CDN 장애 시 원본 보호 한계.
- Q: 가용성 99.99%를 맞추려면 무엇을 2중화해야 하나요?
  - 포인트: 위 표, 경로별 계산, 비용.

# 헷갈리는 점 / 함정

- 새 문제(인스타그램 피드, 알림 발송)에 유튜브 답을 그대로 옮기면 미달이다. 요구사항과 범위 밖부터 다시 쓴다.
- 인코더와 사용자 노드는 곱에서 뺀다.
- 카드가 늘면 가용성은 내려간다. 얻은 것을 함께 말한다.

# 관련 개념

- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [기능 요구사항](/system-design/functional-requirements.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [Core Entities](/system-design/core-entities.md)
- [설계에서의 API 정의](/system-design/system-design-api.md)
- [High-Level Design](/system-design/high-level-design.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [설계 평가](/system-design/design-evaluation.md)
- [직렬 가용성 곱](/system-design/serial-availability.md)
- [경로별 누적 지연](/system-design/latency-budget.md)
- [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)
- [자원 추정](/system-design/capacity-estimation.md)
- [봉투 뒷면 계산](/system-design/back-of-the-envelope.md)
- [빌딩 블록](/system-design/building-blocks.md)
- [일관성 모델](/system-design/consistency-models.md)
- [시스템 디자인 기초 4주 학습 경로](/system-design/learning-path-techcourse.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 4단계 "기능 요구사항" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=389 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/04-functional-requirements.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 8단계 "High-Level Design(HLD)" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=393 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/08-high-level-design.md)
[3] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 9단계 "Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=396 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/09-deep-dive.md)
[4] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 10단계 "설계 평가" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=395 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/10-design-evaluation.md)
[5] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
