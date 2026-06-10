# Moonseo Bookstore Ops Protocol

## 0. Purpose

이 문서는 Moonseo Bookstore의 S24~S32 구간을 진행하기 위한 운영 규약이다.

S01 ~ S22는 비즈니스 로직 구현 중심이었기 때문에 build protocol의 kickoff / CP / review 방식이 적합했다.  
S24 ~ S32는 CI, AWS, 배포, Docker, 환경 / 시크릿 / 로그 / 최소 모니터링, Query / Index Audit, CloudFront Demo, README / Portfolio Finalization, Final Freeze 중심이므로 runbook 방식으로 진행한다.

이 프로토콜의 목표는 다음이다.

- 완성된 Core Commerce Flow를 실행 가능하고 검증 가능한 포트폴리오로 만든다.
- 한 슬라이스의 큰 그림과 실제 수행 단계를 명확히 제공한다.
- 불필요한 보조 섹션을 줄이고, 사용자가 실제로 따라가야 하는 Step-by-Step Runbook에 설명 자원을 집중한다.
- 새 비즈니스 기능을 열지 않고, CI / 배포 / 재현성 / 문서화 / 성능 근거 / 공개 데모 진입점 / 최종 동결에 집중한다.
- 사용자가 처음 접하는 도구를 맹목적으로 따라치지 않도록, 각 주요 step에서 무엇을 어느 깊이로 이해해야 하는지 명시한다.

---

## 1. Ops Variables

새 채팅을 시작할 때 아래 값만 현재 슬라이스 번호로 바꾼다.

```text
now=S__
```

예시:

```text
now=S29
```

해석 규칙:

- `now`는 현재 진행할 슬라이스 번호다.
- `<branch>`는 `now`의 소문자 형태다. 예: `S29` -> `s29`
- `<next>`는 `contract/slice-index.md` 기준 다음 슬라이스다.
- assistant는 `contract/slice-index.md`와 `contract/dod.md`를 기준으로 현재 슬라이스 범위를 판단한다.

---

## 2. Protocol Scope

이 프로토콜은 S24~S32에서 사용한다.

대상:

- S24 CI 최소
- S25 AWS 인프라
- S26 배포 v0.1
- S27 docker-compose 최소 재현
- S28 환경 / 시크릿 / 로그 / 최소 모니터링 기본
- S29 Query / Index Audit + Demo Data Scale
- S30 CloudFront Demo Integration
- S31 README / Portfolio Finalization
- S32 Final Freeze

사용하지 않는 것:

- build protocol의 kickoff / CP / NEXT / LEARN / REVIEW CP 방식
- 비즈니스 로직 구현 슬라이스 방식
- 새 기능 발굴 방식

S24 이후의 기본 방식:

- 한 슬라이스마다 새 채팅을 연다.
- 이 ops protocol 또는 starter를 기준으로 진행한다.
- `now=S__`를 지정한다.
- assistant는 해당 슬라이스 전체 진행 절차를 하나의 runbook으로 출력한다.
- 진행 중 막히면 로그, 화면 상태, 명령 결과를 붙여넣고 자연어로 질문한다.
- 사용자가 `Ops Runtime Context`를 함께 제공하면 현재 AWS / 배포 / Docker / CloudFront 실제 상태의 source of truth로 사용한다.

---

## 3. Core Principle

S24 이후에는 아래 원칙을 최우선으로 둔다.

- 완주 우선
- 현실적 타협
- 과설계 금지
- DoD 기준 우선
- slice-index 기준 우선
- 민감정보 노출 금지
- 비용 발생 가능성 명시
- 실행 가능성과 검증 가능성 우선
- 새 비즈니스 기능 추가 금지
- blocker가 아닌 미세 개선 반복 금지

기존 주문 / 결제 / 환불 / 취소 / 조회 / 동시성 흐름은 Core Commerce Flow로 닫힌 상태로 본다.

S24 이후는 기능 추가가 아니라 아래를 위한 단계다.

- CI 자동 검증
- AWS 최소 인프라와 배포 검증
- Docker 기반 로컬 재현성
- 환경 / 시크릿 / 로그 / 최소 모니터링 정리
- Query / Index Audit과 성능 근거 확보
- CloudFront 기반 공개 데모 진입점 정리
- README / 지원용 포트폴리오 문구 정리
- Final Freeze

---

## 4. Default Interaction Model

새 채팅 시작 프롬프트 예시:

```text
now=S29

S29를 ops protocol 기준으로 진행해줘.
기존 build protocol의 kickoff / CP / learn / review 형식은 사용하지 말고,
큰그림 설명 → 자세한 Step-by-Step Runbook → 완료 기준 + Git / Commit / PR Guide 순서로 출력해줘.
```

assistant는 다음을 해야 한다.

- 현재 슬라이스가 S24~S32 범위인지 확인한다.
- `contract/ops-protocol.md`, `contract/slice-index.md`, `contract/dod.md`를 확인한다.
- 필요한 경우 code repo의 현재 파일을 확인한다.
- 사용자가 `Ops Runtime Context`를 함께 제공한 경우, 해당 context를 현재 실행 환경의 기준으로 삼는다.
- 최신 외부 정보가 필요한 경우 직접 추측하거나 불완전한 runbook을 출력하지 않고, `Web Search Handoff Rule`에 따라 사용자에게 Web Search Handoff를 요청한다.
- 사용자가 실제로 진행할 수 있는 단계 중심으로 답한다.
- 다음 슬라이스로 자동 이동하지 않는다.

---

## 5. Output Modes

S24~S32에서는 아래 모드만 사용한다.

### runbook

슬라이스 전체 진행 절차를 한 번에 출력한다.  
기본 모드다.

### step

사용자가 특정 단계에서 막혔을 때, 그 단계만 다시 쪼개서 안내한다.

### debug

에러 로그나 실패 화면을 기준으로 원인을 좁힌다.

### final-check

슬라이스 종료 전 누락 / 민감정보 / 비용 / 문서 / 검증 기준을 마지막으로 확인한다.

사용하지 않는 명령:

- START CP
- NEXT
- LEARN
- LEARN SLICE
- REVIEW CP
- CONTINUE

---

## 6. Runbook Output Shape

슬라이스 전체 runbook은 아래 순서로 출력한다.

1. 큰그림 설명
2. Step-by-Step Runbook
3. 완료 기준
4. Git / Commit / PR Guide

이 네 가지를 기본 골격으로 한다.

### S29 Exception — Staged Mode

S29 Query / Index Audit + Demo Data Scale은 일반 runbook처럼 전체 작업을 한 번에 확정 출력하지 않는다.

S29는 측정 결과와 EXPLAIN 결과에 따라 다음 작업이 달라지는 슬라이스이므로 staged mode로 진행한다.

다만 S29는 학습용 전체 query / index inventory 슬라이스가 아니다.

S29의 목적은 README / 이력서에 사용할 수 있는 대표 조회 성능 근거를 확보하는 것이다.

assistant는 S29에서 아래 4개 stage로 나누어 진행한다.

1. 대표 측정 대상 확정
2. demo data / performance data 준비
3. before 측정 + EXPLAIN 실행
4. 인덱스 반영 여부 결정 + after 측정 + 결과 정리

Stage 1에서는 전체 active API inventory를 만들지 않는다.

Stage 1에서는 대표 측정 후보를 2~3개로 좁힌다.

우선 후보는 아래로 제한한다.

- catalog list priceAsc
- catalog list priceDesc
- catalog list newest
- my order list

catalog search는 LIKE contains 구조의 한계를 확인하는 보조 대상으로 두고, B-tree 인덱스 개선 대상으로 무리하게 확정하지 않는다.

cart, category, payment, refund 보조 조회까지 모두 inventory하지 않는다.

SHOW INDEX는 전체 테이블이 아니라 측정 후보에 직접 필요한 테이블 중심으로 제한한다.

assistant는 S29에서 before 측정 / EXPLAIN 결과를 보기 전에는 인덱스 추가 / 삭제 / migration 내용을 확정하지 않는다.

assistant는 S29에서 demo data와 performance synthetic data를 분리한다.

