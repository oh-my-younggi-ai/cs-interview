---
type: CS Concept
title: 설계 평가와 단일 장애점
description: 기능 요구사항은 HLD와, 비기능 요구사항은 Deep Dive의 장치와 숫자로 대조하고, 단일 장애점을 2중화하며 남은 한계와 트레이드오프를 밝히는 마지막 단계.
tags: [system-design, evaluation, spof, trade-off]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "1-10"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

설계 평가는 처음 적은 요구사항을 다시 꺼내 완성된 설계가 정말 채우는지 숫자로 대조하고, 모자란 곳은 고치거나 남은 한계로 적으며, 결정마다 무엇을 포기했는지 설명하는 Deep Dive의 마지막 순서다.

# 핵심 개념

- 대조는 두 번
  - 기능 요구사항 ↔ HLD 경로: 업로드(LB, API, SQL DB, 인코더 → Blob), 스트리밍(CDN, Blob), 검색(검색 색인), 썸네일(인코더 생성, 참조는 Bigtable, 이미지는 Blob). 좋아요, 댓글은 API만 있고 저장 구조가 없으니 남은 한계.
  - 비기능 요구사항 ↔ Deep Dive 장치 + 숫자

| 비기능 | 장치 | 숫자 확인 |
| --- | --- | --- |
| 성능 (첫 화면 p99 2초) | CDN, 코로케이션, 분산 캐시 | 시청 경로 누적 지연 약 60ms |
| 확장성 (피크 6,000 QPS) | 웹, 앱 서버 수평 확장, 저장소 분리 | 앱 서버 3대 이용률 50% (70% 이하) |
| 가용성 (시청 99.99%) | LB 뒤 증설 가능 구조, 2중화 | 99.3518% → 2중화 후 99.9594%, 아직 미달 |
| 신뢰성 | 업로드 저장소, Blob | 복제 벌 수 미정 → 남은 한계 |

- **단일 장애점(SPOF)**: 하나만 멈춰도 서비스가 멈추는 곳. 같은 카드를 두 대 두면 가용성은 1 − (1 − a)². 가장 약한 카드부터, 목표에 닿으면 멈춘다. → [직렬 가용성 곱](/system-design/serial-availability.md)
- 로드 밸런서도 SPOF. 두 대를 두고 한 대가 죽으면 다른 한 대가 같은 주소를 넘겨받는다. 리전 장애는 DNS 기반 글로벌 로드 밸런서가 살아 있는 리전 주소만 알려 준다.
- 유튜브 트레이드오프

| 결정 | 고른 것 | 잃는 것 |
| --- | --- | --- |
| 일관성 | 피드는 최종, 사용자 데이터는 강한 일관성 | 새 업로드가 늦게 보임 |
| 캐시 | 분산 캐시, 정적 콘텐츠 Memcached, 롱테일은 LRU | 무효화와 운영 복잡 |
| 저장소 | 사용자/메타는 MySQL, 썸네일 참조 Bigtable, 파일 Blob | 저장소별 확장, 백업, 장애 대응 따로 |
| 2중화 | 약한 카드부터 두 대 | 비용, 두 벌 값 맞추기 |
| CDN | 소규모 지역 퍼블릭, 커지면 프라이빗 | 퍼블릭은 비싸지고 프라이빗은 운영 부담 |
| 중복 영상 | LSH, 블록 매칭, ML로 걸러 냄 | 연산 비용, 오탐 |

  - 중복 영상: 1분 500시간 중 50시간이 중복이면 1분 6MB 기준으로 1년 약 9.5PB 낭비.
- 남은 한계 예: 가용성 목표 미달, 복제 수 미정, SQL 쓰기 한계 시 샤딩 필요, CDN 대장애 시 원본 보호 장치 없음, 검색 반영 지연, 좋아요/댓글 저장 구조 없음.
- 고르지 않은 대안과 재검토 조건을 쓴다(예: 프라이빗 CDN, 퍼블릭 비용이 자체 운영보다 커지는 지역이 생기면).
- 새 문제(인스타그램 피드, 알림 발송)에도 같은 순서를 적용하되 유튜브 답을 옮기면 미달이다.

# 면접 단골 질문

- Q: 설계가 요구사항을 채우는지 어떻게 확인하나요?
  - 포인트: 기능은 HLD 경로, 비기능은 Deep Dive 장치와 숫자로 대조. 장치 이름만 있고 숫자 없으면 미완.
- Q: SPOF란 무엇이고 어떻게 없애나요? 전부 2중화하나요?
  - 포인트: 정의, 1 − (1 − a)², 가장 약한 카드부터, 비용 때문에 목표 도달 시 멈춤. LB도 2중화.
- Q: 리전 하나가 통째로 멈추면?
  - 포인트: 글로벌 로드 밸런서(DNS)가 다른 리전으로.
- Q: 남은 한계가 하나도 없다면?
  - 포인트: 다시 살펴볼 신호. 한계를 숨기지 않는 것이 평가 포인트.
- Q: 하루 2,000만 건 알림, 저녁 6시 한 시간에 40%가 몰린다면 초당 몇 건?
  - 포인트: 800만 ÷ 3,600 ≈ 초당 2,200건. 큐로 평탄화, 외부 발송사 속도 제한, 요청 키로 중복 방지.

# 헷갈리는 점 / 함정

- 2중화 계산은 독립 실패 가정. 같은 AZ, 같은 배포 파이프라인이면 깨진다 → [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md).
- 범위 밖 기능은 대조표에 넣지 않는다.
- 트레이드오프는 "잃는 것"을 숫자나 조건으로 말해야 한다.

# 관련 개념

- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [기능 요구사항과 범위 밖](/system-design/functional-requirements.md)
- [직렬 가용성 곱](/system-design/serial-availability.md)
- [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)
- [Redis와 Memcached 비교](/database/redis-vs-memcached.md)
- [사례: 유튜브 설계](/system-design/case-youtube.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 10단계 "설계 평가" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=395 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/10-design-evaluation.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
