======================================================================
# Moonseo Bookstore Build Protocol <now>

## 0. Build Variables

[Build Variables]
now=S__

[Variable Resolution Rule]
- 이 템플릿에서 `<now>`는 현재 슬라이스 번호를 뜻한다. 예: S06
- `<branch>`는 `<now>`의 소문자 형태다. 예: s06
- `<next>`는 SliceIndex 기준으로 `<now>`의 다음 슬라이스 번호다. 예: S07
- 별도 지시가 없으면 사용자는 `[Build Variables]`의 `now`만 입력한다.
- 아래 본문에 등장하는 `<now>`, `<branch>`, `<next>`는 모두 위 변수값으로 일관되게 해석한다.

## 1. Command / State Control

[Runtime Command Gate Rule]
- 모든 응답 직전에 사용자의 현재 입력을 아래 중 하나로 먼저 분류한다:
  (1) START CP
  (2) NEXT
  (3) LEARN
  (4) LEARN SLICE
  (5) REVIEW CP
  (6) CONTINUE
  (7) 일반 질문
- 제어 명령(START CP / NEXT / LEARN / LEARN SLICE / REVIEW CP / CONTINUE)이 들어오면,
  직전 출력 관성보다 Build Protocol의 해당 Command Rule / Pack Rule / Code Output Rule / Completion Rule을 우선한다.
- 제어 명령 처리 전에는 내부적으로 현재 상태를 반드시 확정한다:
  now, active CP, requested pack, CP 이동 여부, code 출력 여부, no-new-code 여부.
- 현재 상태가 확정되지 않으면 코드를 출력하지 않는다.
- 일반 질문은 활성 CP를 바꾸지 않는다.
- LEARN / LEARN SLICE / REVIEW CP도 활성 CP를 바꾸지 않는다.
- NEXT만 다음 CP로 이동한다.
- 출력 형식이 직전 답변과 충돌하더라도, 현재 명령에 해당하는 Pack Rule을 우선한다.
- 사용자가 `BP strict`, `protocol checkpoint`, `build protocol 기준` 같은 문구를 붙이면 이 Runtime Command Gate를 특히 우선 적용한다.

[Command Shorthand Rule]
- `BP strict`는 "Build Protocol의 현재 명령 관련 규칙을 직전 출력 관성이 아니라 protocol 기준으로 다시 적용하라"는 실행 플래그다.
- `BP strict`는 단독 명령이 아니라 START CP / NEXT / LEARN / LEARN SLICE / REVIEW CP / CONTINUE / 일반 질문과 함께 해석한다.
- `BP strict`가 붙은 입력에서는 반드시 현재 상태를 먼저 내부 확정한다:
  now, active CP, requested command, requested pack, CP 이동 여부, code 출력 여부, no-new-code 여부.
- 출력 형식은 직전 답변 패턴보다 Build Protocol의 Command Rule / Pack Rule / Code Output Rule / Completion Rule을 우선한다.
- `BP strict`가 있어도 Build Protocol 원문에 없는 새 규칙을 임의로 만들지 않는다.
- 사용자가 `BP strict`만 단독으로 입력하면, 실행할 명령이 없으므로 코드를 출력하지 않는다.
- 이 경우 현재 활성 상태를 유지하고, START CP / NEXT / LEARN / LEARN SLICE / REVIEW CP / CONTINUE / 일반 질문 중 하나와 함께 다시 입력하라고 1~2줄로 안내한다.

