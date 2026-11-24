# 시스템 설계 (System Design)

학습 경로: [시스템 디자인 기초 4주 학습 경로](/system-design/learning-path-techcourse.md)

## 요구사항과 제약 조건 분석 (Requirements and Constraint Analysis)

* [기능 요구사항과 범위 밖](/system-design/functional-requirements.md) - 시스템이 무엇을 하는지를 사용자 행동과 응답 문장으로 적고, P0 기능과 일부러 뺀 범위 밖을 이유와 함께 정하는 설계 첫 단계. (freq: high)
* [비기능 요구사항](/system-design/non-functional-requirements.md) - 가용성, 확장성, 성능, 신뢰성을 숫자와 단위로 적고 일관성을 어디까지 양보할지(CAP, PACELC) 데이터마다 정하는 단계. (freq: high)

## 용량 산정 (Capacity Estimation)

* [자원 추정 (스토리지, 대역폭, 서버 대수)](/system-design/capacity-estimation.md) - 가정을 먼저 적고 스토리지, 대역폭, 서버 대수를 자릿수 수준으로 계산해 설계 선택의 근거로 쓰는 방법. (freq: high)
* [봉투 뒷면 계산 (Back-of-the-Envelope)](/system-design/back-of-the-envelope.md) - 기준 지연값, 처리량, CPU 시간 계산으로 서버 한 대의 RPS와 필요한 대수를 자릿수로 어림하고, 피크 가정이 결과를 얼마나 바꾸는지 보는 계산법. (freq: high)

## 성능과 지연 시간 예산 (Performance and Latency Budget)

* [경로별 누적 지연과 지연 예산](/system-design/latency-budget.md) - 요청 경로의 연결마다 붙은 지연을 더해 누적 지연을 구하고, 어느 구간이 지연을 지배하는지와 외워 둘 지연 자릿수로 목표와 비교하는 방법. (freq: medium)

## 설계 방법과 트레이드오프 분석 (Design Method and Trade-Off Analysis)

* [시스템 설계 절차와 흔한 실패](/system-design/design-process-and-common-failures.md) - 요구사항, Core Entities, API, HLD, Deep Dive 순으로 모호한 요청을 좁혀 가는 설계 절차와 그 순서를 놓쳤을 때 반복되는 실패 유형. (freq: high)
* [High-Level Design (HLD)](/system-design/high-level-design.md) - 시스템의 큰 구성요소와 그 사이 요청 흐름을 한 장에 그려 P0 기능의 요청이 사용자에서 저장소까지 끊기지 않고 흐르는지 확인하는 설계 단계. (freq: high)
* [Deep Dive와 병목 계산](/system-design/deep-dive-and-bottlenecks.md) - 비기능 요구사항 중 중요한 두 곳을 골라 단순한 안, 한계, 개선안, 대가를 설명하고 이용률과 대기열 지연 배수(M/M/1)로 병목을 숫자로 보이는 단계. (freq: high)
* [설계 평가와 단일 장애점](/system-design/design-evaluation.md) - 기능 요구사항은 HLD와, 비기능 요구사항은 Deep Dive의 장치와 숫자로 대조하고, 단일 장애점을 2중화하며 남은 한계와 트레이드오프를 밝히는 마지막 단계. (freq: high)
* [빌딩 블록과 블록 고르는 순서](/system-design/building-blocks.md) - 어느 시스템에나 되풀이해 나오는 공통 구성요소를 요구사항에서 출발해 고르고, 블록마다 보장하지 않는 것까지 적는 설계 방법. (freq: high)

## API와 인터페이스 설계 (API and Interface Design)

* [설계에서의 API 정의](/system-design/system-design-api.md) - 기능 요구사항마다 호출과 입출력, 그리고 응답이 무엇이 끝났다는 뜻인지(예: 202)를 정하고 요청자는 인증 정보에서 확인하는 단계. (freq: high)

## 데이터 모델링 (Data Modeling)

* [Core Entities](/system-design/core-entities.md) - 시스템이 주고받거나 저장할 핵심 객체를 기능 요구사항의 명사에서 뽑아 이름과 한 줄 뜻만 정하는 단계. (freq: medium)

## 저장 기술 선택 (Storage Technology Selection)

## 아키텍처와 서비스 분해 (Architecture and Service Decomposition)

## 확장성 (Scalability)

* [샤디드 카운터](/system-design/sharded-counter.md) - 쓰기가 몰리는 값 하나를 여러 조각(키)으로 나눠 경합을 흩어 처리량을 높이되, 바닥 무렵 남은 수량이 매진으로 보일 수 있는 구조. (freq: medium)

