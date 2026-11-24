# CS Wiki 변경 로그

## 2026-11-24
* **정리**: 우아한테크코스 "시스템 디자인 기초" 미션(4주, 31단계)을 근거로 시스템 설계 개념 36개 신규 작성. 기존 큰 토픽 14곳에 등록하고, 주차 순서로 따라가는 [시스템 디자인 기초 4주 학습 경로](/system-design/learning-path-techcourse.md)를 시스템 설계 인덱스 상단에 연결. 원문은 로컬 전용 `sources/techcourse/system-design-basics/`(Git 제외)에 보관하고 각 페이지 Citations에 단계 URL과 원문 경로를 기록.
* **갱신**: database, web 분야 기존 페이지 21개의 관련 개념에 새 시스템 설계 페이지로 향하는 역링크 추가.
* **갱신**: [시스템 디자인 기초 4주 학습 경로](/system-design/learning-path-techcourse.md)의 학습 방법에 퀴즈 모드와 로컬 퀴즈 은행 사용법 추가. 사례 유튜브, 설계 절차 페이지에서 학습 경로로 링크.

## 2026-11-03
* **정리**: Java, Spring, JPA 학습 내용을 독립 개념과 비교 단위로 29개 신규 작성하고 기존 JPA 문서를 보완. 분류는 기존 분야별 큰 토픽을 유지. 신규 문서는 각 분야 인덱스에 등록.

## 2026-10-10
* **정리**: [시간 복잡도와 Big-O](/algorithm/time-complexity.md), [공간 복잡도](/algorithm/space-complexity.md), [최선, 평균, 최악과 분할 상환 분석](/algorithm/complexity-cases.md), [추상 자료형과 구현](/data-structure/abstract-data-type.md), [List, Set, Map의 차이](/data-structure/list-set-map.md), [배열, 동적 배열과 연결 리스트](/data-structure/array-and-linked-list.md), [Stack, Queue와 Deque](/data-structure/stack-queue-deque.md), [해시 함수](/data-structure/hash-function.md), [해시 테이블과 충돌 처리](/data-structure/hash-table.md), [Tree, Binary Tree와 순회](/data-structure/tree-binary-tree.md), [이진 탐색 트리와 최악의 경우](/data-structure/binary-search-tree.md), [AVL 트리](/data-structure/avl-tree.md), [Heap과 Priority Queue](/data-structure/heap-priority-queue.md), [재귀와 호출 스택](/algorithm/recursion.md), [피보나치 구현과 중복 계산](/algorithm/fibonacci.md), [그래프와 인접 행렬, 인접 리스트](/data-structure/graph-representation.md), [DFS와 BFS](/algorithm/dfs-bfs.md), [선형 탐색과 이진 탐색](/algorithm/searching.md), [정렬 알고리즘 비교](/algorithm/sorting.md) 신규 작성. 자료구조와 알고리즘 기술 면접의 8단계 학습 계획에 맞춰 정의, 연산 비용과 조건, 면접 질문, 함정과 교차링크를 기록.


