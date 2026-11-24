# 자바 영속성 API (Java Persistence API, JPA)

## ORM 기초와 JPA 구조 (ORM Foundations and JPA Architecture)

* [ORM](/jpa/orm.md) - 객체와 관계형 데이터베이스 테이블을 매핑해 객체 중심으로 영속성을 다루는 기술. (freq: high)
* [JPA](/jpa/jpa.md) - 자바 ORM 표준 명세이며 Hibernate 같은 구현체가 이를 제공한다. (freq: high)

## 엔티티 모델링과 식별자 (Entity Modeling and Identifiers)

* [IDENTITY와 SEQUENCE](/jpa/identity-sequence.md) - IDENTITY는 INSERT 시 생성된 키를 받고 SEQUENCE는 DB 시퀀스에서 키를 먼저 확보한다. (freq: high)

## 값 타입, 임베디드 타입, 변환기 (Value Types, Embeddables, and Converters)

## 상속 매핑과 다형성 (Inheritance Mapping and Polymorphism)

## 영속성 컨텍스트와 엔티티 생명주기 (Persistence Context and Entity Lifecycle)

* [persist와 merge](/jpa/persist-merge.md) - persist는 새 객체 자체를 영속화하고 merge는 상태를 영속 객체에 복사해 반환한다. (freq: high)

* [영속성 컨텍스트](/jpa/persistence-context.md) - 엔티티를 영구 저장하는 논리적 환경. 1차 캐시, 더티 체킹, 쓰기 지연의 무대. (freq: high)
* [엔티티 생명주기](/jpa/entity-lifecycle.md) - 비영속/영속/준영속/삭제 - 엔티티의 4가지 상태. (freq: high)

## 변경 감지, 쓰기 지연, 플러시 (Dirty Checking, Write-Behind, and Flush)

* [쓰기 지연](/jpa/write-behind.md) - INSERT/UPDATE SQL을 쓰기 지연 저장소에 모았다가 flush 시 한 번에 전송. (freq: high)
* [더티 체킹](/jpa/dirty-checking.md) - 영속 엔티티의 스냅샷과 현재 상태를 비교해 변경을 자동 감지, UPDATE. (freq: high)
* [Flush](/jpa/flush.md) - 영속성 컨텍스트의 변경 내용을 DB에 동기화(SQL 전송)하는 작업과 그 발생 시점. (freq: high)

## 연관관계 매핑과 방향성 (Association Mapping and Directionality)

* [연관관계 방향과 주인](/jpa/association-owner.md) - 연관관계 주인은 양방향 매핑에서 DB 관계의 외래 키 변경 기준이 되는 쪽이다. (freq: high)

## 영속성 전이와 고아 객체 제거 (Cascading and Orphan Removal)

* [cascade와 orphanRemoval](/jpa/cascade-orphan-removal.md) - cascade는 영속성 작업을 전파하며 orphanRemoval은 관계에서 제거된 자식을 삭제한다. (freq: high)

## 지연 로딩, 즉시 로딩, 프록시 (Lazy Loading, Eager Loading, and Proxies)

* [JPA 지연 로딩 프록시](/jpa/lazy-proxy.md) - 지연 로딩 프록시는 연관 엔티티 대신 참조되어 실제 데이터가 필요할 때 초기화되는 대리 객체다. (freq: high)

* [Fetch Type](/jpa/fetch-type.md) - 연관 엔티티를 언제 로딩할지 결정하는 EAGER 및 LAZY 전략과 기본값. (freq: high)
* [LazyInitializationException](/jpa/lazy-initialization-exception.md) - 영속성 컨텍스트가 닫힌 뒤 지연 로딩 프록시에 접근할 때 발생하는 예외. (freq: high)

## JPQL, Criteria, 네이티브 쿼리 (JPQL, Criteria, and Native Queries)

## 조회 최적화와 N+1 문제 (Query Optimization and the N+1 Problem)

* [N+1 문제](/jpa/n-plus-one.md) - 연관 엔티티 조회 시 최초 쿼리 한 번과 결과 N건마다 추가 쿼리가 발생하는 성능 문제. (freq: high)
* [페치 조인](/jpa/fetch-join.md) - 페치 조인은 JPQL 조회에서 필요한 연관 엔티티를 함께 로딩하도록 지정하는 기능이다. (freq: high)

## 페이징, 배치, 벌크 연산 (Pagination, Batching, and Bulk Operations)

* [JPA 벌크 연산](/jpa/bulk-operation.md) - 벌크 연산은 엔티티별 변경 감지를 거치지 않고 여러 행을 직접 UPDATE 또는 DELETE한다. (freq: high)

* [컬렉션 fetch join과 페이징, 배치 조회](/jpa/collection-fetch-pagination.md) - 컬렉션 JOIN의 행 증가는 부모 기준 SQL 페이징을 어렵게 하며 배치 조회는 연관 조회를 묶는다. (freq: high)

## 트랜잭션 경계와 전파 (Transaction Boundaries and Propagation)

* [Spring Transactional과 롤백](/jpa/spring-transactional.md) - Transactional은 트랜잭션 매니저를 통해 메서드 실행 경계의 트랜잭션을 관리하도록 선언한다. (freq: high)

* [트랜잭션 전파](/jpa/transaction-propagation.md) - @Transactional 메서드가 다른 트랜잭션 메서드를 호출할 때 트랜잭션을 합칠지 새로 열지 결정하는 규칙. (freq: high)

## 동시성 제어와 잠금 (Concurrency Control and Locking)

* [JPA 낙관적 락과 비관적 락](/jpa/jpa-locking.md) - JPA의 낙관적 락은 버전으로 수정 충돌을 검출하고 비관적 락은 DB 잠금을 먼저 획득한다. (freq: high)

## 1차 캐시, 2차 캐시, 쿼리 캐시 (First-Level, Second-Level, and Query Cache)

* [1차 캐시](/jpa/first-level-cache.md) - 영속성 컨텍스트 내부의 엔티티 캐시. 동일성 보장과 DB 조회 절감. (freq: high)

## Spring Data JPA와 리포지터리 추상화 (Spring Data JPA and Repository Abstraction)

* [Spring Data JPA](/jpa/spring-data-jpa.md) - JPA를 추상화해 리포지토리 인터페이스만으로 CRUD/쿼리를 제공하는 스프링 모듈. (freq: high)

## 스키마 생성, 검증, 마이그레이션 (Schema Generation, Validation, and Migration)

## 엔티티 이벤트와 감사 (Entity Events and Auditing)

## 도메인 모델링과 애그리거트 경계 (Domain Modeling and Aggregate Boundaries)

## 멀티테넌시, 필터, 소프트 삭제 (Multi-Tenancy, Filters, and Soft Delete)

## Hibernate 구현 세부사항 (Hibernate Implementation Details)

## 성능 분석과 관측 가능성 (Performance Analysis and Observability)

## 테스트 전략과 영속성 검증 (Testing Strategy and Persistence Verification)

## 운영 환경 설정과 장애 처리 (Production Configuration and Failure Handling)

* [OSIV와 영속성 컨텍스트 수명](/jpa/osiv.md) - OSIV는 영속성 컨텍스트를 서비스 트랜잭션 이후 웹 요청 종료까지 유지하는 방식이다. (freq: high)