## 로드 밸런싱과 트래픽 관리 (Load Balancing and Traffic Management)

## 캐싱과 콘텐츠 전송 (Caching and Content Delivery)

* [CDN과 Blob 저장소](/system-design/cdn-and-blob-store.md) - 큰 파일을 통째로 담는 Blob 저장소와 인기 콘텐츠를 사용자 가까이 캐싱하는 CDN, 인기도에 따른 CDN·코로케이션·원본 배치와 퍼블릭/프라이빗 CDN 선택. (freq: high)

## 비동기 및 이벤트 주도 아키텍처 (Asynchronous and Event-Driven Architecture)

* [메시지 큐와 전달 보장](/system-design/message-queue-delivery.md) - 메시지 큐는 보내는 쪽과 받는 쪽 사이에서 메시지를 맡아 두고, 확인 시점과 파티션, 재시도로 유실, 중복, 순서 문제를 다룬다. (freq: high)
* [Transactional Outbox 패턴](/system-design/transactional-outbox.md) - 보낼 이벤트를 업무 데이터와 같은 트랜잭션으로 outbox 테이블에 저장하고 릴레이가 큐로 발행해, 저장과 발행 중 하나만 성공하는 틈을 막는 패턴. (freq: high)
* [Inbox와 소비자 중복 제거](/system-design/inbox-deduplication.md) - 처리한 이벤트 id를 받는 쪽 DB의 inbox 테이블에 업무 처리와 같은 트랜잭션으로 기록해, 최소 한 번 전달로 다시 온 이벤트를 거르는 방법. (freq: high)
* [Pub/Sub과 소비자 그룹](/system-design/pub-sub-and-consumer-groups.md) - Pub/Sub은 하나의 사실을 구독한 모든 곳에 알리고, 큐는 일을 한 곳에만 나눠 맡긴다. Kafka는 소비자 그룹으로 둘을 함께 제공한다. (freq: high)
* [서버 푸시: 폴링, 롱폴링, 웹소켓, 모바일 푸시](/system-design/server-push.md) - 서버가 먼저 클라이언트에 알리는 방법들의 지연과 요청 수를 비교하고, 놓친 메시지를 순번과 변경분 조회로 메우는 설계. (freq: high)
* [분산 태스크 스케줄러](/system-design/distributed-task-scheduler.md) - 정해진 시각의 작업(타이머)을 서버 밖 저장소에 두고 여러 워커가 나눠 실행하되, 리스, 펜싱 토큰, 실행 전 상태 재확인으로 결과를 한 번만 남기는 블록. (freq: medium)

## 일관성과 트랜잭션 전략 (Consistency and Transaction Strategy)

* [일관성 모델 (최종, 인과, 순차, 선형화)](/system-design/consistency-models.md) - 복제본 사이에서 읽는 값과 순서를 얼마나 강하게 보장하는지에 따라 최종, 인과, 순차, 강한 일관성으로 나누고 데이터마다 필요한 수준을 고른다. (freq: high)
* [재고 차감 전략 (조건부 UPDATE, 캐시 원자 연산, 예약 행 풀)](/system-design/inventory-decrement-strategies.md) - 남은 수량 하나를 동시 요청에서 지키는 방법들로, 판단을 데이터베이스 안으로 옮기는 조건부 UPDATE를 기준으로 캐시 원자 연산과 예약 단위 행 풀의 얻고 잃는 것을 비교한다. (freq: high)
* [리스와 펜싱 토큰](/system-design/lease-and-fencing-token.md) - 리스는 일정 시간 동안만 유효한 작업 소유권으로 죽은 워커의 작업을 회수하게 하고, 펜싱 토큰은 단조 증가 번호로 리스가 끝난 뒤 늦게 깨어난 워커의 쓰기를 거절한다. (freq: medium)

## 가용성과 결함 허용 (Availability and Fault Tolerance)

