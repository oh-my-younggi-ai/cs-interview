---
type: CS Concept
title: 봉투 뒷면 계산 (Back-of-the-Envelope)
description: 기준 지연값, 처리량, CPU 시간 계산으로 서버 한 대의 RPS와 필요한 대수를 자릿수로 어림하고, 피크 가정이 결과를 얼마나 바꾸는지 보는 계산법.
tags: [system-design, capacity-estimation, botec, calculation]
difficulty: medium
frequency: high
course: techcourse-system-design-basics
course_step: "1-12"
timestamp: 2026-11-24T00:00:00Z
---

# 한 줄 정의

봉투 뒷면 계산(BOTEC)은 정밀한 모델 대신 기준값 몇 개와 나눗셈으로 서버 RPS, 서버 대수, 비용 같은 값의 자릿수를 빠르게 잡는 계산이다.

# 핵심 개념

- 기준 서버: Xeon 8488C 64코어, RAM 256GB, L3 112.5MB, 16TB.
- 외워 둘 지연은 [경로별 누적 지연](/system-design/latency-budget.md) 표 참고(메모리 100ns, SSD 1MB 200µs, DC 왕복 500µs, 대륙 71ms).
- 요청 종류: CPU 바운드(1KB 압축 3µs), 메모리 바운드(RAM 1MB 9µs, 약 3배), IO 바운드(SSD 1MB 200µs, 약 66배). 계산 시 X, 10X, 100X로 반올림.
- 외워 둘 처리량: MySQL 1,000 QPS, 키-값 저장소 10,000, 캐시 서버 100,000 ~ 1,000,000.
- 서버 한 대 RPS
  - 요청 CPU 시간 = 명령어 수 × CPI × 클럭 주기 = 3,500,000 × 1 ÷ 3.5GHz = 0.001초
  - 코어당 1,000 RPS × 64코어 = 64,000 RPS
  - 명령어 700만 개면 0.002초 → 코어당 500 → 32,000 RPS
- 피크 가정이 결과를 지배한다 (DAU 5억 × 20회 = 하루 100억 건)
  - 가정 A(전부 같은 1초): 100억 ÷ 64,000 ≈ 157,000대 → 비현실적. RPS 최적화(예: 100,000 RPS)나 가정 수정 필요.
  - 가정 B(파레토, 80%가 하루의 20% = 4.8시간): (0.8 × 100억 ÷ 17,280초) ÷ 64,000 ≈ 8대.
  - 유튜브 DAU 5억 × 30회 = 150억: 가정 A 약 23만 4천 대, 가정 B 초당 약 69만 4천 건 ÷ 64,000 ≈ 10.9 → 11대.
- 가정 B로 설계했다면 함께 갖출 것: 4.8시간 안에서 고르게 온다는 추가 가정, 가정이 깨지는지 보는 모니터링, 초과 부하 대비 로드 셰딩, 서킷 브레이커, 스로틀링.
- 비용: 대수 × 시간당 가격 × 730시간. m7i.16xlarge 1년 약정 $3.54816/h 가정 시 11대 ≈ 월 $28,492.

# 면접 단골 질문

- Q: 명령어 700만, CPI 1, 3.5GHz, 64코어 서버의 RPS는?
  - 포인트: 약 32,000.
- Q: DAU 5억을 1초 요청으로 보고 64,000 RPS 서버면 몇 대?
  - 포인트: 약 7,800대.
- Q: 157,000대와 8대, 같은 서비스에서 왜 이렇게 다른가요?
  - 포인트: 피크 부하 가정 차이. 계산 오류나 RPS 오차가 아님. 파레토가 "언제나" 서버를 줄이는 것도 아님.
- Q: 8대 결과를 운영에 쓰려면 무엇이 필요한가요?
  - 포인트: 균등 도착 가정, 모니터링, 로드 셰딩/서킷 브레이커/스로틀링. 100,000 RPS 최적화는 가정 A 이야기라 오답.
- Q: "MySQL이 초당 2,000 쿼리를 처리한다"는 말을 들으면 무엇을 되묻나요?
  - 포인트: 어떤 쿼리(읽기/쓰기, 인덱스), 하드웨어, 지연 조건 등 가정.

# 헷갈리는 점 / 함정

- 가정을 밝히지 않은 숫자는 믿으면 안 된다.
- 자릿수가 서비스 규모와 맞는지 점검한다.
- 명령어 수를 두 배로 잡으면 RPS는 절반이 된다(반비례).

# 관련 개념

- [자원 추정](/system-design/capacity-estimation.md)
- [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md)
- [사례 - 유튜브 설계](/system-design/case-youtube.md)
- [경로별 누적 지연](/system-design/latency-budget.md)
- [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md)
- [비기능 요구사항](/system-design/non-functional-requirements.md)

# Citations

[1] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 12단계 "(선택) Back-of-the-Envelope Calculations" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=394 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/12-optional-back-of-the-envelope.md)
[2] 우아한테크코스 LMS+ 미션 "시스템 디자인 기초" 1주차 13단계 "1주차 정답과 해설" - https://techcourse-lms-plus-web.woowahan.com/missions/45?step=514 (원문 로컬 보관: sources/techcourse/system-design-basics/week-1/13-week-1-answers.md)
