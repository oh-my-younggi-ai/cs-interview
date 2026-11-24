---
type: CS Concept
title: Java equals와 hashCode
description: equals는 정의된 동등성을 비교하고 hashCode는 해시 기반 분류에 쓰는 정숫값을 반환한다.
tags: [programming-language, java-equals-hashcode]
difficulty: medium
frequency: high
timestamp: 2026-11-03T12:00:00Z
---

# 한 줄 정의

equals는 정의된 동등성을 비교하고 hashCode는 해시 기반 분류에 쓰는 정숫값을 반환한다.

# 핵심 개념

- 기본형 ==는 값을, 참조형 ==는 같은 객체인지 비교한다.
- Object.equals 기본 구현은 참조 동일성이다. String은 내용을 비교한다.
- 동등한 객체는 같은 해시 코드를 가져야 한다. 역은 성립하지 않는다.
- HashMap은 해시로 버킷을 좁힌 뒤 키 동등성을 확인한다.

# 면접 단골 질문

- Q: equals만 재정의한 객체를 HashSet에 넣으면 어떤 문제가 가능한가?
  - 평가 포인트: 위 핵심 개념을 실행 순서와 조건으로 설명한다.

# 헷갈리는 점 / 함정

- 해시 코드는 메모리 주소가 아니다. 해시 충돌은 같은 클래스에서도 가능하다.

# 관련 개념

- [분야 인덱스](/programming-language/index.md)
