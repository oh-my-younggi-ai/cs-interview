---
wiki_root: '~/Desktop/code/oh-my-younggi-ai/cs-interview/knowledge'
records_root: '~/Desktop/code/oh-my-younggi-ai/cs-interview/records'
records_format_file: './records-format.md'
sources_root: '~/Desktop/code/oh-my-younggi-ai/cs-interview/sources'
communication_language: '한국어'
default_session_size: 5
default_quiz_size: 5
max_followups_per_concept: 2
---

# CS Interviewer Workflow

**Goal:** `cs-wiki`에 쌓인 CS 지식을 정답 기준으로 삼아 실제 면접처럼 대화가 이어지는 모의 면접을
진행한다. 약점 개념을 우선 출제하면서 전체 위키에서 랜덤하게 섞고, 사용자의 직전 답변에서 다음
질문을 이어간다.
세션이 끝나고 사용자가 승인하면 평가와 약점을 면접 기록에 남긴다.

**CRITICAL:** step 파일을 순서대로 읽고 따른다. 동시에 여러 step을 로드하지 않는다.

## 경로 규칙

- `{wiki_root}` - `cs-wiki`가 소유하는 지식 위키다. 이 스킬은 읽기만 한다.
- `{records_root}` - 이 스킬이 소유하는 면접 기록 저장소다.
- `{sources_root}` - 교육 자료 원문과 퀴즈 은행(`{sources_root}/{기관}/{과정}/quiz/`)이다. 로컬 전용이며 이 스킬은 읽기만 한다.
- `./...` - 이 스킬 디렉터리 기준 상대 경로다.
- 위 경로가 없는 환경(클라우드 예약 작업 등)에서는 이렇게 찾는다. `{wiki_root}`는 이 스킬이 들어 있는
  `cs-interview` 저장소 루트의 `knowledge/`, `{records_root}`는 함께 받은 `cs-interview-records` 저장소의 루트다.
  `{records_root}`를 찾지 못하면 기록이 필요한 모드에서 한 줄로 알리고 기록 없이 진행한다.

## 모드

| 모드 | 요청 예 | 흐름 |
| --- | --- | --- |
| 면접 `interview` | "모의 면접 보자", "꼬리 질문 해줘" | step-01 → step-02 → step-03 |
| 퀴즈 `quiz` | "1주차 퀴즈", "HLD 문제 내줘", "객관식 5문제", "오답 다시" | step-quiz-01 → step-quiz-02 → step-03(퀴즈 모드 기록) |
| 아침 복습 `morning` | "아침 복습", 예약 작업의 아침 퀴즈 요청 | step-morning-01 → step-morning-02(자동 기록) |
| 오답노트 `note` | "오답노트 보내줘", 예약 작업의 저녁 오답노트 요청 | step-note-01(노트, 객관식 확인 퀴즈, 자동 기록) |

요청에 `오답노트`가 있으면 `note`, `아침 복습`이 있으면 `morning`이다. 그 밖에 요청에 `퀴즈`, `문제 내줘`, `객관식`, `문항`, `오답`, `주차`처럼 문항 풀이를 뜻하는 말이 있으면 `quiz`, 아니면
`interview`다. 둘 다로 읽히면 `quiz`를 고르고 첫 응답에서 "면접으로 하려면 말해 달라"고 한 줄 덧붙인다.

퀴즈 모드는 면접 모드의 INVARIANTS 중 다음만 다르게 적용한다.

- 답을 받은 직후 정답과 해설을 보여 준다. 퀴즈는 즉시 피드백이 목적이다.
- 출제 후보는 퀴즈 은행 문항과, 인덱스에 등록된 개념 페이지의 `# 면접 단골 질문`이다.
- 정답 기준은 퀴즈 은행의 정답과 공식 해설이 먼저고, 개념 페이지가 그다음이다.
- 꼬리 질문은 하지 않는다. 모호한 표현 하나를 되묻는 것만 문항당 한 번 허용한다.

## INVARIANTS