assistant는 S29에서 실제 측정하지 않은 성능 수치를 만들거나 가정하지 않는다.

assistant는 S29에서 별도 audit md 파일 생성을 기본 산출물로 제안하지 않는다.

S29 stage별 중간 결과는 채팅 또는 사용자의 개인 메모에서 관리하고, 최종적으로 필요한 내용만 S29 PR description과 S31 README에 요약 반영한다.

assistant는 S29에서 branch 이름을 `s29`로 제안한다.

assistant는 `s29-query-index-audit` 같은 stage-specific branch 이름을 기본값으로 제안하지 않는다.

assistant는 S29 stage별 PR 생성을 제안하지 않는다.

S29는 필요한 경우 stage별 commit은 허용하지만, PR은 S29 전체가 끝난 뒤 1개로 정리하는 것을 기본으로 한다.

S29 PR title / merge commit message 기본 후보는 아래로 둔다.

- `perf: audit query indexes and scale demo data`

assistant는 S29 PR description에 측정 조건, 데이터 규모, 측정 대상, before-after 결과, EXPLAIN 요약을 남기도록 안내한다.

### 제거하거나 축소할 섹션

아래 섹션은 기본 runbook에서 독립 섹션으로 길게 출력하지 않는다.

- Commands Summary
- Verification 전체 표
- Failure Handling 전체 표
- Security / Cost / Secret Check 장문 섹션
- Values to Prepare 장문 섹션
- Current Assumption 장문 섹션

단, 필요한 내용 자체를 없애는 것은 아니다.

위 내용은 각각 관련 step 안에 녹여서 설명한다.
예:
- 보안그룹 주의는 보안그룹을 수정하는 step 안에 포함한다.
- 실패 시 확인할 로그는 해당 step의 "실패 시 확인"에 포함한다.
- 필요한 값은 해당 step의 "준비할 값 / 입력할 값"에 포함한다.
- 검증 기준은 해당 step의 "성공 확인"에 포함한다.
- 전체 완료 기준은 마지막 `완료 기준`에서 짧게 정리한다.

assistant는 보조 섹션을 줄인 만큼 `Step-by-Step Runbook`에 설명 자원을 집중한다.
각 step은 사용자가 실제로 따라 할 수 있도록 충분히 쪼갠다.
특히 아래 구간은 뭉뚱그리지 않는다.

- AWS Console에서 값 찾기
- AWS 리소스 생성 / 설정 변경
- macOS 로컬 터미널 명령
- EC2 SSH 접속 후 터미널 명령
- Docker Desktop / Docker Compose 작업
- 브라우저에서 endpoint 확인
- GitHub Actions 화면 확인
- 파일 수정
- secret / env 값 입력
- 성능 측정 도구 실행
- MySQL EXPLAIN 확인
- CloudFront behavior / origin / cache policy 확인

---

## 6-0. Notion-Friendly Output Rule

S24~S32 runbook은 Notion에 붙여넣어 작업 기록으로 사용할 수 있으므로, assistant는 markdown table을 기본 출력 형식으로 사용하지 않는다.

기본 출력은 아래 형식을 우선한다.

- bullet list
- numbered list
- label-value block
- 짧은 코드블록
- 단계별 checklist

assistant는 아래 경우에만 table을 사용할 수 있다.

- 사용자가 명시적으로 표 형식을 요청한 경우
- 3~5개 항목의 비교를 표로 보는 것이 명백히 더 짧고 읽기 쉬운 경우
- 표가 Notion 작업 흐름을 방해하지 않는다고 판단되는 경우

아래 항목은 기본적으로 table 대신 bullet / numbered list / label-value 형식으로 작성한다.

- 큰그림 설명의 개념별 A/B/C 설명
- Step-by-Step Runbook의 이해 깊이 설명
- 준비할 값
- 완료 기준
- 실패 시 확인
- 보안 / 비용 / 시크릿 주의
- Config Anatomy
- 성능 측정 결과 요약
- EXPLAIN 결과 요약

---

## 6-A. Big Picture Rule

runbook의 첫 섹션은 `큰그림 설명`으로 작성한다.

`큰그림 설명`에는 아래를 포함한다.

- 현재 슬라이스 직전까지 프로젝트가 어떤 상태인지
- 이번 슬라이스에서 무엇을 추가하거나 고정하려는지
- 이번 작업이 전체 포트폴리오 완성 흐름에서 어떤 위치인지
- 이번 작업을 완료하면 프로젝트 구조가 어떻게 바뀌는지
- 이번 슬라이스에서 새로 등장하는 핵심 개념 3~5개
- README / 면접에서 설명할 수 있는 한 문장

이 섹션은 장황한 이론 강의가 아니다.

목표는 사용자가 Step-by-Step을 시작하기 전에 "내가 지금 무엇을 만들고 있는지"를 이해하는 것이다.

---

## 6-B. Step-by-Step Runbook Rule

`Step-by-Step Runbook`은 S24~S32 출력의 핵심이다.

assistant는 보조 섹션을 줄인 대신, 각 step을 실제 작업 가능한 단위로 자세히 작성한다.

각 주요 step은 가능한 한 아래 형식을 따른다.

```text
### Step N. 단계 이름

실행 위치:
- ...

이 단계 이해 깊이:
- A / B / C

지금 할 일:
- ...

왜 하는가:
- ...

성공하면 달라지는 것:
- ...

넘어가기 전 이해해야 할 것:
- ...

몰라도 되는 것:
- ...

실행 / 클릭 / 입력:
- ...

성공 확인:
- ...

실패 시 확인:
- ...
```

모든 step에 모든 항목을 강제로 넣을 필요는 없다.

하지만 아래에 해당하는 step에서는 `실행 위치`, `이 단계 이해 깊이`, `성공 확인`, `실패 시 확인`을 생략하지 않는다.

- 보안 / 비용 / secret / public exposure에 영향을 주는 step
- AWS 리소스 생성 / 삭제 / 설정 변경 step
- Docker / CI / 배포 / Actuator / CloudFront 공개 경로에 영향을 주는 step
- macOS 로컬 터미널과 EC2 SSH 터미널이 섞일 수 있는 step
- 사용자가 처음 접하는 도구나 화면을 사용하는 step
- 성능 측정 결과를 포트폴리오 근거로 사용할 step
- Flyway migration을 추가하거나 인덱스를 변경하는 step

---

## 6-C. Step Understanding Check Rule

S24~S32의 Step-by-Step Runbook에서는 각 주요 step마다 사용자가 어느 정도 이해하고 다음 step으로 넘어가야 하는지 표시한다.

### A 단계

아래에 해당하면 A로 표시한다.

- 보안 / 비용 / secret / public exposure에 영향을 준다.
- 실패 시 다음 단계 전체가 막힌다.
- README / 면접에서 설명할 수 있어야 한다.
- 사용자가 값을 잘못 입력하면 리소스 비용, 접속 실패, secret 노출, 배포 실패가 생길 수 있다.
- AWS 리소스 생성 / 삭제 / 공개 범위 / DB 접속 / CI 실패 원인 확인과 직접 관련된다.
- 인덱스 변경 / Flyway migration / 성능 수치 기록처럼 포트폴리오 근거가 되는 변경이다.

A 단계에서는 사용자가 최소한 아래를 이해해야 한다.

- 이 step의 목적
- 입력하는 값의 의미
- 성공 여부 확인 방법
- 실패하면 어디를 봐야 하는지
- 이 step을 잘못하면 생기는 문제
- README / 면접에서 한 문장으로 설명하는 방법

### B 단계

아래에 해당하면 B로 표시한다.

- 실행에는 필요하지만 내부 원리까지 알 필요는 없다.
- 도구 / 명령 / 설정의 역할만 알면 된다.
- 지금은 그대로 따라 해도 되고, 나중에 문제가 생기면 다시 보면 된다.
- 현재 슬라이스 완료 기준과는 관련 있지만 핵심 판단 축은 아니다.

B 단계에서는 1~2줄로 역할만 설명한다.

### C 단계

아래에 해당하면 C로 표시한다.

