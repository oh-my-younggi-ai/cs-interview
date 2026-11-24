# 데이터베이스 (Database)

## 데이터베이스 기초와 시스템 구조 (Database Foundations and System Architecture)

* [데이터베이스와 DBMS](/database/database-and-dbms.md) - 데이터베이스는 체계적으로 조직된 데이터의 집합이고 DBMS는 이를 관리하는 소프트웨어다. (freq: high)

## 관계형 모델과 관계 대수 (Relational Model and Relational Algebra)

* [관계형 모델과 릴레이션](/database/relational-model.md) - 관계형 모델은 데이터를 속성과 튜플로 구성된 릴레이션으로 표현하는 모델이다. (freq: high)
* [슈퍼키, 후보키, 기본키와 복합키](/database/keys.md) - 키는 행을 식별하는 속성 집합이며 유일성, 최소성, 선택 여부와 구성으로 구분한다. (freq: high)

## 데이터 모델링과 정규화 (Data Modeling and Normalization)

* [자연키와 대리키](/database/natural-and-surrogate-keys.md) - 자연키는 업무상 의미 있는 값이고 대리키는 식별 목적으로 별도 생성한 값이다. (freq: high)
* [엔티티, 관계와 데이터 모델링](/database/data-modeling.md) - 데이터 모델링은 업무 대상을 식별하고 속성과 관계를 데이터 구조로 표현하는 과정이다. (freq: high)
* [함수적 종속](/database/functional-dependency.md) - 함수적 종속 X → Y는 X 값이 같은 튜플들이 Y 값도 같아야 한다는 제약이다. (freq: high)
* [정규화와 1~3정규형](/database/normalization.md) - 정규화는 종속 관계에 맞게 테이블을 구조화하여 중복과 데이터 변경 이상을 줄이는 과정이다. (freq: high)
* [삽입, 수정, 삭제 이상](/database/modification-anomalies.md) - 변경 이상은 독립적인 사실을 한 테이블에 중복 저장하여 삽입, 수정, 삭제 시 생기는 문제다. (freq: high)
* [BCNF](/database/bcnf.md) - BCNF는 모든 비자명한 함수적 종속의 결정자가 슈퍼키여야 하는 정규형이다. (freq: high)
* [반정규화](/database/denormalization.md) - 반정규화는 조회 비용을 줄이기 위해 중복이나 사전 계산 등을 의도적으로 도입하는 설계다. (freq: high)

## SQL과 질의 의미론 (SQL and Query Semantics)

* [SQL과 NULL](/database/sql-and-null.md) - SQL은 데이터 질의를 표현하고 NULL은 값의 부재나 미지 상태를 나타내며 3값 논리를 사용한다. (freq: high)
* [SQL 그룹화, 집계와 논리적 처리 순서](/database/sql-grouping-and-order.md) - WHERE는 개별 행을, HAVING은 그룹을 거르며 SQL에는 구문 순서와 다른 논리적 처리 순서가 있다. (freq: high)
* [JOIN과 ON, WHERE](/database/joins.md) - JOIN은 조건에 따라 행을 결합하며 외부 조인에서 ON과 WHERE는 보존되는 행에 다른 영향을 준다. (freq: high)
* [서브쿼리와 EXISTS](/database/subquery-and-exists.md) - 서브쿼리는 SQL 안의 질의이고 EXISTS는 그 결과 행이 있는지를 검사한다. (freq: high)

## 질의 처리와 최적화 (Query Processing and Optimization)

* [실행 계획과 EXPLAIN](/database/query-plan.md) - 실행 계획은 DBMS가 선택한 접근 경로와 연산 방식이며 EXPLAIN으로 이를 확인한다. (freq: high)
* [인덱스 검색 범위와 조건](/database/sargable-conditions.md) - 조건을 인덱스 키 범위로 표현할 수 있는지는 효율적인 접근 경로 선택에 영향을 준다. (freq: high)
* [인덱스와 정렬 비용](/database/index-ordering.md) - 인덱스 순서가 조회의 정렬 요구와 맞으면 별도 정렬 연산을 줄일 수 있다. (freq: high)
* [OFFSET과 커서 페이지네이션](/database/pagination.md) - OFFSET은 앞 결과를 건너뛰고 커서 방식은 마지막 정렬 키 이후를 탐색한다. (freq: high)

## 저장 엔진과 페이지 구조 (Storage Engines and Page Layout)

* [페이지와 버퍼 풀](/database/pages-and-buffer-pool.md) - 페이지는 저장과 I/O의 단위이고 버퍼 풀은 디스크 페이지를 메모리에 캐시하는 영역이다. (freq: high)

## 인덱스와 접근 경로 (Indexes and Access Paths)

