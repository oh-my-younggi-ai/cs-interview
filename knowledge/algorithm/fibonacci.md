---
type: CS Concept
title: 피보나치 구현과 중복 계산
description: 피보나치 수열은 F(0)=0, F(1)=1이며 n≥2에서 F(n)=F(n-1)+F(n-2)로 정의된다.
tags: [algorithm, interview]
difficulty: medium
frequency: high
timestamp: 2026-10-10T00:00:00Z
---

# 한 줄 정의

피보나치 수열은 F(0)=0, F(1)=1이며 n≥2에서 F(n)=F(n-1)+F(n-2)로 정의된다.

# 핵심 개념

- 기본 재귀는 정의를 직접 옮기지만 같은 하위 문제를 반복 계산한다. 시간 Θ(φⁿ), 스택 공간 O(n)이며 O(2ⁿ)은 느슨한 상한이다.
- 메모이제이션은 계산한 F(k)를 저장한다. 각 상태를 한 번 계산하므로 시간 O(n), 저장 공간과 호출 스택 O(n)이다.
- 바텀업 배열은 작은 값부터 채운다. 시간 O(n), 보조 공간 O(n)이다.
- 직전 두 값만 유지하는 반복은 시간 O(n), 보조 공간 O(1)이다. 아래 분석은 고정 크기 정수의 덧셈 비용을 O(1)로 가정한다.
- Java long에서 F(92)는 표현할 수 있고 F(93)은 범위를 초과한다. 큰 입력에는 BigInteger가 필요하며 비트 수에 따른 연산 비용도 고려한다.

```java
static long fibonacci(int n) {
    if (n < 0 || n > 92) {
        throw new IllegalArgumentException("n must be between 0 and 92");
    }
    if (n < 2) {
        return n;
    }
    long previous = 0;
    long current = 1;
    for (int i = 2; i <= n; i++) {
        long next = previous + current;
        previous = current;
        current = next;
    }
    return current;
}
```

- DP의 핵심은 겹치는 하위 문제의 결과를 재사용하는 것이다. 이 예에서는 상태 F(k), 초기값, 점화식, 계산 순서를 설명한다.

# 면접 단골 질문

- Q: 피보나치 재귀를 반복으로 바꾸면 시간과 공간이 어떻게 달라지나요?
  - 포인트: 중복 계산 제거, 상태 수 n, 직전 두 상태만 보존하는 이유를 설명한다.

# 헷갈리는 점 / 함정

- 메모이제이션은 재귀 깊이도 O(1)로 만드는 것이 아니다. 정수 오버플로를 별도로 확인한다.

# 관련 개념

- [재귀와 호출 스택](/algorithm/recursion.md)
- [시간 복잡도와 Big-O](/algorithm/time-complexity.md)
- [공간 복잡도](/algorithm/space-complexity.md)
