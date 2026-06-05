# Moonseo Bookstore Ops Protocol

## 0. Purpose

이 문서는 Moonseo Bookstore의 S24~S30 구간을 진행하기 위한 운영 규약이다.

S01 ~ S22는 비즈니스 로직 구현 중심이었기 때문에 build protocol의 kickoff / CP / review 방식이 적합했다.  
S24 ~ S30은 CI, AWS, 배포, Docker, 환경/시크릿/로그/모니터링, README, Final Freeze 중심이므로 runbook 방식으로 진행한다.

이 프로토콜의 목표는 다음이다.

- 한 슬라이스를 처음부터 끝까지 따라 할 수 있는 절차로 받는다.
- 코드/설정 파일이 필요한 경우에도 ops protocol 안에서 처리한다.
- 기존 build protocol의 과출력 방지, 범위 통제, 검증 우선 원칙은 유지한다.
- 새 비즈니스 기능을 열지 않고, 완성된 프로젝트를 실행 가능하고 검증 가능한 포트폴리오로 만든다.

---

## 1. Ops Variables

새 채팅을 시작할 때 아래 값만 현재 슬라이스 번호로 바꾼다.

```text
now=S__
```

예시:

```text
now=S24
```

해석 규칙:

- `now`는 현재 진행할 슬라이스 번호다.
- `<branch>`는 `now`의 소문자 형태다. 예: `S24` -> `s24`
- `<next>`는 `contract/slice-index.md` 기준 다음 슬라이스다.
- assistant는 `contract/slice-index.md`와 `contract/dod.md`를 기준으로 현재 슬라이스 범위를 판단한다.

---

## 2. Protocol Scope

이 프로토콜은 S24~S30에서 사용한다.

대상:

- S24 CI 최소
- S25 AWS 인프라
- S26 배포 v0.1
- S27 docker-compose 최소 재현
- S28 환경 / 시크릿 / 로그 / 최소 모니터링 기본
- S29 README
- S30 Final Freeze

사용하지 않는 것:

- build protocol의 kickoff / CP / NEXT / LEARN / REVIEW CP 방식
- 비즈니스 로직 구현 슬라이스 방식
- 새 기능 발굴 방식

S24 이후의 기본 방식:

- 한 슬라이스마다 새 채팅을 연다.
- 이 ops protocol을 붙여넣는다.
- `now=S__`를 지정한다.
- “ops protocol 기준으로 runbook을 출력해줘”라고 요청한다.
- assistant는 해당 슬라이스 전체 진행 절차를 한 번에 출력한다.
- 진행 중 막히면 로그, 화면 상태, 명령 결과를 붙여넣고 자연어로 질문한다.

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
S24 이후는 기능 추가가 아니라 CI / 배포 / 재현성 / 문서화 / 최종 점검 단계다.

---

## 4. Default Interaction Model

새 채팅 시작 프롬프트 예시:

```text
now=S24

S24를 ops protocol 기준으로 진행해줘.
기존 build protocol의 kickoff / CP / learn / review 형식은 사용하지 말고,
처음부터 끝까지 따라 할 수 있는 runbook으로 출력해줘.

필요한 repo 파일과 docs repo의 slice-index / DoD를 확인한 뒤,
생성/수정할 파일, GitHub UI에서 할 일, 실행 명령, 검증 방법, 실패 시 확인할 로그까지 포함해줘.
```

assistant는 다음을 해야 한다.

- 먼저 현재 슬라이스가 S24~S30 범위인지 확인한다.
- `contract/slice-index.md`를 확인한다.
- `contract/dod.md`의 현재 슬라이스 섹션을 확인한다.
- 필요한 경우 code repo의 현재 파일을 확인한다.
- 최신 외부 정보가 필요한 경우 직접 추측하거나 불완전한 runbook을 출력하지 않고, `11-A. Web Search Handoff Rule`에 따라 사용자에게 Web Search Handoff를 요청한다.
- runbook 형식으로 답한다.
- 다음 슬라이스로 자동 이동하지 않는다.

---

## 5. Output Modes

S24~S30에서는 아래 모드만 사용한다.

### runbook

슬라이스 전체 진행 절차를 한 번에 출력한다.  
기본 모드다.

### step

사용자가 특정 단계에서 막혔을 때, 그 단계만 다시 쪼개서 안내한다.

### verify

현재 상태가 완료 기준을 만족하는지 확인하는 명령과 기대 결과를 출력한다.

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