* [인덱스와 B-Tree, B+Tree](/database/b-tree-index.md) - 인덱스는 키와 행 접근 정보를 관리하는 자료구조이며 B+Tree는 낮은 높이와 연결된 리프로 탐색을 돕는다. (freq: high)
* [카디널리티와 선택도](/database/index-selectivity.md) - 컬럼의 서로 다른 값 수와 조건이 선택하는 행 비율은 인덱스 접근 비용 판단에 사용된다. (freq: high)
* [복합 인덱스와 선두 컬럼](/database/composite-index.md) - 복합 인덱스는 여러 컬럼을 지정 순서에 따라 정렬하여 조건 조합의 접근 경로를 만든다. (freq: high)
* [커버링 인덱스](/database/covering-index.md) - 커버링 인덱스는 특정 쿼리의 조건과 반환에 필요한 컬럼을 모두 포함하는 인덱스다. (freq: high)

## 트랜잭션과 ACID (Transactions and ACID)

* [트랜잭션과 ACID](/database/transaction.md) - 트랜잭션은 논리적인 작업 단위이며 ACID는 원자성, 일관성, 격리성, 내구성을 나타낸다. (freq: high)

## 동시성 제어, 잠금, MVCC (Concurrency Control, Locking, and MVCC)

* [공유 잠금과 배타 잠금](/database/database-locks.md) - 공유 잠금은 읽기를 보호하고 배타 잠금은 수정을 보호하며 호환 여부에 따라 대기한다. (freq: high)
* [낙관적 잠금과 비관적 잠금](/database/optimistic-and-pessimistic-locking.md) - 낙관적 방식은 수정 충돌을 검출하고 비관적 방식은 먼저 잠금을 확보하여 경쟁을 제어한다. (freq: high)
* [넥스트 키 잠금](/database/next-key-lock.md) - 넥스트 키 잠금은 인덱스 레코드와 그 직전 빈 구간을 함께 잠가 범위 내 삽입을 제어한다. (freq: high)
* [트랜잭션 교착 상태](/database/transaction-deadlock.md) - 트랜잭션 교착 상태는 서로 보유한 잠금을 순환해서 기다려 진행하지 못하는 상태다. (freq: high)
* [MVCC와 스냅샷 읽기](/database/mvcc.md) - MVCC는 여러 데이터 버전으로 읽기의 가시성을 관리하여 읽기와 쓰기의 간섭을 줄인다. (freq: high)

## 격리 수준과 동시성 이상 (Isolation Levels and Concurrency Anomalies)

* [읽기 이상과 갱신 손실](/database/concurrency-anomalies.md) - 동시성 이상은 다른 트랜잭션과의 간섭으로 관찰한 값이나 변경 결과가 기대와 달라지는 현상이다. (freq: high)
* [격리 수준과 InnoDB 구현](/database/isolation-levels.md) - 격리 수준은 동시성 보장 범위를 정하며 InnoDB는 스냅샷과 잠금으로 각 수준을 구현한다. (freq: high)

## 로그, 복구, 내구성 (Logging, Recovery, and Durability)

* [WAL, Redo와 Undo](/database/wal-redo-undo.md) - WAL은 페이지보다 복구 로그를 먼저 기록하는 원칙이며 Redo와 Undo는 재적용과 취소를 돕는다. (freq: high)
* [체크포인트와 복구 시작 지점](/database/checkpoint.md) - 체크포인트는 페이지 반영 진척과 복구에 필요한 로그 위치를 관리하여 복구 작업을 줄인다. (freq: high)

## 무결성 제약과 참조 무결성 (Integrity Constraints and Referential Integrity)

* [외래키와 참조 무결성](/database/foreign-key.md) - 외래키는 참조 대상 키와의 유효한 연결을 보장하는 컬럼 집합과 제약이다. (freq: high)
* [무결성과 제약 조건](/database/integrity-constraints.md) - 무결성은 데이터가 정해진 규칙을 만족하도록 유지하는 성질이며 DB 제약으로 일부를 강제한다. (freq: high)
* [멱등성 키와 중복 요청 방지](/database/idempotency.md) - 멱등성 키와 유일성 제약으로 재전송 요청을 식별하고 동일 작업의 중복 효과를 방지한다. (freq: high)

## 복제와 고가용성 (Replication and High Availability)

* [복제와 복제 지연](/database/replication.md) - 복제는 여러 DB에 같은 데이터 사본을 유지하여 장애 대응과 읽기 분산을 돕는다. (freq: high)

## 파티셔닝과 샤딩 (Partitioning and Sharding)

* [파티셔닝, 샤딩과 확장](/database/partitioning-and-sharding.md) - 파티셔닝은 데이터를 나누고 샤딩은 나눈 데이터를 여러 서버에 분산하는 수평 분할 방식이다. (freq: high)