## 2026-10-07
* **정리**: [데이터베이스와 DBMS](/database/database-and-dbms.md) 신규 작성. 큰 토픽: 데이터베이스 기초와 시스템 구조 (Database Foundations and System Architecture). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [관계형 모델과 릴레이션](/database/relational-model.md), [슈퍼키, 후보키, 기본키와 복합키](/database/keys.md) 신규 작성. 큰 토픽: 관계형 모델과 관계 대수 (Relational Model and Relational Algebra). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [자연키와 대리키](/database/natural-and-surrogate-keys.md), [엔티티, 관계와 데이터 모델링](/database/data-modeling.md), [함수적 종속](/database/functional-dependency.md), [정규화와 1~3정규형](/database/normalization.md), [삽입, 수정, 삭제 이상](/database/modification-anomalies.md), [BCNF](/database/bcnf.md), [반정규화](/database/denormalization.md) 신규 작성. 큰 토픽: 데이터 모델링과 정규화 (Data Modeling and Normalization). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [외래키와 참조 무결성](/database/foreign-key.md), [무결성과 제약 조건](/database/integrity-constraints.md), [멱등성 키와 중복 요청 방지](/database/idempotency.md) 신규 작성. 큰 토픽: 무결성 제약과 참조 무결성 (Integrity Constraints and Referential Integrity). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [SQL과 NULL](/database/sql-and-null.md), [SQL 그룹화, 집계와 논리적 처리 순서](/database/sql-grouping-and-order.md), [JOIN과 ON, WHERE](/database/joins.md), [서브쿼리와 EXISTS](/database/subquery-and-exists.md) 신규 작성. 큰 토픽: SQL과 질의 의미론 (SQL and Query Semantics). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [인덱스와 B-Tree, B+Tree](/database/b-tree-index.md), [카디널리티와 선택도](/database/index-selectivity.md), [복합 인덱스와 선두 컬럼](/database/composite-index.md), [커버링 인덱스](/database/covering-index.md) 신규 작성. 큰 토픽: 인덱스와 접근 경로 (Indexes and Access Paths). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [실행 계획과 EXPLAIN](/database/query-plan.md), [인덱스 검색 범위와 조건](/database/sargable-conditions.md), [인덱스와 정렬 비용](/database/index-ordering.md), [OFFSET과 커서 페이지네이션](/database/pagination.md) 신규 작성. 큰 토픽: 질의 처리와 최적화 (Query Processing and Optimization). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [트랜잭션과 ACID](/database/transaction.md) 신규 작성. 큰 토픽: 트랜잭션과 ACID (Transactions and ACID). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [읽기 이상과 갱신 손실](/database/concurrency-anomalies.md), [격리 수준과 InnoDB 구현](/database/isolation-levels.md) 신규 작성. 큰 토픽: 격리 수준과 동시성 이상 (Isolation Levels and Concurrency Anomalies). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [공유 잠금과 배타 잠금](/database/database-locks.md), [낙관적 잠금과 비관적 잠금](/database/optimistic-and-pessimistic-locking.md), [넥스트 키 잠금](/database/next-key-lock.md), [트랜잭션 교착 상태](/database/transaction-deadlock.md), [MVCC와 스냅샷 읽기](/database/mvcc.md) 신규 작성. 큰 토픽: 동시성 제어, 잠금, MVCC (Concurrency Control, Locking, and MVCC). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [페이지와 버퍼 풀](/database/pages-and-buffer-pool.md) 신규 작성. 큰 토픽: 저장 엔진과 페이지 구조 (Storage Engines and Page Layout). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [WAL, Redo와 Undo](/database/wal-redo-undo.md), [체크포인트와 복구 시작 지점](/database/checkpoint.md) 신규 작성. 큰 토픽: 로그, 복구, 내구성 (Logging, Recovery, and Durability). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [백업과 복제 비교](/database/backup-vs-replication.md) 신규 작성. 큰 토픽: 백업, 복원, 재해 복구 (Backup, Restore, and Disaster Recovery). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [복제와 복제 지연](/database/replication.md) 신규 작성. 큰 토픽: 복제와 고가용성 (Replication and High Availability). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [파티셔닝, 샤딩과 확장](/database/partitioning-and-sharding.md) 신규 작성. 큰 토픽: 파티셔닝과 샤딩 (Partitioning and Sharding). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [RDBMS와 NoSQL 선택](/database/rdbms-vs-nosql.md), [MongoDB와 문서 모델](/database/mongodb.md) 신규 작성. 큰 토픽: NoSQL과 비관계형 데이터 모델 (NoSQL and Non-Relational Data Models). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [CAP와 PACELC](/database/cap-and-pacelc.md), [최종적 일관성](/database/eventual-consistency.md), [2단계 커밋](/database/two-phase-commit.md) 신규 작성. 큰 토픽: 분산 데이터베이스와 분산 트랜잭션 (Distributed Databases and Distributed Transactions). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [Redis의 자료구조와 실행 모델](/database/redis.md), [Redis의 RDB와 AOF](/database/redis-persistence.md), [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md), [Redis와 Memcached 비교](/database/redis-vs-memcached.md) 신규 작성. 큰 토픽: 인메모리 데이터베이스와 캐시 (In-Memory Databases and Caching). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [Elasticsearch와 역색인](/database/elasticsearch.md), [Elasticsearch text와 keyword](/database/text-and-keyword.md), [전문 검색과 LIKE 비교](/database/full-text-vs-like.md) 신규 작성. 큰 토픽: 검색 엔진과 정보 검색 저장소 (Search Engines and Information Retrieval Stores). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [커넥션 풀과 고갈](/database/connection-pool.md) 신규 작성. 큰 토픽: 데이터베이스 API, 드라이버, 커넥션 풀 (Database APIs, Drivers, and Connection Pools). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [DB 배치 처리와 트랜잭션 크기](/database/batch-processing.md) 신규 작성. 큰 토픽: 성능 튜닝과 관측 가능성 (Performance Tuning and Observability). DB 면접 학습 내용을 독립 개념, 비교, 적용 단위로 분리하고 질문과 함정, 교차링크를 기록.
* **정리**: [페치 조인](/jpa/fetch-join.md) 신규 작성. 큰 토픽: 조회 최적화와 N+1 문제. 연관 로딩과 JOIN의 구분, 페이지네이션 주의점 정리.
* **갱신**: [N+1 문제](/jpa/n-plus-one.md), [Fetch Type](/jpa/fetch-type.md)에 로딩 시점과 실제 쿼리 수의 차이, 배치 크기와 로딩 범위의 주의점을 보완. [교착 상태](/operating-systems/deadlock.md)에 트랜잭션 교착 상태 역링크 추가.


