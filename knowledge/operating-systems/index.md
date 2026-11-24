# 운영체제 (Operating Systems)

## 운영체제 기초와 역사 (Operating System Foundations and History)

* [운영체제](/operating-systems/operating-system.md) - CPU, 메모리, 저장장치 같은 자원을 관리하고 프로그램에 실행 환경을 제공하는 소프트웨어. (freq: high)

* [운영체제 필수 면접 질문](/operating-systems/interview-questions.md) - 프로세스, 동기화, 메모리 관리까지 이번 학습 범위를 점검하는 운영체제 면접 질문 모음. (freq: high)

## 커널 구조와 실행 모드 (Kernel Architecture and Execution Modes)

* [사용자 모드와 커널 모드](/operating-systems/execution-modes.md) - CPU가 실행 코드의 권한을 구분해 시스템 자원을 보호하는 실행 모드. (freq: high)

* [커널](/operating-systems/kernel.md) - CPU, 메모리, 장치 등의 자원을 관리하는 운영체제의 핵심 소프트웨어. (freq: high)

## 시스템 콜과 운영체제 인터페이스 (System Calls and Operating System Interfaces)

* [시스템 콜](/operating-systems/system-call.md) - 응용 프로그램이 파일, 네트워크, 프로세스 등 커널 서비스를 요청하는 인터페이스. (freq: high)

* [동기, 비동기, 블로킹, 논블로킹](/operating-systems/sync-async-blocking.md) - 결과 전달 방식인 동기, 비동기와 호출 후 제어권 반환 시점인 블로킹, 논블로킹을 구분하는 기준. (freq: high)

## 부팅과 시스템 초기화 (Boot and System Initialization)

## 프로세스와 스레드 (Processes and Threads)

* [프로세스 vs 스레드](/operating-systems/process-vs-thread.md) - 메모리 구조, 스케줄링 단위 차이, 컨텍스트 스위치 비용. (freq: high)
* [컨텍스트 스위칭](/operating-systems/context-switch.md) - CPU가 실행 중인 실행 흐름의 상태를 저장하고 다른 실행 흐름의 상태를 복원해 실행 대상을 바꾸는 과정. (freq: high)
* [멀티스레드 프로그래밍](/operating-systems/multithread-programming.md) - 하나의 프로세스 안에서 여러 스레드가 주소 공간을 공유하며 여러 실행 흐름을 처리하는 프로그래밍 방식. (freq: high)
* [프로세스 실행 정보: PCB와 PC](/operating-systems/process-execution-context.md) - OS가 프로세스를 관리하기 위해 저장하는 PCB와 다음 명령어 주소를 가리키는 PC의 역할. (freq: high)

## CPU 스케줄링 (CPU Scheduling)

* [CPU 스케줄링](/operating-systems/cpu-scheduling.md) - 커널이 실행 가능한 스레드 중 다음에 CPU를 사용할 대상을 선택하는 기능. (freq: high)

## 프로세스 간 통신 (Inter-Process Communication)

## 동시성과 동기화 (Concurrency and Synchronization)

* [동시성과 병렬성](/operating-systems/concurrency-parallelism.md) - 여러 작업의 진행이 겹치는 동시성과 여러 작업을 같은 순간에 실행하는 병렬성의 차이. (freq: high)

* [Race Condition](/operating-systems/race-condition.md) - 여러 실행 흐름이 공유 가변 상태에 동기화 없이 접근해 실행 순서에 따라 결과가 달라지는 오류. (freq: high)
* [임계 구역](/operating-systems/critical-section.md) - 여러 실행 흐름이 공유 가변 상태에 접근할 때 상호 배제나 원자성으로 보호해야 하는 코드 구간. (freq: high)
* [Mutex](/operating-systems/mutex.md) - 하나의 실행 흐름만 임계 구역에 진입하도록 소유권 기반 상호 배제를 제공하는 동기화 도구. (freq: high)
* [Semaphore](/operating-systems/semaphore.md) - permit counter를 이용해 제한된 수의 실행 흐름이 자원이나 작업에 접근하도록 제어하는 동기화 도구. (freq: high)
* [뮤텍스와 세마포어](/operating-systems/mutex-semaphore.md) - Mutex와 Semaphore의 소유권, 허용 동시성, 사용 목적을 비교하고 선택 기준을 설명하는 문서. (freq: high)
* [프로세스 동기화](/operating-systems/process-synchronization.md) - 여러 프로세스가 공유 파일, 공유 메모리, 장치에 접근할 때 순서와 동시 접근 수를 제어하는 방법. (freq: high)
* [Thread-safe](/operating-systems/thread-safety.md) - 여러 스레드의 동시 접근에도 공유 상태의 일관성과 연산 결과를 보장하는 성질. (freq: high)

