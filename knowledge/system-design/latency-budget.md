---
type: CS Concept
title: 경로별 누적 지연과 지연 예산
description: 요청 경로의 연결마다 붙은 지연을 더해 누적 지연을 구하고, 어느 구간이 지연을 지배하는지와 외워 둘 지연 자릿수로 목표와 비교하는 방법.
tags: [system-design, latency, performance]
difficulty: medium
frequency: medium
course: techcourse-system-design-basics
course_step: "1-8"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

경로의 누적 지연은 요청이 거치는 연결마다의 지연을 더한 값이며(가용성은 곱하고 지연은 더한다), 이를 성능 목표(p99)와 비교해 어디를 줄여야 하는지 판단한다.

# 핵심 개념

- 경로를 나눠 더한다. 유튜브: 업로드는 사용자 → 인코더, 시청은 사용자 → Blob Store.
- 연결 지연 등급 예(설계 캔버스 기준): 사용자 첫 연결 모바일 LTE 60ms, 같은 리전 0.3ms, SQL DB(로컬 SSD) 0.02ms.

| 경로 | 계산 | 값 |
| --- | --- | --- |
| 업로드 | 60 + 0.3 + 0.3 | 60.6ms |
| 시청 | 60 + 0.3 | 60.3ms |

- 첫 모바일 구간이 99% 이상을 차지한다. 서버 안쪽을 0으로 줄여도 60ms 아래로 못 내려간다. 그래서 사용자 가까이 가는 [CDN](/system-design/cdn-and-blob-store.md)이 성능 장치가 된다.
- 동기 원격 호출 하나를 추가하면 그 지연만큼 사용자가 더 기다린다. 비동기로 끊으면 응답 경로에서 빠진다.
- 외워 둘 지연 자릿수 ([봉투 뒷면 계산](/system-design/back-of-the-envelope.md))

| 동작 | 시간 |
| --- | --- |
| L1 / L2 / L3 캐시 참조 | 0.9 / 2.8 / 12.9 ns |
| 메인 메모리 참조 | 100 ns |
| 1KB 압축 | 3 µs |
| 메모리 1MB 순차 읽기 | 9 µs |
| SSD 1MB 순차 읽기 | 200 µs |
| 같은 데이터센터 왕복 | 500 µs |
| 디스크 1MB 순차 읽기 / 탐색 | 2 ms / 4 ms |
| SF ⇄ NYC 왕복 | 71 ms |

- 단위는 1,000배씩(ns → µs → ms). L1과 대륙 횡단은 약 8자릿수 차이.
- 지연 목표는 평균이 아니라 p99로 비교한다. 대기열 때문에 이용률이 높으면 지연이 배수로 커진다 → [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md).

# 면접 단골 질문

- Q: 유튜브 두 경로의 누적 지연을 계산하고, 무엇이 지배하는지 말하세요.
  - 포인트: 60.6ms, 60.3ms. 첫 모바일 구간 60ms가 99% 이상.
- Q: 가용성과 지연은 경로에서 각각 어떻게 합치나요?
  - 포인트: 가용성은 곱, 지연은 합.
- Q: 메모리, SSD, 네트워크 왕복 지연의 자릿수 차이를 말해 보세요.
  - 포인트: 100ns, 200µs(1MB), 500µs(DC 왕복), 수십 ms(대륙).

# 헷갈리는 점 / 함정

- 업로드 경로를 SQL DB까지만 더하는 실수.
- 서버 안쪽 최적화만으로는 사용자 체감 지연이 크게 안 준다. 네트워크 첫 구간을 봐야 한다.
- 비동기 구간 지연은 응답 지연에는 없지만 작업 완료 시간에는 들어간다.

# 관련 개념

- [High-Level Design](/system-design/high-level-design.md)
- [사례 - 유튜브 설계](/system-design/case-youtube.md)
- [원격 호출의 실패와 재시도](/system-design/remote-call-failures.md)
- [직렬 가용성 곱](/system-design/serial-availability.md)
- [봉투 뒷면 계산](/system-design/back-of-the-envelope.md)
- [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 8단계 "High-Level Design(HLD)" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=393 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/08-high-level-design.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 12단계 "(선택) Back-of-the-Envelope Calculations" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=394 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/12-optional-back-of-the-envelope.md)
[3] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