## 2026-10-03
* **정리**: [운영체제](/operating-systems/operating-system.md), [커널](/operating-systems/kernel.md), [사용자 모드와 커널 모드](/operating-systems/execution-modes.md), [시스템 콜](/operating-systems/system-call.md), [동시성과 병렬성](/operating-systems/concurrency-parallelism.md), [인터럽트와 폴링](/operating-systems/interrupt-polling.md), [CPU 스케줄링](/operating-systems/cpu-scheduling.md), [페이지와 주소 변환](/operating-systems/paging-address-translation.md), [단편화와 페이징, 세그먼테이션](/operating-systems/memory-fragmentation.md), [페이지 캐시와 write, fsync](/operating-systems/page-cache-write-fsync.md), [그룹 커밋](/operating-systems/group-commit.md) 신규 작성. 큰 토픽: 운영체제 기초, 커널 구조와 실행 모드, 시스템 콜, 동시성과 동기화, 인터럽트, CPU 스케줄링, 메모리 관리와 주소 변환, 파일 시스템, 저장장치와 블록 계층. 면접 보충학습을 독립 개념과 비교, 적용 단위로 분리.
* **갱신**: [컨텍스트 스위칭](/operating-systems/context-switch.md)에 전환 비용과 스레드 수의 영향을 보완하고 [가상 메모리](/operating-systems/virtual-memory.md)에 주소 변환 페이지 연결 추가.

## 2026-09-27
* **정리**: [컨텍스트 스위칭](/operating-systems/context-switch.md), [동기, 비동기, 블로킹, 논블로킹](/operating-systems/sync-async-blocking.md), [멀티스레드 프로그래밍](/operating-systems/multithread-programming.md), [Thread-safe](/operating-systems/thread-safety.md), [프로세스 동기화](/operating-systems/process-synchronization.md), [교착 상태](/operating-systems/deadlock.md), [기아 상태](/operating-systems/starvation.md), [가상 메모리](/operating-systems/virtual-memory.md), [페이지 교체 알고리즘](/operating-systems/page-replacement.md), [캐시의 지역성](/operating-systems/cache-locality.md), [프로세스 실행 정보: PCB와 PC](/operating-systems/process-execution-context.md), [운영체제 필수 면접 질문](/operating-systems/interview-questions.md) 신규 작성. 큰 토픽: 운영체제 기초, 시스템 콜, 프로세스와 스레드, 동시성과 동기화, 교착 상태, 메모리 관리, 가상 메모리. 실행 전환, 동기화, 메모리 주소 변환과 면접 질문을 독립 개념으로 분리해 정리.

