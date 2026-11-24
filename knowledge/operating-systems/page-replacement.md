---
type: CS Concept
title: 페이지 교체 알고리즘
description: Page Fault 발생 시 빈 물리 프레임이 없을 때 RAM에서 내보낼 페이지를 선택하는 방법.
tags: [operating-systems, virtual-memory, page-fault, page-replacement]
difficulty: medium
frequency: medium
timestamp: 2026-09-27T00:00:00Z
---

# 한 줄 정의

**페이지 교체 알고리즘**은 Page Fault가 발생했고 빈 RAM 공간이 없을 때 어떤 페이지를 내보낼지 정하는 방법이다.

# 핵심 개념

- **FIFO**: RAM에 가장 먼저 들어온 페이지를 교체한다. 구현은 쉽지만 자주 쓰는 페이지도 오래됐다는 이유로 내보낼 수 있다.
- **Optimal**: 앞으로 가장 늦게 다시 사용될 페이지를 교체한다. 이상적인 기준이지만 미래 접근을 알 수 없어 실제 구현은 어렵다.
- **LRU**: 가장 오래 사용되지 않은 페이지를 교체한다. 최근 사용한 데이터를 다시 사용할 가능성이 높다는 시간 지역성을 활용한다.
- **Clock, Second Chance**: 최근 사용 여부 비트를 보고 최근 사용된 페이지에 한 번 더 기회를 준다. LRU를 근사하는 실용적인 방식이다.

# 면접 단골 질문

- Q: 페이지 교체 알고리즘에는 무엇이 있나요?
  - 포인트: FIFO, Optimal, LRU와 각각의 기준.
- Q: Optimal 알고리즘을 실제로 쓰기 어려운 이유는 무엇인가요?
  - 포인트: 미래의 페이지 참조 순서를 알 수 없음.

# 헷갈리는 점 / 함정

- **"페이지 교체는 모든 Page Fault마다 일어난다"** - 빈 물리 프레임이 있으면 교체 없이 페이지를 올릴 수 있다.
- **"LRU는 실제로 최근 사용 시간을 정확히 모두 기록한다"** - 실제 시스템은 비용 때문에 Clock 같은 근사 방식을 사용할 수 있다.

# 관련 개념

- [가상 메모리](/operating-systems/virtual-memory.md)
- [캐시의 지역성](/operating-systems/cache-locality.md)