## 교착 상태와 진행 보장 (Deadlock and Progress Guarantees)

* [교착 상태](/operating-systems/deadlock.md) - 여러 실행 흐름이 서로 점유한 자원을 기다리며 모두 진행하지 못하는 상태와 대응 방법. (freq: high)
* [기아 상태](/operating-systems/starvation.md) - 특정 실행 흐름이 자원을 계속 요청하지만 우선순위나 불공정한 정책 때문에 무기한 선택되지 못하는 상태. (freq: high)

## 인터럽트, 예외, 타이머 (Interrupts, Exceptions, and Timers)

* [인터럽트와 폴링](/operating-systems/interrupt-polling.md) - 장치가 CPU에 이벤트를 알리는 인터럽트와 CPU가 장치 상태를 반복 확인하는 폴링의 비교. (freq: high)

## 메모리 관리와 주소 변환 (Memory Management and Address Translation)

* [단편화와 페이징, 세그먼테이션](/operating-systems/memory-fragmentation.md) - 할당 공간 내부의 낭비와 흩어진 빈 공간으로 인한 할당 제약을 구분하는 메모리 단편화 개념. (freq: high)

* [페이지와 주소 변환](/operating-systems/paging-address-translation.md) - MMU가 페이지 테이블과 TLB를 이용해 가상 페이지를 물리 프레임에 연결하는 과정. (freq: high)

* [캐시의 지역성](/operating-systems/cache-locality.md) - 프로그램이 최근 접근한 데이터나 그 주변 주소를 다시 접근하는 경향과 캐시가 이를 활용하는 방식. (freq: high)

## 가상 메모리 (Virtual Memory)

* [가상 메모리](/operating-systems/virtual-memory.md) - 프로세스가 가상 주소를 사용하고 OS가 페이지 테이블로 이를 실제 RAM 위치에 연결하는 메모리 관리 방식. (freq: high)
* [페이지 교체 알고리즘](/operating-systems/page-replacement.md) - Page Fault 발생 시 빈 물리 프레임이 없을 때 RAM에서 내보낼 페이지를 선택하는 방법. (freq: medium)

## 파일 시스템 (File Systems)

* [페이지 캐시와 write, fsync](/operating-systems/page-cache-write-fsync.md) - 일반적인 파일 쓰기의 캐시 반영과 저장장치 기록 완료를 구분하는 개념. (freq: high)

## 입출력과 장치 드라이버 (Input, Output, and Device Drivers)

## 저장장치와 블록 계층 (Storage and Block Layer)

* [그룹 커밋](/operating-systems/group-commit.md) - 여러 요청의 쓰기를 모아 저장을 함께 확정하고 완료 뒤 성공을 응답하는 방식. (freq: high)

## 운영체제 네트워킹 (Operating System Networking)

## 보호와 접근 제어 (Protection and Access Control)

## 보안과 격리 (Security and Isolation)

## 가상화와 하이퍼바이저 (Virtualization and Hypervisors)

## 컨테이너, 네임스페이스, 자원 제어 (Containers, Namespaces, and Resource Control)

## 멀티프로세서와 NUMA (Multiprocessors and NUMA)

## 분산 운영체제 (Distributed Operating Systems)

## 실시간 및 임베디드 운영체제 (Real-Time and Embedded Operating Systems)

## 전원과 자원 관리 (Power and Resource Management)

## 운영체제 성능과 관측 가능성 (Operating System Performance and Observability)

## 신뢰성, 복구, 장애 처리 (Reliability, Recovery, and Failure Handling)

## 운영체제 계열과 구현 사례 (Operating System Families and Implementations)