## 분산 데이터베이스와 분산 트랜잭션 (Distributed Databases and Distributed Transactions)

* [CAP와 PACELC](/database/cap-and-pacelc.md) - CAP는 네트워크 분할 시 선형화 가능성과 가용성의 동시 보장 한계를 설명한다. (freq: high)
* [최종적 일관성](/database/eventual-consistency.md) - 최종적 일관성은 새 변경이 멈추고 전파가 진행되면 복제본의 상태가 수렴하는 성질이다. (freq: high)
* [2단계 커밋](/database/two-phase-commit.md) - 2PC는 준비와 결정 단계로 여러 참여자의 트랜잭션 커밋 여부를 조정하는 프로토콜이다. (freq: high)

## NoSQL과 비관계형 데이터 모델 (NoSQL and Non-Relational Data Models)

* [RDBMS와 NoSQL 선택](/database/rdbms-vs-nosql.md) - 저장소 선택은 관계와 제약, 데이터 모델, 접근 패턴, 트랜잭션과 운영 비용에 따라 결정한다. (freq: high)
* [MongoDB와 문서 모델](/database/mongodb.md) - MongoDB는 BSON 문서를 컬렉션으로 관리하며 임베딩과 참조로 데이터 접근을 설계한다. (freq: high)

## 인메모리 데이터베이스와 캐시 (In-Memory Databases and Caching)

* [Redis의 자료구조와 실행 모델](/database/redis.md) - Redis는 메모리 중심 Key-Value 저장소로 여러 자료구조와 캐시, 세션 등의 기능을 제공한다. (freq: high)
* [Redis의 RDB와 AOF](/database/redis-persistence.md) - RDB는 시점 스냅샷을, AOF는 쓰기 로그를 저장하여 Redis의 복구를 지원한다. (freq: high)
* [캐시 TTL과 일관성, 동시 만료](/database/cache-consistency.md) - TTL은 캐시를 만료시키며 원본 변경과 캐시 장애에 대한 별도 일관성 및 부하 제어가 필요하다. (freq: high)
* [Redis와 Memcached 비교](/database/redis-vs-memcached.md) - 두 저장소는 Key-Value 캐시에 쓰이며 자료구조, 실행 모델과 영속성 제공 범위가 다르다. (freq: high)

## 데이터 웨어하우스와 OLAP (Data Warehousing and OLAP)

## 데이터 레이크와 레이크하우스 (Data Lake and Lakehouse)

## 스트림, 이벤트, 실시간 데이터 처리 (Streaming, Event, and Real-Time Data Processing)

## 검색 엔진과 정보 검색 저장소 (Search Engines and Information Retrieval Stores)

* [Elasticsearch와 역색인](/database/elasticsearch.md) - Elasticsearch는 역색인과 분석을 활용하는 분산 검색 및 분석 엔진이다. (freq: high)
* [Elasticsearch text와 keyword](/database/text-and-keyword.md) - text는 분석된 토큰 검색에, keyword는 값 단위 정확 일치와 정렬, 집계에 사용한다. (freq: high)
* [전문 검색과 LIKE 비교](/database/full-text-vs-like.md) - 전문 검색은 분석된 토큰과 관련도를, LIKE는 문자열 패턴 일치를 중심으로 처리한다. (freq: high)

## 그래프, 시계열, 공간, 문서 데이터베이스 (Graph, Time-Series, Spatial, and Document Databases)

## 벡터 데이터베이스와 유사도 검색 (Vector Databases and Similarity Search)

## 데이터베이스 API, 드라이버, 커넥션 풀 (Database APIs, Drivers, and Connection Pools)

* [커넥션 풀과 고갈](/database/connection-pool.md) - 커넥션 풀은 DB 연결을 재사용하고 동시 연결 수를 제한하며 점유 시간과 DB 처리 능력에 맞춰 크기를 정한다. (freq: high)

## 스키마 변경과 데이터 마이그레이션 (Schema Evolution and Data Migration)

## 백업, 복원, 재해 복구 (Backup, Restore, and Disaster Recovery)

* [백업과 복제 비교](/database/backup-vs-replication.md) - 백업은 과거 복구 지점을 보관하고 복제는 서비스용 사본에 변경을 전달한다. (freq: high)

## 데이터베이스 보안과 접근 제어 (Database Security and Access Control)

## 메타데이터, 카탈로그, 데이터 거버넌스 (Metadata, Catalog, and Data Governance)

## 성능 튜닝과 관측 가능성 (Performance Tuning and Observability)

* [DB 배치 처리와 트랜잭션 크기](/database/batch-processing.md) - 배치 처리는 여러 작업을 묶어 전송과 실행 비용을 줄이며 커밋 단위와는 별개다. (freq: high)

## 데이터베이스 테스트와 신뢰성 검증 (Database Testing and Reliability Verification)