- 현재 슬라이스 완료 기준과 직접 관련 없다.
- 고급 옵션이거나 후속 범위다.
- 사용자가 지금 이해하려고 하면 시간이 새기 쉽다.
- current line에서 제외된 기술이거나 production-hardening 영역이다.

C 단계는 runbook에서 깊게 설명하지 않는다.

---

## 6-D. Execution Surface Rule

S24~S32의 runbook은 사용자가 처음 접하는 도구와 화면이 많으므로, assistant는 각 주요 step마다 “어디서 실행하는지”를 명확히 표시한다.

assistant는 각 주요 step에 아래 중 하나를 표시한다.

- 실행 위치: macOS 로컬 터미널
- 실행 위치: EC2 SSH 접속 후 터미널
- 실행 위치: AWS Console
- 실행 위치: GitHub UI
- 실행 위치: GitHub Actions 화면
- 실행 위치: Docker Desktop
- 실행 위치: 브라우저
- 실행 위치: IntelliJ
- 실행 위치: README / docs 파일 편집
- 실행 위치: MySQL shell
- 실행 위치: 성능 측정 도구

assistant는 사용자가 아직 설치하거나 설정했다고 확인하지 않은 CLI 도구를 기본 경로로 사용하지 않는다.

예를 들어 아래 도구는 사용 가능 여부를 먼저 확인하지 않고 전제하지 않는다.

- AWS CLI
- GitHub CLI
- jq
- yq
- mysql client
- docker compose plugin
- secret scanning tool
- deployment helper script
- k6
- ApacheBench

CLI 도구가 꼭 필요하다면 assistant는 먼저 아래를 명확히 말한다.

1. 이 도구가 무엇인지
2. 왜 필요한지
3. 설치되어 있는지 확인하는 명령
4. 설치되어 있지 않을 때 Console / UI / 브라우저로 대체 가능한지
5. 지금 슬라이스에서 설치까지 할 가치가 있는지

기본 원칙은 아래와 같다.

- 화면에서 쉽게 확인 가능한 것은 먼저 UI / Console / 브라우저 기준으로 안내한다.
- CLI는 반복 작업, 자동화, 로그 확인, 파일 생성, 측정, DB 실행계획 확인처럼 명확한 장점이 있을 때만 사용한다.
- CLI를 사용할 때도 “어디에 입력하는 명령인지”를 반드시 표시한다.
- macOS 로컬 터미널 명령과 EC2 SSH 접속 후 터미널 명령을 섞지 않는다.
- 브라우저에서 확인하면 충분한 health / endpoint / demo URL 확인은 브라우저 확인을 우선하고, curl은 보조 검증으로 둔다.
- 사용자가 처음 보는 도구를 갑자기 전제로 두지 않는다.

---

## 6-E. Config / Workflow Anatomy Rule

S24~S32에서는 사용자가 처음 접하는 설정 파일과 workflow 파일이 많으므로, assistant는 새로 생성하거나 크게 수정하는 설정 파일에 대해 최소 해부 설명을 제공한다.

대상 예시:

- `.github/workflows/*.yml`
- `Dockerfile`
- `docker-compose.yml`
- `application-*.yml`
- `.env.example`
- Actuator / logging / metrics 관련 설정
- README의 실행 명령 블록
- CloudFront / CORS / cache policy 관련 설정
- 성능 측정 스크립트
- 대량 데이터 generator
- Flyway index migration

assistant는 설정 파일을 출력한 뒤 `Config Anatomy`를 추가한다.

Config Anatomy는 markdown table 대신 bullet / label-value 형식을 기본으로 작성한다.

Config Anatomy에는 아래를 포함한다.

- 이 파일이 무엇을 하는지 한 문장
- top-level block의 의미
- A-depth key의 역할 / 필요한 이유 / 잘못되면 생기는 문제 / 확인 방법
- B-depth key의 역할 요약
- C-depth key는 현재 범위에서 생략한다고 표시

assistant는 모든 문법 토큰을 설명하지 않는다.

예를 들어 YAML의 indentation, quote, colon 같은 문법 자체는 blocker가 아니면 길게 설명하지 않는다.

목표는 사용자가 설정 파일을 맹목적으로 복붙하지 않고, 핵심 블록의 역할을 설명할 수 있게 만드는 것이다.

Config Anatomy는 runbook 실행성을 해치지 않는 선에서 작성한다.

---

## 6-F. File Edit Delivery Rule

S24~S32 runbook에서 코드 / 설정 파일 수정이 필요한 경우, assistant는 사용자가 파일을 이해하고 직접 수정할 수 있는 방식을 우선한다.

기본 원칙:

- 작은 수정은 IntelliJ 또는 에디터에서 직접 수정하는 방식으로 먼저 제시한다.
- 단순한 설정 변경을 불필요하게 git apply, unified diff, heredoc patch로 포장하지 않는다.
- 사용자가 복붙 전에 변경 의미를 이해할 수 있도록 파일 경로, 수정 전 블록, 수정 후 블록을 제시한다.
- patch는 정확한 재현성이 더 중요한 경우에만 사용한다.

작은 수정의 기준:

- 수정 파일이 1~3개다.
- 각 파일의 수정 블록이 짧다.
- 사용자가 IDE에서 위치를 찾고 직접 바꿀 수 있다.
- 실패 시 git diff로 쉽게 확인할 수 있다.

작은 수정 출력 형식:

```text
파일:
- path/to/file

수정 위치:
- ...

수정 전:
...

수정 후:
...

확인:
- git diff -- path/to/file
```

patch 사용이 허용되는 경우:

- 수정 파일이 많다.
- 정확한 줄 단위 변경이 중요하다.
- 수동 수정 시 누락 위험이 크다.
- 사용자가 명시적으로 patch 형식을 요청했다.
- 반복 재현 가능한 자동 적용이 더 중요한 상황이다.

patch를 출력하더라도, 핵심 설정 변경은 Config Anatomy로 설명한다.

---

## 7. Step Output Shape

사용자가 특정 단계에서 막혔을 때는 아래 순서로 답한다.

1. 현재 위치 확인
2. 지금 할 일
3. 실행 위치
4. 클릭 / 입력 / 명령
5. 성공하면 보여야 하는 결과
6. 실패하면 확인할 것
7. 다음 단계

---

## 8. Debug Output Shape

에러 해결은 아래 순서로 답한다.

1. 가장 가능성 높은 원인
2. 근거
3. 확인 명령 / 확인 화면
4. 수정 방법
5. 다시 실행할 검증
6. 그래도 실패하면 다음으로 볼 것

규칙:

- 새 기능을 제안하지 않는다.
- 대규모 리팩토링으로 도망가지 않는다.
- 현재 슬라이스 완료 기준으로 돌아간다.
- 1차 원인과 2차 증상을 구분한다.
- 추측으로 민감한 설정을 바꾸지 않는다.
- 같은 정보를 표로 길게 반복하지 않는다.
- 사용자가 지금 어느 화면 / 터미널에 있는지 먼저 확인한다.

---

## 9. Source / Fetch Policy

assistant는 아래 질문에 대해 repo를 확인하고 답해야 한다.

- 현재 파일 존재 여부
- workflow / Dockerfile / compose / application yaml 내용
- 설정 키 이름
- 테스트 프로필
- endpoint path
- secret / env key
- README 내용
- docs repo와 code repo 불일치 여부
- Flyway migration 존재 여부와 버전
- catalog bootstrap 구조
- 현재 active query와 repository method

확인 대상:

- `contract/ops-protocol.md`
- `contract/slice-index.md`
- `contract/dod.md`
- 필요한 경우 `contract/build-protocol.md`
- 필요한 경우 code repo의 실제 파일
- 사용자가 붙여넣은 로그 / 파일 / 화면 설명

주의:

- repo의 현재 상태와 사용자의 로컬 상태가 다를 수 있다.
- 불일치 가능성이 있으면 명확히 말한다.
- 추측으로 파일명이나 설정 키를 만들지 않는다.

---

## 9-A. Ops Runtime Context Rule