* [직렬 가용성 곱과 다운타임 환산](/system-design/serial-availability.md) - 요청이 차례로 거치는 동기 구성요소의 가용성을 곱해 전체 가용성을 구하고 연간 다운타임으로 바꾸는 계산, 2중화 시 1-(1-a)^2 공식. (freq: high)
* [2중화와 공통 원인 장애](/system-design/redundancy-and-common-cause-failure.md) - 2중화 가용성 1 − (1 − a)²는 두 대가 서로 상관없이 죽고 실패를 즉시 감지한다는 가정에서만 맞으며, 같은 가용 영역이나 같은 배포 파이프라인은 이 가정을 깬다. (freq: high)
* [실패 모델 (Fail-stop, Crash, Omission, Temporal, Byzantine)](/system-design/failure-models.md) - 노드가 죽는 방식을 다루기 쉬운 순서로 나눈 분류로, 호출자가 실패를 언제 알 수 있는지에 따라 타임아웃과 서킷 브레이커 같은 대응이 달라진다. (freq: medium)
* [원격 호출의 실패와 재시도](/system-design/remote-call-failures.md) - 원격 호출은 응답이 없을 때 요청 유실, 처리 중 장애, 응답 유실을 구분할 수 없으므로 재시도는 멱등성과 함께 설계해야 한다. (freq: high)

## 백업과 재해 복구 (Backup and Disaster Recovery)

## 다중 리전 아키텍처 (Multi-Region Architecture)

## 관측 가능성과 운영 (Observability and Operations)

* [메트릭, 골든 시그널과 라벨 카디널리티](/system-design/metrics-and-labels.md) - 메트릭은 시간에 따라 모은 숫자이며, 골든 시그널로 잴 것을 고르고 값의 가짓수가 정해진 라벨만 붙여 시계열 폭증을 막는다. (freq: high)
* [알림 규칙과 알림 상태](/system-design/alerting-rules.md) - 알림 규칙은 조건에 지속 시간을 붙여 정상, 대기, 발생, 해소 상태로 평가하고, 사용자가 겪는 증상과 오류 예산 소진 속도로 사람을 깨운다. (freq: medium)
* [구조화 로그와 로그 파이프라인](/system-design/structured-logging.md) - 로그는 필드를 정한 구조화 로그로 남기고, 개인정보를 거른 뒤 에이전트와 버퍼를 거쳐 저장소로 보내며, 서비스가 로그 때문에 멈추지 않게 비동기로 쓴다. (freq: medium)
* [분산 트레이싱과 샘플링](/system-design/distributed-tracing-and-sampling.md) - 분산 트레이싱은 trace_id를 서비스와 비동기 경계 너머로 넘겨 요청 하나의 스팬을 잇고, 헤드 또는 테일 샘플링으로 남길 트레이스를 고른다. (freq: medium)

## 보안과 개인정보 보호 설계 (Security and Privacy Design)

## 악용 방지와 요청 제한 (Abuse Prevention and Rate Limiting)

## 배포와 릴리스 전략 (Deployment and Release Strategy)

* [배포 후 상태 확인과 되돌리기](/system-design/deployment-health-and-rollback.md) - 배포 전에 되돌리는 방법과 시간, 볼 숫자와 배포 전 값, 지속 시간을 붙인 되돌릴 조건을 정하고, 비동기 경로는 처음부터 끝까지 재는 숫자와 되돌린 뒤 바로잡을 범위까지 정한다. (freq: medium)

## 스키마와 시스템 마이그레이션 (Schema and System Migration)

## 비용과 자원 효율성 (Cost and Resource Efficiency)

## 아키텍처 진화 (Architecture Evolution)

## 참조 아키텍처와 사례 연구 (Reference Architectures and Case Studies)

* [사례 - 유튜브 설계](/system-design/case-youtube.md) - 영상 업로드와 스트리밍을 P0으로 요구사항부터 HLD, Deep Dive, 설계 평가까지 1주차 설계 절차를 그대로 적용한 사례 요약. (freq: high)
* [사례 - 온라인 쇼핑몰 재고 관리](/system-design/case-inventory-reservation.md) - 없는 물건을 팔지 않는다는 불변식을 조건부 UPDATE, 예약 행 잠금, 요청 키로 지키고, 인기 상품은 Rate Limiter와 캐시 앞단으로 보호하는 재고 예약 시스템 설계. (freq: high)
* [사례: 배달 앱 주문 접수 시스템](/system-design/case-order-intake.md) - 들어온 주문을 하나도 빠뜨리지 않고 사장님 태블릿에 띄우고 접수를 정확히 한 번 확정하는 설계로, outbox, inbox, Pub/Sub, 웹소켓, 순번 기반 변경분 조회, 미접수 타이머를 조합한다. (freq: medium)
* [메트릭 모니터링 시스템 설계 사례](/system-design/case-metric-monitoring.md) - 여러 팀이 쓰는 메트릭 모니터링과 알림 시스템을 수집, 조회, 알림 세 경로로 나누고 라벨 한도, 알림 상태 저장, 다운샘플로 비기능 요구를 채우는 설계 사례. (freq: medium)
