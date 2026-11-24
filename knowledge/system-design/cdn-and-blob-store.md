---
type: CS Concept
title: CDN과 Blob 저장소
description: 큰 파일을 통째로 담는 Blob 저장소와 인기 콘텐츠를 사용자 가까이 캐싱하는 CDN, 인기도에 따른 CDN·코로케이션·원본 배치와 퍼블릭/프라이빗 CDN 선택.
tags: [system-design, cdn, blob-storage, caching]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "1-9"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

Blob 저장소는 영상처럼 크고 한 번 쓰면 바뀌지 않는 파일을 통째로 저장하는 곳(예: Amazon S3)이고, CDN은 세계 곳곳에 둔 캐시 서버 묶음으로 사용자와 가까운 곳에서 콘텐츠를 내보낸다.

# 핵심 개념

- 유튜브 시청 경로: 사용자 → CDN → (없으면) Blob Store. 많이 보는 영상은 미리 Blob에서 CDN으로 옮겨 캐싱한다.
- 조회는 고르게 퍼지지 않는다(롱테일). 인기도에 따라 배치한다.

| 인기도 | 위치 |
| --- | --- |
| 인기 영상 | CDN (사용자와 가장 가까움) |
| 중간 | 코로케이션 서버 (통신사, 지역 데이터센터에 빌린 자리) |
| 거의 안 봄 | 원본 데이터센터 |

  - 전부 CDN에 올리면 비용 감당 불가, 하나도 안 올리면 모든 시청이 데이터센터로 몰린다.
- 퍼블릭 vs 프라이빗 CDN: 트래픽 적은 지역은 퍼블릭(구축 불필요, 갑작스러운 수요에 빠른 배치), 커지면 프라이빗. 퍼블릭은 트래픽이 커질수록 비싸고 프라이빗은 직접 구축, 운영해야 한다. 퍼블릭 비용이 자체 운영 비용보다 커지는 지역이 생기면 프라이빗을 재검토한다.
- Blob 저장소의 쓰임: 업로드 저장소(인코딩 전 원본 임시 보관, 신뢰성), 인코딩 결과(VideoFile), 썸네일 이미지 파일. 썸네일의 참조(메타데이터)는 Bigtable 같은 키-값 저장소에 둔다.
- 첫 모바일 구간이 지연의 대부분이라 CDN이 성능(첫 화면 p99) 장치다. 대신 CDN은 시청 경로의 직렬 곱에 들어가는 카드라 가용성 목표에 따라 2중화 대상이 된다.

# 면접 단골 질문

- Q: CDN이 죽으면 사용자 화면에는 무엇이 보이나요?
  - 포인트: 시청 경로 차단, 재생 시 로딩만. 업로드, 메타데이터 조회는 정상. 원본으로 몰리는 트래픽을 받아 줄 장치가 없다는 것이 남은 한계.
- Q: 모든 영상을 CDN에 올리지 않는 이유는?
  - 포인트: 롱테일, 비용. 인기도별 CDN/코로케이션/원본.
- Q: 영상 파일을 RDB가 아니라 Blob 저장소에 두는 이유는?
  - 포인트: 크고 불변, 통째 읽기. 한 저장소에 두면 큰 쓰기가 작은 사용자 데이터 읽기까지 느리게 만든다.
- Q: 퍼블릭 CDN과 프라이빗 CDN은 언제 쓰나요?
  - 포인트: 트래픽 규모와 비용 역전 조건.

# 헷갈리는 점 / 함정

- CDN은 캐시이므로 원본(Blob)이 따로 있어야 한다. 시청 경로 그림에서 CDN → Blob을 이어야 경로가 저장소까지 닿는다.
- 스트림 주소를 받는 짧은 요청은 LB와 API 서버를 지나지만, 영상 바이트 자체는 CDN에서 나온다.
- 썸네일 "이미지"는 Blob, 썸네일 "참조"는 키-값 저장소로 나뉜다.

# 관련 개념

- [High-Level Design](/system-design/high-level-design.md)
- [빌딩 블록과 블록 고르는 순서](/system-design/building-blocks.md)
- [설계 평가와 단일 장애점](/system-design/design-evaluation.md)
- [구조화 로그와 로그 파이프라인](/system-design/structured-logging.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [경로별 누적 지연](/system-design/latency-budget.md)
- [HTTP 캐시](/web/http-cache.md)
- [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md)
- [사례: 유튜브 설계](/system-design/case-youtube.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 8단계 "High-Level Design(HLD)" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=393 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/08-high-level-design.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 9단계 "Deep Dive" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=396 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/09-deep-dive.md)
[3] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 10단계 "설계 평가" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=395 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/10-design-evaluation.md)