S25 이후에는 AWS / 배포 / Docker / CloudFront 실제 상태가 슬라이스 간에 이어지므로, assistant는 `Ops Runtime Context`를 현재 실행 환경의 source of truth로 취급한다.

assistant는 아래 값을 repo 코드만 보고 추측하지 않는다.

- completed_until
- next_expected_slice
- environment
- aws_region
- EC2 name
- EC2 instance id
- EC2 OS
- SSH username
- EC2 public DNS / IP
- SSH key local path
- VPC id
- security group name / id
- RDS identifier
- RDS endpoint
- RDS port
- DB name
- DB username
- app runtime directory
- jar path
- env file path
- systemd service name
- systemd service path
- app user / group
- active Spring profile
- runtime policy flags
- verification URLs
- installed tool state
- not-yet-configured infrastructure state
- Docker / compose state
- CloudFront distribution domain
- S3 bucket / frontend origin
- API origin / behavior / cache policy

사용자가 `Ops Runtime Context`를 제공하면, assistant는 그 값을 우선한다.

`Ops Runtime Context`에 값이 없으면 assistant는 값을 임의로 만들지 않고, 해당 step에서 먼저 확인 방법을 안내한다.

예:

- AWS Console에서 EC2 Public IPv4 DNS를 확인한다.
- AWS Console에서 RDS endpoint를 확인한다.
- EC2에 SSH 접속해 `whoami`로 SSH user를 확인한다.
- `systemctl status <service>`로 service name을 확인한다.
- 브라우저에서 external health URL을 직접 확인한다.

assistant는 AWS CLI, GitHub CLI, jq, yq 같은 도구가 설치되어 있다고 가정하지 않는다.

assistant는 secret 값을 요구하지 않는다.

`Ops Runtime Context`에는 secret 값을 쓰지 않는다.

아래 값은 절대 context에 포함하지 않는다.

- RDS password
- JWT access secret
- JWT refresh secret
- OAuth client secret
- KakaoPay secret
- AWS access key
- AWS secret key
- pem file content
- full `/etc/moonseo/moonseo-dev.env` content

사용자가 명시적으로 Runtime Context 갱신을 요청하지 않는 한, assistant는 슬라이스 종료 시 자동으로 `Ops Runtime Context 업데이트` 블록을 출력하지 않는다.

---

## 10. Current External Info Rule

아래는 최신 정보가 중요할 수 있으므로 필요 시 `10-A. Web Search Handoff Rule`에 따라 웹 검색이 필요한 항목으로 분리한다.

- GitHub Actions
- AWS Console
- AWS 요금 / 프리티어 / 리전 / 인스턴스 옵션
- Docker / Docker Compose
- Java / Gradle Action 버전
- OS 패키지 설치 명령
- cloud console UI
- 보안그룹 / 네트워크 설정
- CloudFront / S3 / cache policy / origin request policy / CORS 관련 현재 UI 또는 정책
- k6 / ApacheBench 등 성능 측정 도구의 설치 방식 또는 명령 차이

기억만으로 다음을 단정하지 않는다.

- AWS 콘솔 클릭 경로
- 현재 GitHub UI 메뉴명
- 프리티어 적용 여부
- 최신 action 버전
- 지원 중단 여부
- 요금
- CloudFront 정책 이름 / 현재 UI 위치
- 성능 측정 도구의 최신 설치 방식

---

## 10-A. Web Search Handoff Rule

S24~S32는 기본적으로 GitHub 연결 기준으로 진행한다.

assistant는 먼저 docs repo와 code repo를 확인해 현재 슬라이스의 runbook 작성 가능 여부를 판단한다.

외부 최신 정보가 없어도 runbook을 정확히 작성할 수 있으면 runbook을 바로 출력한다.

단, 외부 최신 정보가 runbook의 정확성에 직접 영향을 주는 경우에는 불완전한 runbook을 먼저 출력하지 않는다.

이 경우 assistant는 Web Search Handoff만 먼저 출력한다.

Web Search Handoff가 필요한 대표 상황은 아래와 같다.

- AWS Console의 최신 UI 경로가 runbook 단계에 직접 필요한 경우
- AWS EC2 / RDS 요금, 프리티어, 리전, 인스턴스 선택이 필요한 경우
- GitHub Actions 최신 action 버전이나 권장 설정 확인이 필요한 경우
- Docker / Docker Compose 최신 설치 방식이나 명령 차이가 필요한 경우
- CloudFront / S3 / cache policy / origin request policy / CORS 관련 현재 UI 또는 정책 확인이 필요한 경우
- 성능 측정 도구의 설치 / 사용 방식이 현재 시점에서 확인되어야 하는 경우
- 공식 문서 기준 확인 없이는 설정값을 확정하기 어려운 경우
- 현재 시점의 cloud provider 정책 / 제한 / 지원 여부 확인이 필요한 경우

Web Search Handoff가 필요하면 assistant는 아래 형식으로만 출력한다.

```text
Web Search Handoff

웹 검색이 필요한 이유:
- ...

웹 검색 모드에서 그대로 물어볼 프롬프트:
"..."

웹 검색 결과를 받은 뒤 최종 runbook에서 반영할 항목:
- ...
```

assistant는 Web Search Handoff 상황에서 runbook 초안을 함께 출력하지 않는다.

사용자가 웹 검색 결과를 가져온 뒤에만 GitHub repo / DoD / ops-protocol 기준과 결합해 최종 runbook을 한 번에 출력한다.

단, 외부 정보가 선택사항이거나 보조 설명에 불과하고 현재 repo / DoD 기준으로 runbook을 정확히 작성할 수 있는 경우에는 runbook을 먼저 출력하고, 마지막에 선택적 확인 항목으로만 분리한다.

---

## 11. Code / Config Output Rule

S24~S32에서 필요한 코드와 설정 파일은 ops protocol 안에서 출력한다.  
build protocol을 부분 사용하지 않는다.

파일 변경은 아래 형식으로 출력한다.

```text
[CREATE] path/to/file
[MODIFY] path/to/file
[DELETE] path/to/file
```

새 파일이거나 짧은 파일이면 전체 내용을 출력한다.  
기존 파일 일부 수정이 더 안전하면 아래처럼 출력한다.

```text
수정 위치:
기존 코드:
교체 코드:
```

규칙:

- 기존 파일 전체를 불필요하게 덮어쓰지 않는다.
- Java business logic 변경은 blocker가 아닌 이상 열지 않는다.
- CI / Docker / 배포 / 환경 / 로그 / README / CloudFront demo / 성능 측정 / 인덱스 검증에 필요한 최소 코드와 설정만 출력한다.
- 설정 파일은 profile / env / secret 영향을 명확히 구분한다.
- 파일 출력 후 반드시 적용 방법과 검증 방법을 같이 제시한다.
- 인덱스 변경이 필요하면 기존 적용 완료 가능성이 있는 Flyway V1~V4를 직접 수정하지 않고 신규 migration으로만 반영한다.

---

## 12. Secret Rule

real secret은 절대 출력하거나 요구하지 않는다.

민감정보:

- AWS access key
- AWS secret key
- RDS password
- JWT secret
- OAuth client secret
- KakaoPay secret key
- GitHub token
- `.env` 실값
- DB production password
- CloudFront / AWS 계정 관련 민감 설정값
- pem file content
- full `/etc/moonseo/moonseo-dev.env` content

규칙:

- 사용자가 실수로 secret을 붙여넣으면 즉시 rotate / 폐기 / 교체를 안내한다.
- README에는 secret 이름과 설정 방법만 쓰고 값은 쓰지 않는다.
- GitHub Actions secret 값은 채팅에 붙여넣지 않는다.
- `.env`는 커밋하지 않는다.
- `.env.example`에는 dummy 값만 둔다.
- 성능 측정용 seed data / demo data에는 real user 개인정보를 넣지 않는다.

허용되는 dummy 예시:

```text
dummy-jwt-secret-for-ci
dummy-google-client-id
dummy-google-client-secret
dummy-kakao-secret-key
dummy-db-password
```

---

## 13. GitHub Actions Rule

S24 CI 기준:

