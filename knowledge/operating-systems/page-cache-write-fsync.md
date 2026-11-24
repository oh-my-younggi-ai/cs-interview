---
type: CS Concept
title: 페이지 캐시와 write, fsync
description: 일반적인 파일 쓰기의 캐시 반영과 저장장치 기록 완료를 구분하는 개념.
tags: [operating-systems, page-cache-write-fsync]
difficulty: medium
frequency: high
timestamp: 2026-10-03T00:00:00Z
---

# 한 줄 정의

일반적인 파일 쓰기의 캐시 반영과 저장장치 기록 완료를 구분하는 개념.

# 핵심 개념

- write(): 파일 디스크립터가 가리키는 대상에 데이터를 쓰는 시스템 콜. 파일뿐 아니라 파이프, 소켓에도 사용한다.
- 일반적인 버퍼드 파일 쓰기는 커널의 페이지 캐시에 반영하고 변경된 페이지를 더티 페이지로 표시한다.
- 커널은 나중에 더티 페이지를 저장장치에 기록한다. fsync() 없이도 기록될 수 있다.
- fsync(): 파일 데이터와 관련 메타데이터를 저장장치에 반영하고 완료를 기다린다.
- write() 성공은 저장 확정을 뜻하지 않는다. 반환한 바이트 수와 fsync()의 성공 여부도 확인해야 한다.

| 상황 | 아직 저장장치에 기록되지 않은 데이터 |
|---|---|
| 프로세스만 종료 | 커널 페이지 캐시에 남아 이후 기록될 수 있음 |
| 전원 차단, OS 장애 | 유실될 수 있음 |

- 같은 파일에 완료된 쓰기를 이후 다른 프로세스가 읽으면 페이지 캐시의 새 데이터를 읽을 수 있다.
- Linux에서 새 파일의 이름까지 영속적으로 보장하려면 파일뿐 아니라 부모 디렉터리의 fsync()도 필요하다.

# 면접 단골 질문

- Q: write() 성공 직후 전원이 꺼지면 데이터가 반드시 남나요?
  - 포인트: 캐시 반영과 영속성 구분, fsync 성공 확인.

# 헷갈리는 점 / 함정

- 이 흐름은 일반적인 버퍼드 파일 I/O 기준이다. 동기 쓰기 옵션 등에서는 동작이 달라진다. 사용자 공간 버퍼에만 있는 데이터는 먼저 커널로 전달해야 한다.

# 관련 개념

- [시스템 콜](/operating-systems/system-call.md)
- [인터럽트와 폴링](/operating-systems/interrupt-polling.md)
- [그룹 커밋](/operating-systems/group-commit.md)

# Citations

- [Linux write(2) 매뉴얼](https://man7.org/linux/man-pages/man2/write.2.html)
- [Linux fsync(2) 매뉴얼](https://man7.org/linux/man-pages/man2/fsync.2.html)
