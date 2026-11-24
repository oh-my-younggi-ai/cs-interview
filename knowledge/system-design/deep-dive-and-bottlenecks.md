---
type: CS Concept
title: Deep Dive와 병목 계산
description: 비기능 요구사항 중 중요한 두 곳을 골라 단순한 안, 한계, 개선안, 대가를 설명하고 이용률과 대기열 지연 배수(M/M/1)로 병목을 숫자로 보이는 단계.
tags: [system-design, deep-dive, bottleneck, queueing]
difficulty: hard
frequency: high
course: techcourse-system-design-basics
course_step: "1-9"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

Deep Dive는 HLD로 기능이 돌아간 뒤 비기능 요구사항 중 중요한 두 곳을 골라 "단순한 안 → 한계 → 개선안 → 개선의 대가 → 목표 재확인" 순서로 깊게 파는 단계이며, 병목은 이용률과 대기열 지연 배수 같은 숫자로 보인다.

# 핵심 개념

- 후보는 비기능 요구에서 나와야 한다. 유튜브 후보: 구성요소 통합(성능), 썸네일(성능), 데이터베이스 구조(확장성, 신뢰성).
- Deep Dive에서 더하는 구성요소와 이유

| 구성요소 | 역할 | 이유 |
| --- | --- | --- |
| 로드 밸런서 + 웹 서버 + 애플리케이션 서버 | 요청 분배, 클라이언트 처리와 비즈니스 로직 분리 | 확장성, 가용성 |
| 분산 캐시 | 자주 쓰는 객체를 메모리에 | 성능 |
| 사용자 DB / 메타데이터 DB 분리 | 서로 다른 클러스터 | 각자 확장 |
| Bigtable (Wide Column) | 썸네일 참조를 높은 처리량으로 | 성능 |
| 업로드 저장소 (Blob) | 인코딩 전 원본 보관 | 신뢰성 |
| [CDN, 코로케이션](/system-design/cdn-and-blob-store.md) | 인기 콘텐츠를 가까이 | 성능 |
| 검색 엔진 | 제목, 채널, 설명을 JSON 문서로 색인 | 메타데이터 저장소를 뒤지지 않음 |

- 캐싱 분담: 웹 서버는 자주 요청되는 **페이지**, 애플리케이션 서버는 자주 요청되는 **객체**.
- 저장소를 나누는 이유는 접근 패턴이 달라서다.

| 데이터 | 접근 패턴 | 저장소 |
| --- | --- | --- |
| 사용자 | 정확, 소량 | 관계형 (강한 일관성) |
| 영상 메타데이터 | 읽기 압도적 | 관계형 또는 NoSQL |
| 썸네일 참조 | 영상당 여러 장, 키 조회 | 키-값(Bigtable) |
| 영상 파일 | 크고 불변 | Blob |

  - 한 곳에 두면 큰 쓰기가 디스크와 네트워크를 차지해 로그인 같은 작은 읽기까지 느려지고, 각자 확장도 못 한다.
  - 같은 종류는 키로 나누는 [샤딩](/database/partitioning-and-sharding.md). 샤드 키는 가장 잦은 조회가 한 샤드에서 끝나게 고른다(영상 id로 나누면 업로더별 목록은 전 샤드 조회).
- 병목 계산
  - 이용률 = 피크 QPS ÷ (처리 용량 × 대수)
  - 대기열 지연 배수 = 1 ÷ (1 − 이용률) (M/M/1 어림). 50%면 2배, 75%면 4배, 90%면 10배. 비선형이라 보통 이용률 70% 이하로 대수를 정한다.
  - 예: 피크 6,000 QPS, 용량 4,000. 2대 75%(4배), 3대 50%(2배). 6,000 ÷ (4,000 × 0.7) ≈ 2.1 → 3대.
  - 병목 근거가 되는 값: 동기 처리 이용률, 대기열 지연 배수, 캐시 뒤 도달 QPS. 노드 개수는 근거가 아니다.
- 처방에는 대가가 따른다. 메타데이터 분산 캐시 → 무효화 관리, DB와 잠깐 다른 값.
- 카드가 5장에서 11장으로 늘어 [직렬 가용성 곱](/system-design/serial-availability.md)은 99.7702% → 99.3518%(약 56.8시간/년)로 낮아진다. 대신 각자 확장과 읽기 지연 감소를 얻는다. 목표 미달은 숨기지 말고 [설계 평가](/system-design/design-evaluation.md)의 남은 한계로.

# 면접 단골 질문

- Q: 사용자 데이터와 영상 메타데이터를 한 저장소에 두지 않는 이유는?
  - 포인트: 접근 패턴이 달라 서로를 망가뜨리고 따로 확장할 수 없다. 저장 비용 절반, "MySQL이 항상 느리다", 법적 요건은 오답.
- Q: 썸네일 메타데이터를 Bigtable 같은 키-값 저장소에 두는 이유는?
  - 포인트: 영상당 여러 장, 작은 객체를 높은 처리량으로 키 조회. 용량이 커서, 조인, 트랜잭션은 오답.
- Q: 웹 서버와 애플리케이션 서버는 각각 무엇을 캐싱하나요?
  - 포인트: 웹 서버는 페이지, 앱 서버는 객체(반대로 말하면 오답).
- Q: 이용률 80%인 서버의 대기 지연은? 70% 아래로 맞추려면 몇 대?
  - 포인트: 1/(1−0.8)=5배. 대수 = 피크 ÷ (용량 × 0.7) 올림.
- Q: 병목이라고 주장할 근거 값은?
  - 포인트: 이용률, 대기열 지연 배수, 캐시 뒤 도달 QPS.

# 헷갈리는 점 / 함정

- "다들 그렇게 한다"는 저장소 분리의 근거가 아니다. 접근 패턴으로 설명해야 한다.
- 장치만 늘어놓고 대가를 말하지 않으면 실패(흔한 실패 4번).
- 이용률과 지연은 선형 관계가 아니다.
- 카드를 더하면 가용성이 내려간다는 점을 함께 말한다.

# 관련 개념

- [High-Level Design](/system-design/high-level-design.md)
- [봉투 뒷면 계산 (Back-of-the-Envelope)](/system-design/back-of-the-envelope.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [경로별 누적 지연과 지연 예산](/system-design/latency-budget.md)
- [설계 평가](/system-design/design-evaluation.md)
- [직렬 가용성 곱](/system-design/serial-availability.md)
- [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)
- [자원 추정](/system-design/capacity-estimation.md)
- [파티셔닝, 샤딩과 확장](/database/partitioning-and-sharding.md)
- [RDBMS와 NoSQL 선택](/database/rdbms-vs-nosql.md)
- [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md)
- [Elasticsearch와 역색인](/database/elasticsearch.md)
- [사례: 유튜브 설계](/system-design/case-youtube.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 9단계 "Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=396 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/09-deep-dive.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
