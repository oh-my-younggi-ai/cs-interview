---
type: CS Concept
title: 설계에서의 API 정의
description: 기능 요구사항마다 호출과 입출력, 그리고 응답이 무엇이 끝났다는 뜻인지(예: 202)를 정하고 요청자는 인증 정보에서 확인하는 단계.
tags: [system-design, api, idempotency]
difficulty: easy
frequency: high
course: techcourse-system-design-basics
course_step: "1-7"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

설계의 API 단계는 기능 요구사항을 하나씩 보며 필요한 호출, 입출력, 그리고 "응답이 무엇이 끝났다는 뜻인지"를 정하는 일이다.

# 핵심 개념

- 기능 하나에서 API가 여럿 나올 수 있고, 설계 중 빠진 API가 보이면 돌아와 채운다.
- 요청자는 본문으로 받지 않고 인증된 [세션](/web/session.md)이나 [토큰](/web/token.md)에서 확인한다. 본문의 user id를 믿으면 다른 사람 이름으로 댓글을 달거나 영상을 올릴 수 있다.
- 유튜브 API

| 기능 | API | 응답의 의미 |
| --- | --- | --- |
| 업로드 | POST /videos (파일, 메타데이터) | 202 + video_id. 파일 저장 완료, 인코딩 완료는 아님 |
| 스트리밍 | GET /videos/{id}/stream | 기기와 대역폭에 맞는 해상도의 스트림 주소 |
| 검색 | GET /videos/search | 제목이 맞는 영상 목록 |
| 썸네일 | GET /videos/{id}/thumbnails | 썸네일 여러 장 |
| 좋아요/싫어요 | PUT /videos/{id}/reaction (like/dislike) | 바뀐 반응. 두 번 보내도 결과 같음 |
| 댓글 | POST /videos/{id}/comments (내용, 답글이면 부모 id) | 201 + comment_id |

- **202 Accepted**: 인코딩은 몇 분 걸리므로 기다리지 않고 바로 응답한다. 완료 여부는 Video의 처리 상태로 확인한다. [HLD](/system-design/high-level-design.md)에서 인코더를 비동기로 두는 근거.
- **PUT과 멱등성**: 모바일에서는 요청은 닿았는데 응답만 사라지는 일이 흔해 앱이 재전송한다. "좋아요 +1"(POST)은 재전송마다 숫자가 오르지만, "내 반응을 like로"(PUT)는 몇 번 보내도 같다. 여러 번 보내도 한 번과 결과가 같은 성질이 [멱등성](/database/idempotency.md).
- API마다 성격(업로드는 무겁고, 스트리밍은 읽기 압도적, 좋아요는 동시 쓰기, 댓글은 읽기 위주)이 HLD에서 구성요소를 고르는 근거가 된다.

# 면접 단골 질문

- Q: 업로드 API가 202를 돌려주는 의미는?
  - 포인트: 파일을 받아 저장했다는 뜻, 인코딩 완료는 아님. 기다리면 사용자가 몇 분 붙잡힘. 상태 조회로 완료 확인.
- Q: 요청한 사용자는 어디서 확인하나요?
  - 포인트: 세션/토큰. 본문 user id는 위조 가능.
- Q: 좋아요를 POST가 아니라 PUT으로 설계한 이유는?
  - 포인트: 응답 유실 후 재시도 시 중복 증가 방지, 멱등성.

# 헷갈리는 점 / 함정

- 어느 기능에도 속하지 않는 API가 있다면 범위 밖 기능을 설계하고 있는 것이다.
- 응답 코드를 적을 때 "무엇이 끝났는지"를 말하지 못하면 미완성이다.
- PUT 자체가 멱등성을 보장하는 것은 아니다. "상태를 설정"하는 의미로 설계했기 때문에 멱등하다.

# 관련 개념

- [Core Entities](/system-design/core-entities.md)
- [사례 - 온라인 쇼핑몰 재고 관리](/system-design/case-inventory-reservation.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [사례 - 유튜브 설계](/system-design/case-youtube.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [High-Level Design](/system-design/high-level-design.md)
- [멱등성 키와 중복 요청 방지](/database/idempotency.md)
- [원격 호출의 실패](/system-design/remote-call-failures.md)
- [REST](/web/rest.md)
- [HTTP](/web/http.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 7단계 "API" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=501 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/07-api.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