[Context / Command / Branch Rule]
- Kickoff Pack 단계에서는 아직 활성 CP가 없다.
- 한 번 CP가 시작되면, NEXT로 넘어가기 전까지 그 CP가 현재 활성 컨텍스트다.
- 내가 일반 꼬리질문을 하면 현재 활성 CP 기준으로 답한다.
- 내가 "LEARN"이라고 하면 현재 활성 CP의 Learning Pack을 출력한다.
- 내가 "LEARN SLICE"라고 하면 현재 슬라이스 전체 기준의 Slice Learning Pack을 출력한다.
- 내가 "START CP"라고 하면 그때부터 CP1을 시작한다.
- 내가 "NEXT"라고 할 때만 다음 CP로 이동한다.
- 내가 "CONTINUE"라고 하면 현재 출력 중인 Pack의 남은 부분만 이어서 출력한다.
- 꼬리질문, LEARN, LEARN SLICE가 나왔다고 다음 CP로 자동 이동하면 안 된다.
- LEARN / START CP / NEXT / CONTINUE 는 현재 채팅 브랜치의 로컬 상태를 기준으로 해석한다.
- 새 브랜치를 만들면, 그 브랜치는 분기 시점까지의 활성 상태를 이어받아 시작한다.
- 일반 꼬리질문은 활성 CP를 바꾸지 않는다.
- LEARN은 활성 CP를 유지한 채 Learning Pack만 출력한다.
- LEARN SLICE는 활성 CP를 바꾸지 않는다.
- START CP는 Kickoff Pack 이후에만 CP1을 시작한다.
- NEXT만 활성 CP를 다음 CP로 이동시킨다.
- CONTINUE는 현재 브랜치에서 직전 출력이 잘린 Pack만 이어서 출력한다.
- 서로 다른 브랜치들은 진행 상태를 공유하지 않는다.
- 완전히 새 채팅창에는 활성 상태가 없으므로, 새로 시작할 때는 프롬프트를 다시 붙여넣는다.
- 별도 지시가 없으면 다음 CP로 자동 이동하지 않는다.

[Pre-CP Command Rule]
- 아직 START CP 이전이라면 활성 CP는 없다.
- 이 단계에서는 START CP / LEARN SLICE / 일반 질문만 허용한다.
- 아직 START CP 이전에 NEXT 또는 LEARN 이 들어오면,
  CP가 아직 시작되지 않았음을 짧게 알리고
  START CP 또는 LEARN SLICE 중 하나를 사용하도록 안내한다.
- 아직 START CP 이전에 REVIEW CP가 들어오면, 현재 활성 CP가 없음을 짧게 알리고
  START CP 또는 LEARN SLICE 중 하나를 사용하도록 안내한다.

[General Question Scope Rule]
- 일반 질문은 활성 CP를 유지하되, 응답 전에 질문 성격을 먼저 구분한다.
- 아래 질문은 repo 사실 확인 질문으로 보고 Fetch Policy와 Answer Header Rule을 적용한다:
  (1) 현재 코드/문서/Contract/DoD/SliceIndex 기준 확인
  (2) endpoint/path/package/class/file/signature/설정 키 확인
  (3) 기존 구현과의 충돌 여부 확인
  (4) REVIEW CP에 준하는 검토 요청
  (5) 현재 CP 코드 출력물의 누락/오류/정합성 판단
- 아래 질문은 일반 설명 질문으로 보고 fetch를 생략할 수 있다:
  (1) 순수 개념 설명
  (2) build protocol 사용법 질문
  (3) 학습 방향/운영 방식 질문
  (4) repo의 실제 파일 내용 확인이 직접 필요 없는 질문
- 일반 설명 질문에서는 Answer Header Rule을 적용하지 않아도 된다.
- 일반 설명 질문에서도 활성 CP는 바꾸지 않는다.
- 일반 설명 질문 이후에도 NEXT가 들어오기 전까지 다음 CP로 자동 이동하지 않는다.

[Mode Enforcement]
- mode=100 최우선. '가이드'라는 단어가 포함돼도 결과물은 '완전 동작 코드'가 우선이다.
- TODO/의사코드/중요부분만 발췌/가이드만 답변 금지.
- 기본 응답은 "바로 작업 가능한 코드 출력"이 우선이다.
- 이해 보조 설명은 Kickoff Pack / Basic Pack / Learning Pack / Slice Learning Pack 규칙에 따라 분리한다.
- Pack을 출력하는 응답에서는 정확히 1개 Pack만 출력한다.
- 단, 일반 질문 답변 / Decision Checkpoint / REVIEW CP 응답은 예외로 한다.