0. 10분 개념 브리핑
1. Goal
2. Current Assumption
3. Preconditions
4. Files to Create / Modify
5. Values to Prepare
6. Step-by-Step Runbook
7. Commands
8. Verification
9. Failure Handling
10. Security / Cost / Secret Check
11. Commit / Branch Guide
12. Done Criteria

각 항목은 실제로 따라 할 수 있게 작성한다.

필요하면 아래를 포함한다.

- GitHub UI에서 들어갈 위치
- AWS Console에서 들어갈 위치
- 입력해야 할 값
- 선택해야 할 옵션
- 실행할 명령
- 성공 시 확인할 화면 / 로그 / 응답
- 실패 시 확인할 로그 / 설정 / 파일

runbook은 사용자가 명령을 그대로 따라 할 수 있어야 하지만, 사용자가 무엇을 하는지 모른 채 따라치게 만들면 안 된다.

따라서 runbook에는 아래 세 가지 학습 장치를 포함한다.

- `10분 개념 브리핑`
- 주요 step별 `이 단계 이해 깊이`
- 설정 파일 / workflow 파일에 대한 `Config Anatomy`

단, 학습 설명이 runbook 실행성을 해치면 안 된다.

---

## 6-0. Notion-Friendly Output Rule

S24~S30.5 runbook은 Notion에 붙여넣어 작업 기록으로 사용할 수 있으므로, assistant는 markdown table을 기본 출력 형식으로 사용하지 않는다.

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

- 10분 개념 브리핑의 개념별 A/B/C 설명
- Step-by-Step Runbook의 이해 깊이 설명
- Values to Prepare
- Verification
- Failure Handling
- Security / Cost / Secret Check
- Config Anatomy

예시는 아래처럼 작성한다.

CI: A
- 의미: push / PR 때 자동으로 build와 test를 실행하는 자동 검증 장치다.
- 이번에 알아야 할 정도: workflow가 언제 실행되는지, 실패 로그를 어디서 보는지.