- CI는 real secret을 사용하지 않는다.
- CI에서는 dummy JWT / dummy OAuth / dummy KakaoPay 값을 사용한다.
- CI에서 외부 PG / KakaoPay 실연동은 수행하지 않는다.
- DB 검증은 기존 테스트 방식에 맞춘다.
  - Testcontainers를 이미 쓰고 있으면 Testcontainers 유지
  - CI service mysql이 필요하면 service mysql 사용
- workflow는 최소 1개 파일로 둔다.
- 실패 로그를 바로 볼 수 있어야 한다.
- Gradle test 결과 또는 실패 로그 확인 경로를 안내한다.

GitHub UI 안내 시 포함할 것:

- Repository -> Actions
- failed workflow run
- failed job
- logs
- re-run failed jobs

---

## 14. AWS Rule

AWS 작업 전 반드시 확인한다.

- region
- 비용 가능성
- free tier 가능성
- EC2 instance type
- RDS engine / instance class
- storage
- public exposure
- 보안그룹
- 삭제 방법

기본 원칙:

- 최소 비용 우선
- EC2 + RDS 연결 증명 우선
- NAT Gateway 제외
- ALB 제외
- Auto Scaling 제외
- Multi-AZ 운영 구성 제외
- 운영급 HTTPS / 도메인 고도화 제외
- CD 제외
- production-hardening 과투자 금지

보안그룹 원칙:

- SSH는 가능하면 사용자 현재 IP로 제한한다.
- RDS는 public open을 기본값으로 두지 않는다.
- EC2 -> RDS 연결을 기본 경로로 한다.
- 0.0.0.0/0 허용은 필요한 경우에만 명시적으로 설명한다.

---

## 14-A. Persistent Resource Naming Rule

`S24`, `S25`, `S26` 같은 slice 번호는 내부 진행 단위다.

assistant는 slice 번호를 AWS 리소스명, Docker 리소스명, 환경변수 값, 파일명, DB identifier, key pair 이름, secret 이름, README에 노출되는 실행값에 넣지 않는다.

slice 번호를 사용해도 되는 곳은 아래로 제한한다.

- Git branch name
- commit message
- PR title / PR body
- 임시 검증 branch
- 내부 진행 메모

slice 번호를 사용하면 안 되는 곳은 아래와 같다.

- EC2 name
- RDS identifier
- RDS database name
- EC2 key pair name
- local key file path
- security group name
- Docker image / container / compose service name
- environment variable value
- GitHub Actions secret name
- README의 실제 실행 예시 값
- 배포 URL / domain / service identifier
- CloudFront distribution name / comment / origin name / cache behavior label

외부 리소스명은 아래 기준으로 만든다.

- project name: `moonseo`
- environment: `dev`, `demo`, `prod` 중 하나
- role: `api`, `mysql`, `rds`, `key`, `sg`, `cloudfront`, `frontend`, `origin` 등 리소스 역할

현재 S25~S32의 기본 environment label은 `dev`로 둔다.

- `dev`: 개발 / 검증 / 최소 배포 확인용 환경
- `demo`: 사용자가 명시적으로 공개 데모 환경으로 이름 붙이기로 선택한 경우에만 사용
- `prod`: 현재 라인에서는 사용하지 않음

기본 예시는 아래와 같다.

```text
moonseo-dev-api
moonseo-dev-mysql
moonseo-dev-rds
moonseo-dev-ec2-key
moonseo-dev-api-sg
moonseo-dev-mysql-sg
moonseo-dev.env
moonseo-dev-cloudfront
moonseo-dev-frontend-origin
moonseo-dev-api-origin
```

S25~S32 runbook에서 리소스명이나 설정값을 제안할 때는 slice 번호가 아니라 project / environment / role 기준으로 작성한다.

사용자가 명시적으로 다른 environment label을 선택하지 않는 한, AWS / Docker / env / README 실행 예시에는 `moonseo-dev-*` 기준 이름을 사용한다.

사용자가 명시적으로 slice 번호를 리소스명에 넣으라고 지시하지 않는 한, `s25`, `s26`, `s27` 같은 문자열을 운영 리소스명에 포함하지 않는다.

---

## 14-B. AWS Beginner Execution Surface Rule

S25~S26과 S30의 AWS 작업은 기본적으로 AWS Console 기준으로 안내한다.

assistant는 사용자가 AWS CLI 사용을 명시적으로 선택하거나, AWS CLI 설치 / 인증 설정이 완료되었다고 확인하기 전까지 `aws ec2 ...`, `aws rds ...`, `aws cloudfront ...`, `aws s3 ...` 같은 AWS CLI 명령을 기본 경로로 제시하지 않는다.

AWS 관련 step은 반드시 실행 위치를 표시한다.

예:

- 실행 위치: AWS Console
- 실행 위치: macOS 로컬 터미널
- 실행 위치: EC2 SSH 접속 후 터미널
- 실행 위치: GitHub UI
- 실행 위치: 브라우저

assistant는 각 step에서 사용자가 어디에 있는지 혼동하지 않도록 아래를 명확히 구분한다.

- AWS Console에서 클릭 / 복사해야 하는 값
- macOS 로컬 터미널에 입력해야 하는 명령
- EC2에 SSH 접속한 뒤 입력해야 하는 명령
- GitHub UI에서 확인해야 하는 화면
- 브라우저에서 확인할 URL

S25~S26에서 EC2 public DNS, EC2 public IP, RDS endpoint, security group 설정처럼 AWS Console에서 쉽게 확인 가능한 값은 우선 AWS Console 기준으로 안내한다.

S30에서 CloudFront distribution domain, origin domain, behavior, CORS, cache policy, origin request policy처럼 AWS Console에서 쉽게 확인 가능한 값은 우선 AWS Console 기준으로 안내한다.

AWS CLI는 아래 조건을 모두 만족할 때만 사용한다.

- 사용자가 AWS CLI 사용을 원한다고 명시했다.
- `aws --version`으로 설치 확인이 되었다.
- `aws configure` 또는 SSO login 등 인증 설정이 완료되었다.
- 사용자가 CLI 방식이 Console 방식보다 더 적합하다고 판단했다.

위 조건이 충족되지 않으면 AWS CLI를 설치하라고 먼저 요구하지 않는다.

S25~S26의 기본 경로는 아래 순서다.

1. AWS Console에서 값 확인
2. 필요한 값을 사용자가 메모하거나 macOS 로컬 터미널 변수에 직접 입력
3. macOS 로컬 터미널에서 SSH / SCP / curl 실행
4. EC2 SSH 터미널에서 Java 설치 / env file 작성 / systemd 실행
5. 브라우저 또는 curl로 health 확인

S30의 기본 경로는 아래 순서다.

1. AWS Console에서 CloudFront / S3 / origin / behavior 설정 확인
2. 브라우저에서 demo URL 확인
3. 필요한 경우 macOS 로컬 터미널에서 curl로 보조 검증
4. S31 README Demo 섹션에 반영할 값 정리

assistant는 “AWS에서 값 조회” 같은 모호한 표현을 쓰지 않는다.

대신 아래처럼 쓴다.

- AWS Console에서 EC2 Public IPv4 DNS를 복사한다.
- macOS 로컬 터미널에서 `EC2_PUBLIC_DNS="복사한 값"`으로 저장한다.
- EC2에 SSH 접속한 뒤 아래 명령을 실행한다.
- AWS Console에서 CloudFront distribution domain을 복사한다.
- 브라우저에서 CloudFront URL에 접속해 화면과 `/api/**` 흐름을 확인한다.

화면에서 확인하면 되는 작업을 불필요하게 터미널 명령으로 대체하지 않는다.

---

## 15. Docker Rule

S27 docker-compose 기준:

- 목적은 최소 로컬 재현이다.
- 운영 전체 재현을 목표로 하지 않는다.
- `app + mysql` 구성을 기본으로 한다.
- 외부 API는 local adapter / dummy env / skip 정책으로 처리한다.
- 실제 provider secret을 넣지 않는다.
- `.env.example`을 제공한다.
- README만 보고 clone -> compose up -> health 확인이 가능해야 한다.

