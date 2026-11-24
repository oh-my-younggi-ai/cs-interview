---
type: CS Concept
title: Core Entities
description: 시스템이 주고받거나 저장할 핵심 객체를 기능 요구사항의 명사에서 뽑아 이름과 한 줄 뜻만 정하는 단계.
tags: [system-design, data-modeling]
difficulty: easy
frequency: medium
course: techcourse-system-design-basics
course_step: "1-6"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

Core Entities는 시스템이 주고받거나 저장할 핵심 객체의 목록으로, 이름과 한 줄 설명만 적고 컬럼, 타입, 인덱스는 HLD에서 필요해질 때 채운다.

# 핵심 개념

- 건너뛰면 상자 사이로 무엇이 오가는지 설명하지 못하고, 스키마까지 다 정하려 들면 기능 그림을 그리기도 전에 시간이 다 간다.
- 객체 이름은 [기능 요구사항](/system-design/functional-requirements.md)의 명사에서 나온다. 범위 밖 기능 때문에만 생기는 객체는 적지 않는다(구독을 뺐다면 Subscription도 없다).
- 유튜브 예

| Entity | 뜻 |
| --- | --- |
| User | 영상을 올리고, 보고, 반응하고, 댓글을 다는 사람 |
| Video | 업로드된 영상 하나. 제목, 설명, 올린 사람, 처리 상태(업로드됨, 인코딩 중, 시청 가능) |
| VideoFile | 영상 하나를 해상도와 코덱별로 인코딩한 결과물. 시청 시 실제로 읽는 파일 |
| Thumbnail | 영상 하나에 여러 장 붙는 미리보기 이미지 |
| Comment | 댓글과 답글. 답글은 원래 댓글을 가리킨다 |
| Reaction | 좋아요/싫어요. 영상 하나에 사람마다 하나, 다시 눌러도 개수가 아니라 상태가 바뀐다 |

- 관계: Video 1개에 VideoFile, Thumbnail, Comment가 여러 개.
- Video와 VideoFile을 나누는 이유: 업로드가 끝나는 시점과 인코딩이 끝나 시청 가능해지는 시점이 다르다. Video의 처리 상태가 이를 표현한다.

# 면접 단골 질문

- Q: 유튜브의 Core Entities를 꼽고 한 줄씩 설명하세요.
  - 포인트: P0(스트리밍, 업로드)이면 User, Video, VideoFile, Thumbnail 정도. 범위 밖이라 뺀 객체 하나(Subscription)와 이유.
- Q: Video와 VideoFile을 왜 나눴나요?
  - 포인트: 업로드 완료와 인코딩 완료 시점이 다름. 해상도/코덱별 결과물이 여러 개.
- Q: 이 단계에서 컬럼까지 정하나요?
  - 포인트: 아니다. 이름과 뜻만. 컬럼과 인덱스는 HLD에서 필요할 때.

# 헷갈리는 점 / 함정

- Reaction은 "좋아요 수"가 아니라 사람마다 하나인 상태라서 중복 클릭이 숫자를 늘리지 않는다. [API](/system-design/system-design-api.md)에서 PUT으로 정하는 근거와 이어진다.
- 컬럼과 인덱스를 정하느라 API 단계로 넘어가지 못하면 실패다.

# 관련 개념

- [기능 요구사항](/system-design/functional-requirements.md)
- [사례 - 온라인 쇼핑몰 재고 관리](/system-design/case-inventory-reservation.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [설계에서의 API 정의](/system-design/system-design-api.md)
- [엔티티, 관계와 데이터 모델링](/database/data-modeling.md)
- [사례: 유튜브 설계](/system-design/case-youtube.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 6단계 "Core Entities" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=500 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/06-core-entities.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
