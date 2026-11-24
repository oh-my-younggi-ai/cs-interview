---
type: CS Concept
title: 빌딩 블록과 블록 고르는 순서
description: 어느 시스템에나 되풀이해 나오는 공통 구성요소를 요구사항에서 출발해 고르고, 블록마다 보장하지 않는 것까지 적는 설계 방법.
tags: [system-design, building-blocks, design-method]
difficulty: easy
frequency: high
course: techcourse-system-design-basics
course_step: "2-1"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

빌딩 블록은 로드 밸런서, 데이터베이스, 캐시처럼 어떤 시스템을 설계해도 반복해서 등장하는 공통 부품이며, 요구사항 하나에서 출발해 필요한 블록만 고르고 그 블록이 보장하지 않는 것까지 말할 수 있어야 한다.

# 핵심 개념

- **상향식(bottom-up) 접근**: 공통 부품(블록)을 먼저 익히고, 그 블록을 조합해 서비스를 설계한다.
- **16개 블록** (의존 관계 순서, 아래로 갈수록 다른 블록에 기댄다)

| 블록 | 하는 일 |
| --- | --- |
| DNS | 도메인 이름을 그 순간 접속할 서버 주소로 바꾼다 |
| 로드 밸런서 | 요청을 여러 서버에 나누고 죽은 서버는 뺀다 |
| 데이터베이스 | 저장, 조회, 수정, 삭제. 복제와 파티셔닝을 다룬다 (SQL, 문서, Wide Column, 그래프) |
| 키-값 저장소 | 키 하나로 값 하나를 빠르게 찾는다 (세션 등) |
| CDN | 이미지, 영상을 사용자 가까운 엣지 서버에 미리 둔다 |
| 시퀀서 | 겹치지 않고 대략 시간순인 ID를 발급한다 |
| 서비스 모니터링 | 지표를 모아 문제가 커지기 전에 알아차린다 |
| 분산 캐시 | 자주 읽는 데이터를 앞에 두어 원본 저장소를 보호한다 |
| 분산 메시지 큐 | 할 일을 줄 세우고 받는 쪽이 제 속도로 처리한다. 보내는 쪽은 기다리지 않는다 |
| Pub/Sub | 사실 하나를 구독한 여러 곳에 한꺼번에 전한다 |
| Rate Limiter | 한도를 넘는 요청을 빠르게 거절해 뒤쪽을 지킨다 |
| Blob 저장소 | 크고 바뀌지 않는 파일을 통째로 담는다 |
| 분산 검색 | 수집, 색인, 검색으로 문서를 단어로 찾는다 |
| 분산 로깅 | 흩어진 로그를 요청 id 같은 키로 이어 본다 |
| 분산 태스크 스케줄러 | 정해진 시각의 작업을 여러 서버 중 한 번만 실행한다 |
| 샤디드 카운터 | 한 값에 몰리는 쓰기를 여러 조각으로 나눠 경합을 줄인다 |

- **요청 하나가 지나는 순서**: DNS → Rate Limiter → 로드 밸런서 → API 서버 → (응답에 필요한) 캐시와 저장소 / (기다리지 않아도 되는 일) 메시지 큐, Pub/Sub. 모니터링과 로깅은 모든 구성요소 곁에서 숫자와 기록을 모은다.
- **블록 + 서비스 고유 부품**: 유튜브의 서버(서비스 로직)와 인코더(영상 서비스라서 필요)는 16개 블록에 없다. 설계는 공통 블록에 고유 부품을 더해 완성된다.
- **블록을 고르는 4단계**
  1. 기능 요구사항 하나를 고른다 (예: 영상 스트리밍).
  2. 그 기능에 걸린 비기능 요구사항을 확인한다 (지연이 작아야 한다).
  3. 그 요구사항을 채우는 블록을 고른다 (CDN).
  4. 그 블록이 보장하지 않는 것을 적는다 (원본 서버가 죽으면 새 콘텐츠를 채우지 못한다).
- 16개를 다 쓸 필요는 없다. 쓰지 않은 블록의 이유를 말할 수 있어야 고른 블록의 이유도 설득력이 생긴다.

# 면접 단골 질문

- Q: 영상 서비스의 P0(업로드, 스트리밍)에 필요한 블록을 고르고, 각 블록이 보장하지 않는 것을 말해 보세요.
  - 포인트: CDN(원본이 죽으면 캐시에 없는 영상은 못 내보냄), Blob 저장소(조건 조회 불가, 메타데이터는 따로), 데이터베이스(쓰기가 늘면 한 대로 못 버텨 나눠야 함), 로드 밸런서(한 대면 단일 장애점), 메시지 큐(최소 한 번 전달이면 같은 일이 두 번 올 수 있음).
- Q: 이 설계에서 쓰지 않은 블록과 그 이유는?
  - 포인트: P0 기능에 비춘 이유. 예: 샤디드 카운터(값 하나에 쓰기가 몰리는 기능이 P0에 없음), Pub/Sub(구독 알림은 범위 밖), 태스크 스케줄러(정해진 시각의 작업 없음). "필요 없어 보인다"는 이유가 아니다.
- Q: 블록 하나가 죽으면 어떤 기능이 멈추나요?
  - 포인트: 블록과 기능의 의존 관계를 경로로 설명.

# 헷갈리는 점 / 함정

- **이름 대기(design by name-dropping)**: 맥락과 대안 없이 기술 이름만 나열하는 설계. 4단계 중 "보장하지 않는 것"을 건너뛰면 이렇게 된다.
- "많이들 쓴다"는 블록을 고른 이유가 되지 않는다. 어떤 요구사항을 푸는지로 설명한다.
- 보장하지 않는 것을 알아야 그 빈틈을 다른 블록으로 메울 수 있다.

# 관련 개념

- [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)
- [사례 - 유튜브 설계](/system-design/case-youtube.md)
- [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md)
- [High-Level Design](/system-design/high-level-design.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)
- [샤디드 카운터](/system-design/sharded-counter.md)
- [메시지 큐 전달 보장](/system-design/message-queue-delivery.md)
- [분산 태스크 스케줄러](/system-design/distributed-task-scheduler.md)
- [재고 관리 사례](/system-design/case-inventory-reservation.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 1단계 "빌딩 블록" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=392 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/01-building-blocks.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 2주차 7단계 "2주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=515 (원문 로컬 보관: sources/techcourse/system-design-basics/week-2/07-week-2-answers.md)