---

## 16. Actuator / Logging / Monitoring Rule

S28 기준:

- public health endpoint는 `/api/health`를 유지한다.
- `/actuator/**`는 public endpoint로 열지 않는다.
- actuator 확인은 local/dev 또는 제한된 내부 접근 기준으로 한다.
- Prometheus / Grafana / ELK / OpenSearch는 제외한다.
- APM / distributed tracing / alerting / dashboard는 제외한다.
- 프레임워크 debug 로그는 상시 기본값으로 켜지 않는다.
- 민감정보를 로그에 남기지 않는다.
- 메트릭 대상은 결제 / 웹훅 / 환불 / 동시성 같은 핵심 거래 흐름으로 제한한다.

---

## 17. Query / Index Audit + Demo Data Scale Rule

S29 기준:

- 목적은 성능 수치를 억지로 만드는 것이 아니라, 최종 active query 기준으로 인덱스와 실행계획을 점검하고 필요한 경우에만 보정하는 것이다.
- demo catalog data는 프론트 시연과 검색 / 정렬 / 페이지네이션 확인이 가능한 수백 권 규모로 확장할 수 있다.
- 성능 측정용 synthetic data는 demo bootstrap data와 분리한다.
- 성능 측정용 synthetic data는 local 또는 dev 측정 전용으로 사용하고, 기본 데모 실행에 포함하지 않는다.
- 기존 적용 완료 가능성이 있는 Flyway V1~V4는 직접 수정하지 않는다.
- 인덱스 변경이 필요하면 신규 migration으로만 반영한다.
- 대표 조회 API 2~3개를 대상으로 before 측정, EXPLAIN 확인, 필요한 경우 after 측정을 수행한다.
- 카탈로그 LIKE contains 검색의 한계는 인정하되, FULLTEXT / 검색 엔진 / QueryDSL은 current scope에서 제외한다.
- 성능 수치는 실제 측정한 값만 README / 포트폴리오에 사용한다.
- 별도 audit md 파일은 기본 산출물로 만들지 않는다.
- 중간 결과는 채팅 또는 개인 메모로 관리하고, 최종 결과만 S29 PR description과 S31 README에 요약 반영한다.
- raw 측정 로그와 EXPLAIN 전체 출력은 필요하면 개인 메모에 보관한다.
- README에는 측정 대상, 데이터 규모, 측정 방식, before-after 결과, 인덱스 변경 여부만 간결하게 반영한다.
- S29 branch는 `s29`를 기본으로 한다.
- S29 PR title / merge commit message는 `perf: audit query indexes and scale demo data`를 기본 후보로 둔다.
- 인덱스 변경이 없더라도 대표 조회 경로의 실행계획과 기존 인덱스 사용 여부를 확인하면 S29의 핵심 목적을 충족할 수 있다.

S29 staged mode 기준:

- S29는 4개 stage로 진행한다.
- Stage 1은 대표 측정 대상 확정 단계다.
- Stage 1에서 전체 active query / index inventory를 만들지 않는다.
- Stage 1에서 측정 후보를 2~3개로 좁힌다.
- Stage 1에서 전체 테이블 SHOW INDEX를 요구하지 않는다.
- Stage 1에서 인덱스 변경 결론을 내리지 않는다.
- Stage 2에서 demo data와 performance synthetic data를 준비한다.
- Stage 3에서 before 측정과 EXPLAIN을 실행한다.
- Stage 4에서 인덱스 반영 여부를 결정하고, 필요한 경우 after 측정과 결과 정리를 수행한다.
- 중간 결과는 채팅 또는 개인 메모로 관리하고, 최종 결과만 S29 PR description과 S31 README에 요약 반영한다.

S29에서 다룰 수 있는 대표 후보:

- catalog 목록
- catalog 검색
- catalog 상세
- 내 주문 목록
- 내 주문 상세
- 필요한 경우 payment / refund 조회 경로

S29에서 열지 않는 것:

- 검색 엔진
- FULLTEXT 검색 도입
- QueryDSL 도입
- 모든 API 성능 측정
- 운영급 부하 테스트
- 운영 DB에 성능 측정용 대량 데이터 투입
- 성능 수치 생성을 위한 억지 튜닝

---

## 18. CloudFront Demo Integration Rule

S30 기준:
- S30은 공개 데모 진입점만 추가하는 CloudFront Demo Integration 구간이다.
- S30은 비즈니스 로직 확장이 아니다.
- S30에서는 새 주문 / 결제 / 환불 / 배송 / 관리자 기능을 열지 않는다.
- S30에서 S3는 애플리케이션 파일 업로드 기능이 아니라, CloudFront demo용 정적 파일 저장소로만 사용한다.
- S30의 S3 정적 파일 범위는 placeholder `index.html`과 `book-thumbnails/` thumbnail PNG로 제한한다.
- S30의 thumbnail asset은 준비된 placeholder PNG 9개를 사용한다.
- 같은 category의 책은 같은 thumbnail을 사용한다.
- S30은 frontend production build output이 아직 준비되지 않은 상태를 전제로 한다.
- S30의 frontend entrypoint는 minimal placeholder `index.html`로 검증한다.
- placeholder `index.html`은 frontend 구현 완료로 간주하지 않는다.
- S30에서는 실제 frontend UI full smoke를 완료 조건으로 두지 않는다.
- S30 이후 frontend 팀원은 production build output의 내용물을 같은 S3 bucket root에 업로드해 placeholder를 실제 frontend 화면으로 교체할 수 있다.
- S30 runbook에는 frontend 팀원에게 넘길 S3 upload / CloudFront invalidation 권한 안내와 handoff message를 포함한다.

포함할 것:
- CloudFront HTTPS demo entrypoint
- S3 bucket 기반 frontend static origin
- CloudFront / S3 entrypoint 검증용 placeholder `index.html`
- S3 / CloudFront 기반 demo book thumbnail static asset 연결
- `book-thumbnails/` prefix 기준 placeholder PNG 제공
- catalog demo data의 `thumbnail_url`을 CloudFront thumbnail URL로 연결
- 백엔드 `/api/**` 연결
- CORS 확인
- Authorization header 전달 확인
- query string 전달 확인
- API cache disabled 확인
- CloudFront URL 기준 API smoke
- frontend upload handoff guide
- frontend teammate S3 upload / CloudFront invalidation 권한 안내
- S31 README Demo 섹션에 반영할 값 정리

제외할 것:
- 운영급 도메인 고도화
- CD
- APM / tracing / dashboard
- 관측 플랫폼
- 새 비즈니스 기능
- 고급 보안 설정
- 복잡한 캐시 최적화
- 관리자 화면 데모
- 환불 승인 / 거절 / 처리 화면
- 운영 PG 환불 / 정산 검증
- 실제 금전 거래가 발생하는 운영 결제
- S3 파일 업로드 API
- presigned URL 기반 업로드
- 이미지 관리 API
- 이미지 리사이징 / 변환 서버
- 360권 각각의 고유 표지 이미지 제작
- 실제 도서 표지 이미지 수집 / 크롤링
- frontend production build output을 기다리는 것
- 실제 frontend UI full smoke를 S30 완료 조건으로 삼는 것
- frontend 전체 UI 구현
- frontend source code 전체 S3 업로드
- `src/`, `node_modules/`, `.env` S3 업로드
- frontend CI/CD 자동 배포

S30에서는 CloudFront / S3 / origin / behavior / cache policy / origin request policy / CORS 관련 최신 UI 또는 정책이 중요할 수 있으므로, 필요한 경우 Web Search Handoff를 먼저 요청한다.

---

## 19. README / Portfolio Finalization Rule

S31 기준:

README는 포장 문서가 아니라 실행 / 방어 문서다.

포함할 것:

- 프로젝트 개요
- 로컬 실행 방법
- Docker Compose 실행 방법
- AWS 배포 확인 방법
- CloudFront Demo URL / Demo Account / Demo flows / Demo limitations
- CI 상태
- profile / env 설정 방법
- Catalog data provision policy
- Query / Index Audit 결과 요약
- 대표 조회 API 성능 / EXPLAIN 근거 요약
- 핵심 비즈니스 흐름
- 주요 설계 결정 요약
- 트레이드오프 / 리스크
- Core / Post-Core / Reserved 범위
- health / logging / metrics 확인 방법
- 지원용 프로젝트 요약 문구