## 2026-09-26
* **정리**: [IP Address](/network/ip-address.md), [MAC Address](/network/mac-address.md), [ARP와 RARP](/network/arp-rarp.md), [캡슐화, 역캡슐화, PDU](/network/encapsulation-and-pdu.md), [IP 라우팅과 Next Hop](/network/ip-routing-and-next-hop.md) 신규 작성. 큰 토픽: 네트워크 기초, 데이터 링크, IP와 네트워크 계층, 라우팅, 이름 해석. IP와 MAC의 사용 범위, 주소 해석, PDU, next hop 전달을 분리해 정리.
* **정리**: [HTTP 1.0, 1.1, 2](/web/http-versions.md) 신규 작성, [REST와 HATEOAS](/web/rest.md), [네트워크 필수 면접 질문](/network/interview-questions.md) 갱신. HTTP 버전별 연결 관리와 다중화, REST 제약, 보충학습 질문을 추가.

## 2026-09-21
* **정리**: [TCP 3-way Handshake](/network/three-way-handshake.md), [TCP 4-way Handshake](/network/four-way-handshake.md), [OSI 7계층과 TCP/IP 4계층](/network/network-layer-models.md), [웹 요청의 전체 흐름](/network/web-request-flow.md), [네트워크 필수 면접 질문](/network/interview-questions.md) 신규 작성. 큰 토픽: 네트워크 기초, 계층 모델, 캡슐화와 전송 계층. 웹 통신의 전체 흐름과 필수 질문 목록을 분리하고, 끊어진 handshake 링크를 복구.
* **정리**: [TLS Handshake](/web/tls.md), [CORS](/web/cors.md), [REST와 HATEOAS](/web/rest.md) 신규 작성. 큰 토픽: 웹 보안과 웹 API 설계. [HTTP](/web/http.md), [TCP](/network/tcp.md), [웹 서버](/web/web-server.md)를 갱신해 메서드 의미, 흐름 제어와 혼잡 제어, 리버스 프록시, L4/L7 라우팅을 보완.

## 2026-09-15
* **정리**: [URI](/web/uri.md), [Cookie](/web/cookie.md), [Session](/web/session.md), [Token-Based Authentication](/web/token.md), [HTTP Cache](/web/http-cache.md) 신규 작성. 큰 토픽: URI와 리소스 모델, 상태와 세션 관리, 웹 신원과 인증, 캐싱, 프록시, CDN. 리소스 식별, 쿠키와 서버 세션의 역할 분리, JWT와 opaque token, freshness와 `304 Not Modified` 재검증을 정리.
* **정리**: [HTTP](/web/http.md), [Web Server](/web/web-server.md) 신규 작성. 큰 토픽: HTTP (HTTP), 서버 측 웹 아키텍처 (Server-Side Web Architecture). HTTP 메시지와 상태 관리, HTTPS, 웹 서버의 연결 수락부터 응답 전송과 로깅까지의 요청 처리 흐름을 분리해 정리.

## 2026-09-14
* **정리**: [Socket](/network/socket.md) 신규 작성. 큰 토픽: 소켓과 네트워크 프로그래밍 (Sockets and Network Programming). IP, Port, Socket의 역할, TCP 서버의 `bind`, `listen`, `accept` 흐름, TCP와 UDP Socket의 차이를 정리.

## 2026-09-07
* **정리**: [Port](/network/port.md), [TCP](/network/tcp.md), [UDP](/network/udp.md), [TCP와 UDP](/network/tcp-vs-udp.md) 신규 작성. 큰 토픽: 전송 계층 (Transport Layer). 호스트 내부 역다중화, TCP의 ACK와 재전송, UDP의 비연결형 데이터그램, 실시간성과 신뢰성의 선택 기준을 분리해 정리.

## 2026-09-06
* **갱신**: 동시성과 동기화 지식을 [Race Condition](/operating-systems/race-condition.md), [임계 구역](/operating-systems/critical-section.md), [Mutex](/operating-systems/mutex.md), [Semaphore](/operating-systems/semaphore.md), [뮤텍스와 세마포어](/operating-systems/mutex-semaphore.md)로 분리하고 교차링크와 인덱스를 갱신.
* **갱신**: 시험용으로 작성했던 TCP vs UDP, 3-way Handshake, B-Tree 인덱스 개념 페이지를 제거하고 관련 인덱스와 링크를 정리.

## 2026-09-05
* **정리**: [Race Condition과 임계 구역](/operating-systems/race-condition.md) 신규 작성. 큰 토픽: 동시성과 동기화 (Concurrency and Synchronization). 공유 가변 상태, 읽기-수정-쓰기의 비원자성, 갱신 유실, Mutex와 Semaphore의 역할 경계를 정리.

