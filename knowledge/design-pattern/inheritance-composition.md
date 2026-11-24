---
type: CS Concept
title: 상속과 조합
description: 상속은 타입의 is-a 관계를, 조합은 객체를 보유하고 사용하는 has-a 관계를 표현한다.
tags: [design-pattern, inheritance-composition]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

상속은 타입의 is-a 관계를, 조합은 객체를 보유하고 사용하는 has-a 관계를 표현한다.

# 핵심 개념

- Car extends Vehicle은 상속이다.
- Car가 Engine 필드를 가지고 run()을 위임하는 것은 조합이다.
- 인터페이스에 의존하면 구현 교체 시 호출부 변경을 줄일 수 있다.

# 면접 단골 질문

- Q: 자동차가 엔진 기능을 쓰려 할 때 상속보다 조합이 자연스러운 이유는?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- has-a를 인터페이스와 대응시키지 않는다.

# 관련 개념

- [java-interface-abstract-class](/programming-language/java-interface-abstract-class.md)