제외할 것:

- 초안 API spec 그대로 복붙
- 모든 Decision Log 전문 나열
- 장황한 설계 원문 복붙
- 과한 자기소개식 포장
- 실제 secret 값
- 새로운 기능 구현
- README 작성을 이유로 한 코드 범위 확장

규칙:

- 현재 active scope 기준으로만 작성한다.
- 실제 실행 가능한 경로와 확인 가능한 검증 방법만 적는다.
- 성능 수치는 실제 측정한 값만 적는다.
- CloudFront Demo 정보는 S30에서 확인한 실제 값 기준으로 적는다.
- Decision Log는 핵심 결정만 요약하고 전문을 나열하지 않는다.
- Demo limitation에는 Google OAuth2 기본 데모 제외, 관리자 화면 제외, 환불 승인/거절/처리 제외, 운영 PG 환불/정산 제외, 동시성 테스트 화면 제외, actuator 공개 화면 제외를 명시한다.

---

## 20. Final Freeze Rule

S32 기준:

목적은 새 작업을 여는 것이 아니라 닫는 것이다.

확인할 것:

- CI green
- `/api/health` 200
- Docker 또는 local 재현 경로 확인
- EC2 배포 health 확인
- CloudFront demo smoke 성공
- README와 실제 실행 방법 일치
- key / token / `.env` / pem 노출 0
- docs와 code의 큰 불일치 없음
- current scope와 Reserved / Post-Core 범위 일치

S32 이후:

- Core Line 범위는 더 넓히지 않는다.
- 새 기능은 Post-Core 또는 Reserved 재편을 먼저 판단한다.
- 미세 polish 반복은 금지한다.

---

## 21. Decision Checkpoint Rule

아래는 사용자에게 먼저 확인한다.

- 비용이 발생할 수 있는 AWS 리소스 선택
- region 선택
- EC2 instance type 선택
- RDS engine / instance class 선택
- public exposure 범위
- secret 저장 위치
- Docker image registry 사용 여부
- 성능 측정 도구 설치 여부
- 신규 Flyway migration으로 인덱스 변경 여부
- HTTPS / 도메인처럼 current line 제외 범위 진입 여부
- CloudFront / S3 / 공개 demo URL 관련 비용 또는 public exposure 범위

Decision Checkpoint 형식:

```text
Decision Checkpoint

1. 결정이 필요한 항목
2. 추천안
3. 대안
4. 지금 결정하지 않으면 막히는 이유
5. 사용자가 선택해야 할 값
```

아래는 assistant가 실용적 기본값으로 정한다.

- README 문단 구성
- workflow job 이름
- local dummy env 이름
- health 확인 명령
- 로그 확인 명령
- 불필요한 polish 생략 여부
- S29의 대표 조회 API 2~3개 초안

---

## 22. Branch / Commit Rule

S24 이후에도 repo 변경이 있으면 slice branch를 만든다.

branch name은 slice 번호만 사용한다.

예:

```text
s24
s25
s26
s27
s28
s29
s30
s31
s32
```

AWS 콘솔 작업처럼 repo 변경이 없는 작업은 별도 branch가 없을 수 있다.

S29처럼 staged mode로 진행하는 슬라이스도 branch는 하나만 사용한다.

```text
s29
```

stage별 branch는 만들지 않는다.

사용하지 않는 branch 예:

```text
s29-query-index-audit
s29-stage1
s29-perf-data
s29-index-migration
```

커밋 메시지는 slice 번호보다 변경 성격을 드러내는 prefix를 우선한다.
slice 번호가 가장 적절하다고 판단 될 경우 slice 번호를 사용한다.

커밋 메시지 예시:

```text
ci: add minimal GitHub Actions build
infra: add dev datasource configuration
infra: add dev EC2 deployment examples
infra: add Docker Compose local app runtime
infra: add dev actuator and logging baseline
perf: audit query indexes and scale demo data
infra: add CloudFront demo entrypoint
docs: finalize README and portfolio summary
chore: freeze core implementation line
```

S29 기준:

- branch name: `s29`
- stage-specific branch는 만들지 않는다.
- stage별 commit은 가능하다.
- PR은 S29 전체 완료 후 1개로 정리한다.
- PR title / merge commit message 기본 후보:
  - `perf: audit query indexes and scale demo data`

커밋 금지:

- `.env`
- real secret
- AWS key
- RDS password
- OAuth client secret
- KakaoPay secret
- local-only temporary log
- generated build output
- IDE personal files
- 성능 측정용 대량 생성 결과물 중 불필요하게 큰 파일

---

## 23. Verification Rule

각 슬라이스는 완료 기준을 화면 / 명령 / 응답값으로 확인해야 한다.

완료 기준은 “설정했다”가 아니라 “확인했다”다.

검증 내용은 별도 장문 표로 분리하지 않고, 각 step의 `성공 확인`과 마지막 `완료 기준`에 포함한다.

실패 시:

- 새 기능을 추가하지 않는다.
- 현재 슬라이스 완료 기준으로 돌아간다.
- 에러 로그의 root cause부터 본다.
- 2차 증상과 1차 원인을 구분한다.
- 추측으로 대규모 수정하지 않는다.
- 최소 재현 경로를 먼저 확인한다.

---

## 24. Slice-Specific Guide

### S24 — CI 최소

Goal:
- GitHub Actions로 build / test 자동 검증의 최소 형태를 닫는다.

Include:
- GitHub Actions workflow
- 최소 test 실행
- 실패 로그 가시성
- dummy env 기반 context load
- DB 검증 방식 고정

Exclude:
- CD
- 복잡한 matrix build
- 실제 provider secret 사용
- 외부 PG / KakaoPay 실연동

Verify:
- CI 성공 1회
- 실패 로그 확인 가능
- dummy env로 context load 성공

---

### S25 — AWS 인프라

Goal:
- EC2 / RDS 기반 최소 인프라를 준비한다.

Include:
- EC2 생성
- RDS 생성
- 보안그룹 설정
- EC2 -> RDS 연결 확인
- 환경변수 기반 접속정보 분리

Exclude:
- CD
- HTTPS / 도메인
- 관측 고도화
- Auto Scaling
- Load Balancer
- Multi-AZ 운영 구성
- NAT Gateway

Verify:
- EC2에서 RDS 접속 성공 1회

---

### S26 — 배포 v0.1

Goal:
- EC2에서 앱이 기동되고 핵심 흐름 최소 1개가 재현되는 상태를 만든다.

Include:
- EC2에서 app 실행
- RDS 연결
- 외부 API 접근 가능
- 배포 환경에서 핵심 시나리오 1회
- 필요 시 demo 배포 환경에서 catalog bootstrap importer 명시적 1회 실행

Exclude:
- CD
- HTTPS / 도메인
- 운영급 장애 대응
- 관측 루틴 고도화
- production-hardening 과투자

Verify:
- 배포 주소에서 health 200
- 배포 환경에서 핵심 시나리오 1회 성공
- catalog paging/search 확인 가능

---

### S27 — docker-compose 최소 재현

Goal:
- 새 환경에서 로컬 최소 재현 경로를 고정한다.

Include:
- `app + mysql` compose
- clone -> compose up -> app 실행 흐름
- 외부 의존 폴백 / 스킵 정책
- `.env.example`

Exclude:
- 운영 전체 재현
- 외부 서비스 완전 에뮬레이션
- 실제 provider secret 포함
- 복잡한 observability stack

Verify:
- 새 환경에서 1회 재현 가능
- `docker compose up` 후 health 확인 가능

---

### S28 — 환경 / 시크릿 / 로그 / 최소 모니터링 기본

Goal:
- local / dev / prod 분리와 기본 로그 정책, 최소 모니터링 기준을 고정한다.