## 2026-09-04
* **정리**: [뮤텍스와 세마포어](/operating-systems/mutex-semaphore.md) 신규 작성. 큰 토픽: 동시성과 동기화 (Concurrency and Synchronization). Critical Section, Race Condition, permit, Lock 순서 기반 Deadlock 예방을 정리하고 [프로세스 vs 스레드]에 역링크를 추가.

## 2026-08-13
* **갱신**: 루트 인덱스를 분야 링크 전용 카탈로그로 전환하고 운영체제, 네트워크, 데이터베이스, JPA에 한국어와 영어를 병기한 큰 토픽 로드맵을 추가. 기존 개념 링크를 대응하는 큰 토픽 아래로 이동했으며 개념 파일과 경로는 변경하지 않음.
* **갱신**: 신규 12개 대주제에 한국어와 영어를 병기하고, 각 주제의 학습 범위를 큰 토픽 헤딩으로 고정. 개념 페이지와 하위 디렉터리는 추가하지 않음.
* **정리**: Computer Science, Data Structure, Algorithm, Programming Language, Design Pattern, Software Engineering, Web, Security, Distributed System, System Design, AI, Harness 대주제 인덱스 신규 구성. 세부 개념 페이지는 추가하지 않음.

## 2026-07-12
* **점검**: index 설명 동기화 - [B-Tree 인덱스](/database/b-tree-index.md) 페이지 description 갱신분이 루트/database index에 반영 안 된 drift 수정.

## 2026-07-06
* **점검**: 전체 lint(17페이지) - 모순 0건, 고아 2건, 단방향 역링크 18쌍, 낡은 인용 2건, 미완성 1건 발견 -> 승인 후 수정.
* **갱신**: [B-Tree 인덱스](/database/b-tree-index.md) 핵심 개념/함정/관련 개념 완성(시드 수준 -> 정식 페이지).
* **갱신**: 역링크 보강 - [1차 캐시](/jpa/first-level-cache.md), [더티 체킹](/jpa/dirty-checking.md), [쓰기 지연](/jpa/write-behind.md), [영속성 컨텍스트](/jpa/persistence-context.md), [Spring Data JPA](/jpa/spring-data-jpa.md)의 관련 개념에 단방향 쌍 역링크 추가.
* **갱신**: 고아 해소 - [N+1 문제](/jpa/n-plus-one.md)->[B-Tree 인덱스](/database/b-tree-index.md), [트랜잭션 전파](/jpa/transaction-propagation.md)->[프로세스 vs 스레드](/operating-systems/process-vs-thread.md) 연결.
* **갱신**: [3-way Handshake](/network/three-way-handshake.md) 인용 RFC 793 -> RFC 9293(현행). [TCP vs UDP](/network/tcp-vs-udp.md) 용례에 QUIC(HTTP/3) 반영.

## 2026-06-18
* **정리**: [N+1 문제](/jpa/n-plus-one.md), [트랜잭션 전파](/jpa/transaction-propagation.md) 2개 개념 신규 작성. [Fetch Type](/jpa/fetch-type.md), [LazyInitializationException](/jpa/lazy-initialization-exception.md), [영속성 컨텍스트](/jpa/persistence-context.md)에 역링크 추가.
* **정리**: JPA 디렉터리 신규 생성. [ORM](/jpa/orm.md), [JPA](/jpa/jpa.md), [Spring Data JPA](/jpa/spring-data-jpa.md), [영속성 컨텍스트](/jpa/persistence-context.md), [1차 캐시](/jpa/first-level-cache.md), [쓰기 지연](/jpa/write-behind.md), [더티 체킹](/jpa/dirty-checking.md), [엔티티 생명주기](/jpa/entity-lifecycle.md), [Flush](/jpa/flush.md), [Fetch Type](/jpa/fetch-type.md), [LazyInitializationException](/jpa/lazy-initialization-exception.md) 11개 개념 신규 작성 (사용자 13개 질문 커버, 상호 교차링크).

## 2026-06-17
* **초기화**: 번들 구조 생성.
* **정리**: TCP vs UDP, 3-way Handshake, 프로세스 vs 스레드, B-Tree 인덱스 4개 개념 시드.
