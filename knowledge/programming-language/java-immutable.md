---
type: CS Concept
title: Java 불변 객체와 final
description: 불변 객체는 생성 이후 관찰 가능한 상태가 변하지 않는 객체다.
tags: [programming-language, java-immutable]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

불변 객체는 생성 이후 관찰 가능한 상태가 변하지 않는 객체다.

# 핵심 개념

- final 참조는 재대입을 막지만 참조 대상의 수정을 막지 않는다.
- private final 필드, 변경 메서드 제한, 가변 필드의 방어적 복사 등을 고려한다.
- String 결합 결과를 재대입해도 기존 문자열 자체는 변하지 않는다.
- 공유 객체의 예기치 않은 변경을 줄인다.

# 면접 단골 질문

- Q: final List에 add가 가능한 이유와 불변 객체 설계 조건은?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- final 필드만으로 깊은 불변성이 보장되지 않는다.

# 관련 개념

- [분야 인덱스](/programming-language/index.md)