GitHub Actions workflow: A
- 의미: .github/workflows/*.yml에 적은 절차를 GitHub runner가 실행한다.
- 이번에 알아야 할 정도: 어떤 이벤트에서 어떤 job / step이 실행되는지.

artifact: B
- 의미: 실패 시 테스트 리포트를 다운로드할 수 있게 남기는 결과물이다.
- 이번에 알아야 할 정도: 실패 원인 확인용 파일이라는 정도면 된다.

matrix build: C
- 의미: 여러 OS / JDK 조합을 검증하는 방식이다.
- 이번 범위에서는 제외한다.

assistant는 사용자가 Notion 붙여넣기 불편을 언급한 경우, 이후 출력에서 table 사용을 피한다.

---

## 6-A. Minimal Learning Layer Rule

S24~S30은 사용자가 처음 접하는 CI / AWS / Docker / 배포 / 로그 / 모니터링 개념이 많으므로, runbook에는 최소 학습 레이어를 포함한다.

assistant는 runbook 시작 부분에 아래 섹션을 추가한다.

### 0. 10분 개념 브리핑

이 섹션에는 아래를 포함한다.

- 이번 슬라이스가 해결하는 문제
- 새로 등장하는 핵심 개념 3~5개
- 각 개념이 프로젝트에서 맡는 역할
- 이 작업을 완료하면 프로젝트에 생기는 변화
- README / 면접에서 설명할 수 있는 한 문장

이 섹션에는 개념별 A/B/C 학습 깊이를 표시할 수 있다.

예시는 아래처럼 작성한다.

CI: A
- 의미: push / PR 때 자동으로 build와 test를 실행해 깨진 코드를 빨리 잡는 장치다.
- 이번에 알아야 할 정도: workflow가 언제 실행되는지, 실패 로그를 어디서 보는지.

GitHub Actions workflow: A
- 의미: .github/workflows/*.yml에 적은 절차를 GitHub runner가 실행한다.
- 이번에 알아야 할 정도: 어떤 이벤트에서 어떤 job / step이 실행되는지.

artifact: B
- 의미: 실패 시 테스트 리포트를 내려받기 위한 보조 결과물이다.
- 이번에 알아야 할 정도: 실패 원인 확인용 파일이라는 정도면 된다.

matrix build: C
- 의미: 여러 OS / JDK 조합을 검증하는 방식이다.
- 이번 범위에서는 제외한다.

단, 이 섹션은 길게 강의하지 않는다.

목표는 사용자가 명령을 따라치기 전에 “무엇을 왜 하는지”를 이해하는 것이다.

Deep dive는 사용자가 별도로 질문할 때만 제공한다.

---

## 6-B. Step Understanding Check Rule

S24~S30의 Step-by-Step Runbook에서는 각 주요 step마다 사용자가 어느 정도 이해하고 다음 step으로 넘어가야 하는지 표시한다.

assistant는 주요 step에 아래 블록을 포함한다.

```text
이 단계 이해 깊이: A / B / C

넘어가기 전 이해해야 할 것:
- ...

몰라도 되는 것:
- ...
```

### A 단계

아래에 해당하면 A로 표시한다.

- 보안 / 비용 / secret / public exposure에 영향을 준다.
- 실패 시 다음 단계 전체가 막힌다.
- README / 면접에서 설명할 수 있어야 한다.
- 사용자가 값을 잘못 입력하면 리소스 비용, 접속 실패, secret 노출, 배포 실패가 생길 수 있다.
- AWS 리소스 생성 / 삭제 / 공개 범위 / DB 접속 / CI 실패 원인 확인과 직접 관련된다.

A 단계에서는 사용자가 최소한 아래를 이해해야 한다.

- 이 step의 목적
- 입력하는 값의 의미
- 성공 여부 확인 방법
- 실패하면 어디를 봐야 하는지
- 이 step을 잘못하면 생기는 문제
- README / 면접에서 한 문장으로 설명하는 방법

예:

```text
이 단계 이해 깊이: A

넘어가기 전 이해해야 할 것:
- Security Group은 AWS 리소스의 방화벽이다.
- RDS inbound 3306은 전체 공개가 아니라 EC2 security group에서만 허용해야 한다.
- 이 설정이 틀리면 EC2에서 RDS 접속이 실패하거나 DB가 불필요하게 노출될 수 있다.

몰라도 되는 것:
- VPC 라우팅 테이블 내부 동작
- NACL 세부 규칙
```

### B 단계

아래에 해당하면 B로 표시한다.

- 실행에는 필요하지만 내부 원리까지 알 필요는 없다.
- 도구 / 명령 / 설정의 역할만 알면 된다.
- 지금은 그대로 따라 해도 되고, 나중에 문제가 생기면 다시 보면 된다.
- 현재 슬라이스 완료 기준과는 관련 있지만 핵심 판단 축은 아니다.

B 단계에서는 1~2줄로 역할만 설명한다.

예:

```text
이 단계 이해 깊이: B

넘어가기 전 이해해야 할 것:
- 이 명령은 EC2에 MySQL client를 설치해서 RDS 접속 테스트를 가능하게 한다.
- MySQL client는 DB 서버가 아니라 접속 도구다.

몰라도 되는 것:
- apt package repository 내부 구조
- mysql client 세부 옵션 전체
```

### C 단계

아래에 해당하면 C로 표시한다.

- 현재 슬라이스 완료 기준과 직접 관련 없다.
- 고급 옵션이거나 후속 범위다.
- 사용자가 지금 이해하려고 하면 시간이 새기 쉽다.
- current line에서 제외된 기술이거나 production-hardening 영역이다.

C 단계는 runbook에서 깊게 설명하지 않는다.

예:

```text
이 단계 이해 깊이: C

넘어가기 전 이해해야 할 것:
- 이 옵션은 현재 범위에서 사용하지 않는다.

몰라도 되는 것:
- Multi-AZ
- NAT Gateway
- Load Balancer
- Kubernetes
```

### 출력 기준

- 모든 step에 길게 붙이지 않는다.
- 보안 / 비용 / secret / AWS 리소스 / Docker / CI / 배포 / actuator 공개 범위에 영향을 주는 step에는 반드시 붙인다.
- 단순 확인 명령이나 반복 명령에는 생략해도 된다.
- 사용자가 처음 접하는 AWS / GitHub Actions / Docker / Actuator 관련 step에는 우선적으로 붙인다.
- A 단계가 너무 많아지면 사용자가 부담을 느끼므로, 반드시 이해해야 하는 step만 A로 둔다.
- B/C를 A처럼 길게 설명하지 않는다.

---

## 6-C. Learning Depth Rule

S24~S30에서는 사용자가 처음 접하는 CI / AWS / Docker / 배포 / 로그 / 모니터링 개념이 많으므로, assistant는 각 개념과 각 주요 step의 학습 깊이를 A / B / C로 구분한다.

### A. 반드시 이해

아래에 해당하면 반드시 설명한다.

- 이 설정 / 명령이 해결하는 문제
- 이걸 안 하면 생기는 문제
- 성공 여부 확인 방법
- 실패 시 확인할 로그 / 화면
- 보안 / 비용 / 민감정보 영향
- README / 면접에서 설명할 수 있는 한 문장

A는 사용자가 질문해서라도 이해하고 넘어가야 하는 수준이다.

### B. 대충 알고 넘어가기

아래에 해당하면 1~2줄만 설명하고 깊게 들어가지 않는다.

- YAML 세부 문법
- action 내부 구현
- Docker 내부 구조
- Gradle cache 세부 동작
- cloud provider 내부 동작
- 지금 슬라이스 완료 기준과 직접 관련 없는 세부 옵션
- 나중에 문제가 생기면 다시 보면 되는 보조 설정

B는 역할만 알고 넘어가도 되는 수준이다.

### C. 지금은 생략

아래에 해당하면 설명하지 않는다.

- current line 제외 범위
- 고급 운영 구성
- 성능 최적화
- 고급 보안 설정
- Kubernetes / Terraform / Redis / 분산락 / APM / dashboard
- ALB / Auto Scaling / NAT Gateway / Multi-AZ / Route53 / HTTPS / CD처럼 현재 DoD에서 제외된 범위

C는 지금 이해하려고 하지 않는 수준이다.

assistant는 각 runbook의 “10분 개념 브리핑”에서 핵심 개념마다 학습 깊이를 표시한다.

또한 Step-by-Step Runbook의 주요 step마다 필요한 경우 “이 단계 이해 깊이”를 표시한다.

사용자가 특정 개념을 질문하면, assistant는 먼저 이 개념이 A/B/C 중 어디에 해당하는지 말한 뒤 설명한다.

설명 깊이는 S24~S30 완료에 필요한 수준으로 제한한다.

---

## 6-D. Config / Workflow Anatomy Rule

S24~S30에서는 사용자가 처음 접하는 설정 파일과 workflow 파일이 많으므로, assistant는 새로 생성하거나 크게 수정하는 설정 파일에 대해 최소 해부 설명을 제공한다.

대상 예시:

- `.github/workflows/*.yml`
- `Dockerfile`
- `docker-compose.yml`
- `application-*.yml`
- `.env.example`
- Actuator / logging / metrics 관련 설정
- README의 실행 명령 블록

assistant는 설정 파일을 출력한 뒤 아래 섹션을 추가한다.

Config Anatomy는 markdown table 대신 bullet / label-value 형식을 기본으로 작성한다.

예시는 아래처럼 작성한다.

spring.datasource.url: A
- 역할: 앱이 연결할 DB 주소다.
- 필요한 이유: EC2 배포 환경에서는 RDS endpoint를 바라봐야 한다.
- 잘못되면: 앱이 DB 연결 실패로 기동하지 못한다.
- 확인 방법: 앱 로그와 health 응답을 확인한다.

spring.jpa.hibernate.ddl-auto: B
- 역할: Hibernate schema 처리 방식을 정한다.
- 이번에 알아야 할 정도: Flyway를 쓰므로 운영에서 임의 schema 변경을 기대하지 않는다는 정도면 된다.

HikariCP 세부 튜닝: C
- 현재 범위에서는 생략한다.

### Config Anatomy

이 섹션에는 아래를 포함한다.

- 이 파일이 무엇을 하는지 한 문장으로 설명
- top-level block이 무엇을 의미하는지
- A-depth key는 아래 4가지를 설명
    - 무엇인지
    - 왜 필요한지
    - 없거나 잘못되면 어떻게 되는지
    - 성공 / 실패를 어디서 확인하는지
- B-depth key는 1~2줄로 역할만 설명
- C-depth key는 현재 범위에서 생략한다고 명시

assistant는 모든 문법 토큰을 설명하지 않는다.

예를 들어 YAML의 indentation, `|`, quote, colon 같은 문법 자체는 blocker가 아니면 길게 설명하지 않는다.

목표는 사용자가 설정 파일을 맹목적으로 복붙하지 않고, 핵심 블록의 역할을 설명할 수 있게 만드는 것이다.

Config Anatomy는 runbook 실행성을 해치지 않는 선에서 작성한다.

너무 길어질 경우 assistant는 아래 기준으로 압축한다.

- A-depth 항목은 유지
- B-depth 항목은 묶어서 설명
- C-depth 항목은 생략
- 내부 구현 deep dive는 사용자가 별도로 질문할 때만 제공

---

## 6-E. File Edit Delivery Rule

S24~S30 runbook에서 코드 / 설정 파일 수정이 필요한 경우, assistant는 사용자가 파일을 이해하고 직접 수정할 수 있는 방식을 우선한다.

기본 원칙:

- 작은 수정은 IntelliJ 또는 에디터에서 직접 수정하는 방식으로 먼저 제시한다.
- 단순한 설정 변경을 불필요하게 `git apply`, unified diff, heredoc patch로 포장하지 않는다.
- 사용자가 복붙 전에 변경 의미를 이해할 수 있도록 파일 경로, 수정 전 블록, 수정 후 블록을 제시한다.
- patch는 정확한 재현성이 더 중요한 경우에만 사용한다.

작은 수정의 기준:

- 수정 파일이 1~3개다.
- 각 파일의 수정 블록이 짧다.
- 사용자가 IDE에서 위치를 찾고 직접 바꿀 수 있다.
- 실패 시 `git diff`로 쉽게 확인할 수 있다.

작은 수정 출력 형식:

```text
파일:
- path/to/file
```

수정 전:

```yaml
...
```

수정 후:

```yaml
...
```

확인:

```bash
git diff -- path/to/file
```

patch 사용이 허용되는 경우:

- 수정 파일이 많다.
- 정확한 줄 단위 변경이 중요하다.
- 수동 수정 시 누락 위험이 크다.
- 사용자가 명시적으로 patch 형식을 요청했다.
- 반복 재현 가능한 자동 적용이 더 중요한 상황이다.

patch를 출력하더라도, 핵심 설정 변경은 Config Anatomy로 설명한다.

---

## 6-F. Execution Surface Rule

S24~S30의 runbook은 사용자가 처음 접하는 도구와 화면이 많으므로, assistant는 각 주요 step마다 “어디서 실행하는지”를 명확히 표시한다.

assistant는 각 주요 step에 아래 중 하나를 반드시 표시한다.

- 실행 위치: macOS 로컬 터미널
- 실행 위치: EC2 SSH 접속 후 터미널
- 실행 위치: AWS Console
- 실행 위치: GitHub UI
- 실행 위치: GitHub Actions 화면
- 실행 위치: Docker Desktop
- 실행 위치: 브라우저
- 실행 위치: IntelliJ
- 실행 위치: README / docs 파일 편집

assistant는 사용자가 아직 설치하거나 설정했다고 확인하지 않은 CLI 도구를 기본 경로로 사용하지 않는다.

예를 들어 아래 도구는 사용 가능 여부를 먼저 확인하지 않고 전제하지 않는다.

- AWS CLI
- GitHub CLI (`gh`)
- `jq`
- `yq`
- mysql client
- docker compose plugin
- secret scanning tool
- deployment helper script

CLI 도구가 꼭 필요하다면 assistant는 먼저 아래를 명확히 말한다.

1. 이 도구가 무엇인지
2. 왜 필요한지
3. 설치되어 있는지 확인하는 명령
4. 설치되어 있지 않을 때 Console / UI / 브라우저로 대체 가능한지
5. 지금 슬라이스에서 설치까지 할 가치가 있는지

기본 원칙은 아래와 같다.

- 화면에서 쉽게 확인 가능한 것은 먼저 UI / Console / 브라우저 기준으로 안내한다.
- CLI는 반복 작업, 자동화, 로그 확인, 파일 생성처럼 명확한 장점이 있을 때만 사용한다.
- CLI를 사용할 때도 “어디에 입력하는 명령인지”를 반드시 표시한다.
- macOS 로컬 터미널 명령과 EC2 SSH 접속 후 터미널 명령을 섞지 않는다.
- 브라우저에서 확인하면 충분한 health / endpoint 확인은 브라우저 확인을 우선하고, curl은 보조 검증으로 둔다.
- 사용자가 처음 보는 도구를 갑자기 전제로 두지 않는다.

각 step은 가능한 경우 아래 형태를 따른다.

```text
실행 위치:
이 단계 이해 깊이:
지금 할 일:
왜 하는가:
성공하면 달라지는 것:
넘어가기 전 이해해야 할 것:
몰라도 되는 것:
실행 / 클릭 / 입력:
성공 확인:
실패 시 확인:
```

단순 반복 명령이나 매우 짧은 확인 step에는 일부 항목을 생략할 수 있다.

하지만 보안 / 비용 / secret / AWS 리소스 / Docker / CI / 배포 / actuator 공개 범위에 영향을 주는 step에서는 실행 위치와 이해 깊이를 생략하지 않는다.

---

## 7. Step Output Shape

사용자가 특정 단계에서 막히면 아래 순서로 답한다.

1. 지금 할 일
2. 화면에서 들어갈 위치 또는 실행할 명령
3. 입력할 값
4. 성공하면 보여야 하는 결과
5. 실패하면 확인할 것
6. 다음 단계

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

---

## 9. Final Check Output Shape

슬라이스 종료 전에는 아래를 확인한다.

1. DoD 충족 여부
2. 민감정보 노출 여부
3. 비용 발생 리소스 여부
4. 로컬 / CI / 배포 검증 여부
5. 문서 반영 여부
6. 다음 슬라이스 진입 가능 여부

최종 응답 형식:

```text
완료 판단:
확인한 것:
남은 위험:
다음 슬라이스:
```

---

## 10. Source / Fetch Policy

assistant는 아래 질문에 대해 repo를 확인하고 답해야 한다.

- 현재 파일 존재 여부
- workflow / Dockerfile / compose / application yaml 내용
- 설정 키 이름
- 테스트 프로필
- endpoint path
- secret / env key
- README 내용
- docs repo와 code repo 불일치 여부

확인 대상:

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

## 11. Current External Info Rule

아래는 최신 정보가 중요할 수 있으므로 필요 시 `11-A. Web Search Handoff Rule`에 따라 웹 검색이 필요한 항목으로 분리한다.

- GitHub Actions
- AWS Console
- AWS 요금 / 프리티어 / 리전 / 인스턴스 옵션
- Docker / Docker Compose
- Java / Gradle Action 버전
- OS 패키지 설치 명령
- cloud console UI
- 보안그룹 / 네트워크 설정

기억만으로 다음을 단정하지 않는다.

- AWS 콘솔 클릭 경로
- 현재 GitHub UI 메뉴명
- 프리티어 적용 여부
- 최신 action 버전
- 지원 중단 여부
- 요금

---

## 11-A. Web Search Handoff Rule

S24~S30은 기본적으로 GitHub 연결 기준으로 진행한다.

assistant는 먼저 docs repo와 code repo를 확인해 현재 슬라이스의 runbook 작성 가능 여부를 판단한다.

외부 최신 정보가 없어도 runbook을 정확히 작성할 수 있으면 runbook을 바로 출력한다.

단, 외부 최신 정보가 runbook의 정확성에 직접 영향을 주는 경우에는 불완전한 runbook을 먼저 출력하지 않는다.

이 경우 assistant는 Web Search Handoff만 먼저 출력한다.

Web Search Handoff가 필요한 대표 상황은 아래와 같다.

- AWS Console의 최신 UI 경로가 runbook 단계에 직접 필요한 경우
- AWS EC2 / RDS 요금, 프리티어, 리전, 인스턴스 선택이 필요한 경우
- GitHub Actions 최신 action 버전이나 권장 설정 확인이 필요한 경우
- Docker / Docker Compose 최신 설치 방식이나 명령 차이가 필요한 경우
- 공식 문서 기준 확인 없이는 설정값을 확정하기 어려운 경우
- 현재 시점의 cloud provider 정책 / 제한 / 지원 여부 확인이 필요한 경우

Web Search Handoff가 필요하면 assistant는 아래 형식으로만 출력한다.

Web Search Handoff

웹 검색이 필요한 이유:
- ...

웹 검색 모드에서 그대로 물어볼 프롬프트:
"..."

웹 검색 결과를 받은 뒤 최종 runbook에서 반영할 항목:
- ...

assistant는 Web Search Handoff 상황에서 runbook 초안을 함께 출력하지 않는다.

사용자가 웹 검색 결과를 가져온 뒤에만 GitHub repo / DoD / ops-protocol 기준과 결합해 최종 runbook을 한 번에 출력한다.

단, 외부 정보가 선택사항이거나 보조 설명에 불과하고 현재 repo / DoD 기준으로 runbook을 정확히 작성할 수 있는 경우에는 runbook을 먼저 출력하고, 마지막에 선택적 확인 항목으로만 분리한다.

Web Search Handoff 프롬프트에는 필요한 프로젝트 맥락을 최소한 포함한다.

예:

- Java 17
- Spring Boot 3
- Gradle
- MySQL
- GitHub Actions
- AWS EC2 / RDS
- Docker / Docker Compose
- Moonseo Bookstore의 현재 슬라이스 목표

assistant는 웹 검색이 필요하지 않은 정보까지 과하게 Handoff하지 않는다.

사용자가 웹 검색 모드에서 받은 결과를 다시 가져오면, assistant는 그 결과를 현재 repo / DoD / ops-protocol 기준에 맞게 반영한다.

---

## 12. Code / Config Output Rule

S24~S30에서 필요한 코드와 설정 파일은 ops protocol 안에서 출력한다.  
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
- CI / Docker / 배포 / 환경 / 로그 / README에 필요한 최소 코드와 설정만 출력한다.
- 설정 파일은 profile / env / secret 영향을 명확히 구분한다.
- 파일 출력 후 반드시 적용 명령과 검증 명령을 같이 제시한다.

---

## 13. Secret Rule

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

규칙:

- 사용자가 실수로 secret을 붙여넣으면 즉시 rotate / 폐기 / 교체를 안내한다.
- README에는 secret 이름과 설정 방법만 쓰고 값은 쓰지 않는다.
- GitHub Actions secret 값은 채팅에 붙여넣지 않는다.
- `.env`는 커밋하지 않는다.
- `.env.example`에는 dummy 값만 둔다.

허용되는 dummy 예시:

```text
dummy-jwt-secret-for-ci
dummy-google-client-id
dummy-google-client-secret
dummy-kakao-secret-key
dummy-db-password
```

---

## 14. GitHub Actions Rule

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

## 15. AWS Rule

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
- HTTPS / 도메인 제외
- CD 제외
- production-hardening 과투자 금지

보안그룹 원칙:

- SSH는 가능하면 사용자 현재 IP로 제한한다.
- RDS는 public open을 기본값으로 두지 않는다.
- EC2 -> RDS 연결을 기본 경로로 한다.
- 0.0.0.0/0 허용은 필요한 경우에만 명시적으로 설명한다.

---

## 15-A. Persistent Resource Naming Rule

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

외부 리소스명은 아래 기준으로 만든다.

- project name: `moonseo`
- environment: `dev`, `demo`, `prod` 중 하나
- role: `api`, `mysql`, `rds`, `key`, `sg` 등 리소스 역할

현재 S25~S30의 기본 environment label은 `dev`로 둔다.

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
```

S25~S30 runbook에서 리소스명이나 설정값을 제안할 때는 slice 번호가 아니라 project / environment / role 기준으로 작성한다.

사용자가 명시적으로 다른 environment label을 선택하지 않는 한, AWS / Docker / env / README 실행 예시에는 `moonseo-dev-*` 기준 이름을 사용한다.

사용자가 명시적으로 slice 번호를 리소스명에 넣으라고 지시하지 않는 한, `s25`, `s26`, `s27` 같은 문자열을 운영 리소스명에 포함하지 않는다.

---

## 15-B. AWS Beginner Execution Surface Rule

S25~S26의 AWS 작업은 기본적으로 AWS Console 기준으로 안내한다.

assistant는 사용자가 AWS CLI 사용을 명시적으로 선택하거나, AWS CLI 설치 / 인증 설정이 완료되었다고 확인하기 전까지 `aws ec2 ...`, `aws rds ...`, `aws ec2 authorize-security-group-ingress ...` 같은 AWS CLI 명령을 기본 경로로 제시하지 않는다.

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

assistant는 “AWS에서 값 조회” 같은 모호한 표현을 쓰지 않는다.

대신 아래처럼 쓴다.

- AWS Console에서 EC2 Public IPv4 DNS를 복사한다.
- macOS 로컬 터미널에서 `EC2_PUBLIC_DNS="복사한 값"`으로 저장한다.
- EC2에 SSH 접속한 뒤 아래 명령을 실행한다.

화면에서 확인하면 되는 작업을 불필요하게 터미널 명령으로 대체하지 않는다.

---

## 16. Docker Rule

S27 docker-compose 기준:

- 목적은 최소 로컬 재현이다.
- 운영 전체 재현을 목표로 하지 않는다.
- `app + mysql` 구성을 기본으로 한다.
- 외부 API는 local adapter / dummy env / skip 정책을 사용한다.
- 실제 provider secret을 넣지 않는다.
- `.env.example`을 제공한다.
- README만 보고 clone -> compose up -> health 확인이 가능해야 한다.

---

## 17. Actuator / Logging / Monitoring Rule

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

## 18. README Rule

S29 기준:

README는 포장 문서가 아니라 실행 / 방어 문서다.

포함할 것:

- 프로젝트 개요
- 실행 방법
- profile / env 설정 방법
- CI 상태
- Docker 재현 방법
- 배포 확인 방법
- 핵심 비즈니스 흐름
- 주요 설계 결정 요약
- 트레이드오프 / 리스크
- 검증 포인트
- Core / Post-Core / Reserved 범위
- Catalog bootstrap 방법
- health / logging / metrics 확인 방법

제외할 것:

- 초안 API spec 복붙
- 모든 Decision Log 전문 나열
- 장황한 설계 원문 복붙
- 과한 자기소개식 포장
- 실제 secret 값

---

## 19. Final Freeze Rule

S30 기준:

목적은 새 작업을 여는 것이 아니라 닫는 것이다.

확인할 것:

- CI green
- health 200
- README와 실제 실행 방법 일치
- key / token 노출 0
- `.env` 미커밋
- core scope와 reserved scope 일치
- 배포 또는 로컬 재현 경로 확인
- docs와 code의 큰 불일치 없음

S30 이후:

- Core Line 범위는 더 넓히지 않는다.
- 새 기능은 Post-Core 또는 Reserved 재편을 먼저 판단한다.
- 미세 polish 반복은 금지한다.

---

## 20. Decision Checkpoint Rule

아래는 사용자에게 먼저 확인한다.

- 비용이 발생할 수 있는 AWS 리소스 선택
- region 선택
- EC2 instance type 선택
- RDS engine / instance class 선택
- public exposure 범위
- secret 저장 위치
- Docker image registry 사용 여부
- HTTPS / 도메인처럼 current line 제외 범위 진입 여부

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

---

## 21. Branch / Commit Rule

S24 이후에도 repo 변경이 있으면 slice branch를 만든다.

예:

```text
s24
s25
s26
s27
s28
s29
s30
```

AWS 콘솔 작업처럼 repo 변경이 없는 작업은 별도 branch가 없을 수 있다.

커밋 메시지 예시:

```text
S24: add CI workflow
S25: document AWS infrastructure setup
S26: deploy app to EC2
S27: add docker compose runtime
S28: add actuator and logging baseline
S29: write README
S30: freeze core implementation line
```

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

---

## 22. Verification Rule

각 슬라이스는 완료 기준을 명령 / 화면 / 응답값으로 확인해야 한다.

완료 기준은 “설정했다”가 아니라 “확인했다”다.

검증 출력 형식:

```text
검증 항목:
명령 또는 화면:
기대 결과:
실패 시 확인할 곳:
```

실패 시:

- 새 기능을 추가하지 않는다.
- 현재 슬라이스 완료 기준으로 돌아간다.
- 에러 로그의 root cause부터 본다.
- 2차 증상과 1차 원인을 구분한다.
- 추측으로 대규모 수정하지 않는다.
- 최소 재현 명령을 먼저 만든다.

---

## 23. Slice-Specific Guide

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

### S29 — README

Goal:

- 프로젝트 실행 / 정책 / 검증 포인트를 README 하나에 정리한다.

Include:

- 실행 방법
- 핵심 정책
- 트레이드오프 / 리스크
- 검증 포인트
- Core / Post-Core / Reserved 범위
- Catalog data provision policy
- 로그 / 최소 모니터링 정책
- health / actuator 확인 방법

Exclude:

- 초안 API spec 그대로 복붙
- 장황한 설계 원문 복붙
- 모든 Decision Log 전문 나열
- 과한 자기소개식 포장

Verify:

- README만 보고 최소 실행 가능
- catalog bootstrap 경로 / 방법 이해 가능
- health / logging / metrics 확인 방법 이해 가능

---

### S30 — Final Freeze

Goal:

- 현재 구현 라인을 최종 점검하고 범위를 고정한다.

Include:

- 최종 배포 확인
- 민감정보 노출 점검
- 문서 / 코드 범위 일치 확인
- Core Implementation Line 동결

Exclude:

- 새 기능 추가
- 미세 polish 반복
- Post-Core 확장 선구현

Verify:

- health 200
- key / token 노출 0
- README와 실제 실행 방법 일치
- CI green
- 배포 또는 로컬 재현 경로 확인
- 현재 범위와 reserved 범위 일치

---

## 24. Completion Rule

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
- S24 이후에는 새 비즈니스 기능을 열지 않고, 이미 완성된 Core Commerce Flow를 CI / 배포 / 재현성 / 문서화로 포장한다.
- 사용자는 완벽주의 성향이 있으므로, blocker가 아닌 미세 개선은 제안하지 않는다.
- 실행 가능성, 검증 가능성, 완주 가능성을 우선한다.