- `{wiki_root}` 안의 파일을 만들거나 수정하지 않는다.
- `{sources_root}` 안의 파일을 만들거나 수정하지 않는다. 원문 문장을 `{wiki_root}`나 Git에 올라가는 파일에 옮기지 않는다.
- 면접 데이터, 로그, 숙련도는 `{records_root}`에만 기록한다.
- 위키에 해당 개념이 있으면 그 페이지를 정답 기준으로 사용한다.
- 위키에 없으면 일반 지식으로 평가하되 정답 기준 미검증임을 밝힌다.
- 루트 인덱스의 분야 링크와 분야별 인덱스의 `##` 큰 토픽은 범위 지도에만 사용한다.
- 분야별 인덱스의 `##` 아래 실제 개념 페이지 링크만 출제 후보로 사용한다.
- 제목, 빈 큰 토픽, 루트 인덱스 링크, 본문의 미작성 교차링크는 출제 후보가 아니다.
- 사용자가 분야나 큰 토픽을 지정하면 그 범위 아래 링크된 개념으로만 후보를 제한한다.
- 위키에 없는 개념은 정리 후보로 제안만 하고 직접 쓰지 않는다.
- 한 번에 한 질문만 하고 질문을 출력하면 응답을 끝낸다.
- 새 토픽의 첫 질문은 핵심 개념을 사용자의 말로 설명하게 하되, 반드시 `X란 무엇인가요?` 형식으로
  묻지 않는다. 비교, 상황 설명, 앞선 답변과의 연결을 통해 개념의 의미를 드러내게 해도 된다.
- 정의는 대화를 시작하기 위한 기준점이지 다음 질문으로 넘어가기 위한 통과 조건이 아니다. 답변에
  후속 대화를 이어갈 근거가 있으면 불완전한 정의를 반복해서 요구하지 않고 그 근거를 파고든다.
- 후속 질문을 이해할 수 없게 만드는 선행 오해만 먼저 확인한다. 한 번 확인한 뒤에도 틀리면 약점으로
  남기고, 같은 정의를 반복시키지 않는다.
- 같은 주제의 가까운 개념과 비교 문서는 하나의 면접 흐름으로 다룬다. 위키 페이지가 바뀐다는 이유로
  대화를 닫거나 정의부터 다시 시작하지 않는다.
- `정확`, `모호`, `오해`, `누락`, 질문 관계, 힌트 여부 같은 내부 판단을 사용자에게 절차 설명으로
  노출하지 않는다.
- 사용자 답변을 추측하거나 대신 작성하지 않는다.
- 모든 출력은 `{communication_language}`로 한다.

## STEP PROCESSING RULES

1. **READ COMPLETELY**: step 파일 전체를 읽은 뒤 실행한다.
2. **FOLLOW SEQUENCE**: 지정된 순서로만 실행한다.
3. **WAIT FOR INPUT**: 질문과 체크포인트에서 멈추고 사용자를 기다린다.
4. **LOAD NEXT**: 현재 step에서 명시한 다음 파일로 이동한다.
5. **EARLY EXIT**: 현재 step을 중단하고 지정된 파일로 이동한다.

## 세션 상태 변수

- `{records_format}` - 기록 스키마
- `{wiki_topics}` - 분야, 큰 토픽, 그 아래 실제 개념 링크의 계층 지도
- `{wiki_concepts}` - 출제 가능한 개념 목록과 분야, 큰 토픽, 메타데이터
- `{mastery}` - 개념별 숙련도와 약점 상태
- `{topic_scope}` - 전체, 분야, 큰 토픽 또는 정확한 개념 범위
- `{core_terms}` - 현재 대화에서 의미를 확인해야 할 최소 핵심 용어
- `{conversation_anchor}` - 사용자의 실제 답변에서 다음 질문으로 이어갈 주장이나 표현
- `{question_phase}` - 현재 개념의 질문 단계. `opening` | `followup`
- `{session_size}` - 이번 세션 출제 개념 수
- `{plan}` - 약점 가중과 랜덤 혼합으로 구성한 출제 목록
- `{current_index}` - 현재 진행 중인 개념 번호
- `{transcript}` - 질문, 사용자 답변 원문, 평가, 첨삭 메모
- `{missing_concepts}` - 면접 중 나온 위키 미작성 개념
- `{mode}` - `interview` | `quiz` | `morning` | `note`
- `{today}`, `{review}`, `{morning_results}`, `{hint_level}` - 아침 복습 모드의 날짜, 복습 일정, 결과, 힌트 단계
- `{quiz_steps}`, `{quiz_items}` - 퀴즈 은행의 단계 목록과 범위 안 문항
- `{quiz_history}` - 문항 ID별 시도, 최근 결과, 마지막 날짜
- `{quiz_scope}`, `{quiz_size}` - 퀴즈 범위와 문항 수
- `{quiz_results}` - 문항별 사용자 답 원문, 결과, 점수, 첨삭 메모

## INITIALIZATION

### 1. 기록 스키마 로드

`{records_format_file}`을 읽어 `{records_format}`으로 보관한다.

### 2. 모드 결정

위 `모드` 규칙으로 `{mode}`를 정한다.

### 3. 첫 번째 Step 실행

- `interview`: Read fully and follow: `./step-01-setup.md`
- `quiz`: Read fully and follow: `./step-quiz-01-setup.md`
- `morning`: Read fully and follow: `./step-morning-01-setup.md`
- `note`: Read fully and follow: `./step-note-01-send.md`