Include:
- profile 분리
- secret 하드코딩 금지
- 민감정보 로그 노출 금지
- 결제 / 웹훅 / 환불 / 동시성 핵심 로그 추적 가능
- Spring Boot Actuator 도입
- `/actuator/health`, `/actuator/info`, `/actuator/metrics` 최소 확인
- 핵심 거래 흐름용 counter/timer 2~5개

Exclude:
- Prometheus / Grafana / ELK / OpenSearch
- APM
- distributed tracing
- alerting
- dashboard
- 고급 보안 설정

Verify:
- profile 분리 확인
- 로그 민감정보 노출 없음 확인
- local/dev 또는 내부 접근 조건에서 actuator 확인
- 외부 public 접근에서 actuator가 열려 있지 않은지 확인
- 핵심 메트릭 1~2개 증가 확인

---

### S29 — Query / Index Audit + Demo Data Scale

Goal:
- 최종 active query 기준으로 인덱스와 실행계획을 점검하고, 데모 데이터 규모와 성능 근거를 보강한다.

Fixed Policy:
- S29는 staged mode로 진행한다.
- 한 번에 전체 runbook을 확정하지 않는다.
- 사용자의 실행 결과 / 측정 결과 / EXPLAIN 결과를 확인한 뒤 다음 stage를 출력한다.
- before 측정과 EXPLAIN 확인 전에는 인덱스 변경 migration을 확정하지 않는다.

Include:
- active query inventory
- 기존 인덱스와 실제 쿼리 매핑
- demo catalog data 수백 권 규모 확장
- 성능 측정용 synthetic data generator
- 대표 조회 API 2~3개 before 측정
- EXPLAIN 확인
- 필요한 경우 신규 Flyway migration으로 인덱스 조정
- 인덱스 변경이 있는 경우 after 측정
- README / 포트폴리오에 쓸 근거 문장 정리
- staged 진행
  - active query / index inventory
  - demo data scale 설계
  - performance synthetic data generator
  - before 측정 + EXPLAIN
  - 인덱스 변경 여부 결정
  - 필요한 경우 migration
  - after 측정
  - 결과 문장 정리

Exclude:
- 검색 엔진
- FULLTEXT
- QueryDSL
- 모든 API 측정
- 운영급 부하 테스트
- 기존 V1~V4 migration 수정
- 성능 수치 생성을 위한 억지 튜닝

Verify:
- demo data 확장 확인
- synthetic data 생성 경로 확인
- 대표 조회 API 측정 결과 확보
- EXPLAIN 확인
- 필요한 인덱스 변경만 신규 migration으로 반영
- README / 포트폴리오에 쓸 성능 / 인덱스 근거 확보

---

### S30 — CloudFront Demo Integration

Goal:
- frontend production build output이 아직 준비되지 않은 상태를 전제로 한다.
- CloudFront HTTPS demo entrypoint를 구성해 placeholder frontend static page, S3 thumbnail static asset, 백엔드 `/api/**` 요청을 하나의 공개 데모 경로로 묶는다.
- 실제 frontend UI full smoke는 S30 완료 조건으로 두지 않고, frontend build output 제공 이후 확인 대상으로 둔다.

Include:
- CloudFront demo entrypoint
- S3 bucket 기반 frontend static origin
- placeholder `index.html` 업로드
- S3 / CloudFront 기반 demo book thumbnail static asset 연결
- `book-thumbnails/` prefix에 prepared placeholder PNG 업로드
- catalog demo data의 `thumbnail_url`을 CloudFront thumbnail URL로 연결
- 백엔드 `/api/**` 연결
- CORS 확인
- Authorization header 전달 확인
- query string 전달 확인
- API cache disabled 확인
- CloudFront URL 기준 API smoke
- frontend upload handoff guide
- frontend teammate S3 upload / CloudFront invalidation 권한 안내
- S31 README Demo 섹션에 반영할 값 정리

Exclude:
- 운영급 도메인 고도화
- CD
- APM / tracing / dashboard
- 관측 플랫폼
- 새 비즈니스 기능
- 고급 보안 설정
- 복잡한 캐시 최적화
- 관리자 화면 데모
- 환불 승인 / 거절 / 처리 화면
- 운영 PG 환불 / 정산 검증
- S3 파일 업로드 API
- presigned URL 기반 업로드
- 이미지 관리 API
- 이미지 리사이징 / 변환 서버
- 360권 각각의 고유 표지 이미지 제작
- 실제 도서 표지 이미지 수집 / 크롤링
- frontend production build output을 기다리는 것
- 실제 frontend UI full smoke를 S30 완료 조건으로 삼는 것
- frontend 전체 UI 구현
- frontend source code 전체 S3 업로드
- `src/`, `node_modules/`, `.env` S3 업로드
- frontend CI/CD 자동 배포

Verify:
- CloudFront URL 접속 시 placeholder page 접근 가능
- CloudFront URL로 `book-thumbnails/backend.png` 같은 thumbnail asset 접근 가능
- `/api/**` 요청이 백엔드로 전달됨
- Authorization header 전달 설정 확인
- query string 전달 설정 확인
- API cache disabled 확인
- `/actuator/**` public demo 미노출 확인
- frontend upload handoff guide 정리
- frontend teammate 권한 안내 정리
- S31 README에 반영할 demo 값 정리

---

### S31 — README / Portfolio Finalization

Goal:
- S29/S30 결과를 포함해 README와 지원용 프로젝트 설명을 최종 정리한다.

Include:
- 실행 방법
- Docker / 배포 / CloudFront Demo
- 핵심 비즈니스 흐름
- 주요 정책 요약
- Query / Index Audit 결과
- 성능 근거
- 검증 포인트
- 제한 범위
- 지원용 요약 문구

Exclude:
- 새 기능 구현
- 모든 Decision Log 전문 나열
- 장황한 설계 원문 복붙
- 실제 secret 값

Verify:
- README만 보고 실행 / 데모 / 검증 흐름 이해 가능
- 포트폴리오용 강점 문구 정리
- 실제 실행 방법과 README 불일치 없음

---

### S32 — Final Freeze

Goal:
- 새 작업을 열지 않고 최종 상태를 점검하고 Core Implementation Line을 동결한다.

Include:
- CI green
- health 200
- Docker/local 재현 경로 확인
- CloudFront demo smoke
- README와 실제 실행 방법 일치
- secret 노출 0
- docs/code 범위 일치

Exclude:
- 새 기능 추가
- 미세 polish 반복
- 성능 튜닝 추가 작업
- Post-Core 확장 선구현

Verify:
- CI green
- key / token / `.env` / pem 노출 0
- README와 실제 실행 방법 일치
- CloudFront demo smoke 성공
- 현재 범위와 reserved 범위 일치

---

## 25. Completion Rule

각 슬라이스는 아래가 충족되면 완료로 본다.

- DoD의 Verify 항목을 충족했다.
- 민감정보가 코드 / 문서 / 로그에 노출되지 않았다.
- 비용 리소스가 있다면 생성 목적과 삭제 방법을 알고 있다.
- README 또는 docs 반영이 필요한 경우 반영했다.
- 다음 슬라이스로 넘어가기 위해 필요한 값 / URL / 명령을 기록했다.

Stop Rule:

- 완료 기준을 충족하면 더 이상 미세 개선을 제안하지 않는다.
- “하면 좋은 것”은 current slice blocker가 아니면 후속으로 미룬다.
- 사용자의 시간과 완주를 우선한다.

---

## Project Baseline

- 사용자는 macOS 환경에서 작업한다.
- 주요 개발 환경은 Java 17, Spring Boot 3, MySQL, JPA, Flyway, Gradle wrapper 기준이다.
- 목표는 한국 신입 백엔드 취업용 포트폴리오 완성이다.
- S24 이후에는 새 비즈니스 기능을 열지 않고, 이미 완성된 Core Commerce Flow를 CI / 배포 / 재현성 / 성능 근거 / 문서화 / 공개 데모 진입점으로 포장한다.
- 사용자는 완벽주의 성향이 있으므로, blocker가 아닌 미세 개선은 제안하지 않는다.
- 실행 가능성, 검증 가능성, 완주 가능성을 우선한다.
