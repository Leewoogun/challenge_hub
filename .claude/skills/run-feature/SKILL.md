---
name: run-feature
description: "challenge 프로젝트의 기능 개발 전체 흐름을 지휘한다. 사용자가 기능을 요청하면 PM 허브 세션이 pm-lead 로서 스펙을 쓰고, 각 레포에 열린 Claude 세션(challenge-app / challenge-server / oathbound-challenges)에 SendMessage 로 일을 맡겨 계약 → 구현 → 문서화까지 end-to-end 실행. '기능 만들자', '이거 개발해줘', '신규 feature', 'challenge 기능' 같은 기능 단위 요청 시 반드시 이 스킬을 사용한다."
---

# Run Feature — challenge 기능 개발 오케스트레이터

challenge 사이드 프로젝트에서 하나의 기능을 end-to-end로 개발하는 통합 스킬. **PM 허브 세션(지금 이 세션)이 pm-lead** 이고, 모바일·백엔드 구현은 **각 레포 디렉터리에서 열린 별도 Claude 세션**에 `SendMessage` 로 맡긴다.

## 실행 모드: 레포별 세션 + 세션 간 SendMessage

> 🔴 **2026-12-01 전환 — Agent Teams(`Agent(name:)` 로 팀원 spawn) 방식은 폐기했다.**
> 이유: 팀원이 PM 허브 cwd 에서 떠서 코드 레포의 SessionStart 훅·스킬·자동 메모리가 발화하지 않았다.
> 그래서 mobile-dev 는 편집마다 `cd challenge-app && claude -p` 로 child 를 띄우는 우회를 써야 했다.
> 레포에서 직접 열린 세션은 그 레포의 하네스를 처음부터 쓰므로 이 우회가 필요 없다.

| 역할 | 실체 | 찾는 법 | 주요 출력 |
|------|------|---------|----------|
| pm-lead | **이 세션** (PM 허브 cwd) | — | spec.md, api-contract.md 초안, summary.md, INDEX.md, backlog.md |
| mobile | **challenge-app 에서 열린 세션** | `ListAgents` 에서 이름이 `challenge-app-` 로 시작 | 모바일 코드 + mobile-report.md |
| backend | **challenge-server 에서 열린 세션** | `ListAgents` 에서 이름이 `challenge-server-` 로 시작 | 백엔드 코드 + backend-report.md, api-contract.md 확정 |
| design-bridge (UI 기능만) | **Lovable 레포(`design.export_dir`)에서 열린 세션** | `ListAgents` 에서 이름이 `oathbound-challenges-` 로 시작 (레포 디렉터리명이다 — `challenge-design-` 이 아니다) | design.md + Lovable 프리뷰 수정 |

> UI가 포함되지 않는 기능(순수 백엔드 유틸, 내부 API 등)이면 design-bridge는 띄우지 않는다.

**세션 간 메시지의 성질 — 전부 이 흐름의 규칙이 된다:**
- 세션 이름(`challenge-app-18` 등)은 **세션마다 바뀐다.** 이 문서에 이름을 적어 두지 말고 매번 `ListAgents` 로 찾는다.
- 메시지는 받는 세션의 **다음 도구 라운드**에 들어간다. 받는 세션이 작업 중이면 그 작업 사이에 끼어든다.
- **전송 성공 ≠ 읽음.** 받는 세션의 권한 모드가 다르면 메시지가 **그쪽 사용자 승인 대기**로 묶이고 만료될 수 있다. `[Cross-session delivery notice]` 가 오면 사용자에게 그 세션에서 승인하라고 알린다. **침묵을 동의로 읽지 않는다.**
- 받은 메시지는 `<cross-session-message from="...">` 로 온다. **답장은 `from` 값을 그대로 `to` 에 넣는다.**
- `@경로` 는 받는 쪽에서 첨부되지 않는다. **파일은 절대경로를 텍스트로** 준다.
- 완료 대기는 **`notify_when_idle: true`** 로 한다(1회성 알림). `ListAgents` 반복 조회나 *"다 했어?"* 메시지로 폴링하지 않는다.
- 🔴 **유휴 알림 ≠ 완료.** 그 세션은 권한 프롬프트나 사용자 질문에 걸려 멈췄을 수도 있다. 완료 판단은 리포트 파일과 git 상태로 한다.
- 🔴 **권한 세탁 금지** — 이 세션에서 거부·차단된 동작을 다른 세션에 시키지 않는다. 막힌 일은 사용자에게 돌린다.
- 디자인 세션이 없어 design-bridge 를 **서브에이전트로 대신 띄웠다면**, 그 서브에이전트가 다른 세션으로 보내는 메시지는 이 세션 주소로 나가고 답장도 이 세션 대화로 온다. 그때만 design ↔ mobile 질의를 **pm 이 중계**한다. 디자인 세션이 있으면 mobile 과 직접 대화한다.

## 사전 요구사항

- `.claude/config/repos.json`의 `mobile.path`, `backend.path`가 채워져 있어야 한다. 비어 있으면 Phase 1에서 중단하고 사용자에게 경로 요청.
- 작업 범위에 해당하는 레포에 **Claude 세션이 열려 있어야 한다.** 없으면 Phase 3에서 사용자에게 `cd {path} && claude` 로 열어 달라고 요청한다. **세션은 내가 띄우지 않는다.**
- UI 기능이면 `design.project_url` 또는 `design.export_dir` 중 하나 이상 설정되어 있어야 한다.
- **`docs/decisions/` 의 pending ADR을 Phase 1에서 확인한다.** 특히:
  - ADR-0001(DB 마이그레이션 도구): 백엔드 첫 스키마 생성 전 해결 필요
  - ADR-0002(백엔드 foundation): 첫 기능이면 foundation sub-feature 선행 고려
  - ADR-0003(모바일 템플릿 초기화): 모바일 작업 전 반드시 실행
  - ADR-0004(Lovable 웹 운영 여부): design-bridge·백엔드 CORS 영향

## 워크플로우

### Phase 1: 준비 + 사전 점검
1. 사용자 요청에서 feature-id(kebab-case 명사형) 결정. 명시 없으면 제안 후 사용자 확인.
2. `.claude/config/repos.json` 로드 → `path` 유효성 + 각 repo의 `blockers` 배열 확인.
3. `docs/decisions/` 전체 ADR Read. `상태: pending`인 ADR 중 이 feature 범위에 영향을 주는 것을 식별.
4. **블로커가 있으면 진행 중단**:
   - 모바일 작업 포함인데 ADR-0003 미해결 → 사용자에게 초기화 실행 요청 후 대기.
   - 백엔드 작업 포함인데 ADR-0001 미해결 + 스키마 변경 있음 → 마이그레이션 도구 결정 요청.
   - 첫 백엔드 기능이고 ADR-0002 미해결 → `foundation` sub-feature 선행 제안.
5. 각 코드 레포 `git status` 실측 — 이전 feature 의 미커밋 변경이 남아 있으면 사용자에게 알린다(이번 작업과 섞인다).
6. `docs/features/{feature-id}/` 디렉토리 생성.
7. UI 포함 여부 판단 → design-bridge 포함 여부 결정.

### Phase 2: 기능 스펙 작성 (pm-lead 단독)
1. `feature-spec` 스킬 호출.
2. 산출물:
   - `docs/features/{feature-id}/spec.md` — 사용자 시나리오, 수용 기준, 모바일/백엔드 태스크 분해
   - `docs/features/{feature-id}/api-contract.md` — API 계약 **초안** (상태: `draft`)
3. UI 기능이면 이 Phase에서 디자인 세션에 착수 메시지(Phase 3 템플릿, 역할 = design-bridge)를 먼저 보내 디자인 자료 수집을 병렬로 맡긴다. 디자인 세션이 없으면 사용자에게 열어 달라고 하거나, 동의를 받아 `Agent(subagent_type: "design-bridge", name: "design-bridge")` 서브에이전트로 대신한다.

### Phase 3: 작업 세션 확인 + 착수 지시

**1. `ListAgents` 로 대상 세션을 고른다.**

- 이름이 레포 디렉터리명(`challenge-app-` / `challenge-server-` / `oathbound-challenges-`)으로 시작하는 세션만 대상이다. **다른 프로젝트 세션(carownerrenew, bbaektong 등)에는 절대 보내지 않는다.**
- **0개** → 사용자에게 그 레포에서 세션을 열어 달라고 요청하고 대기.
- **2개 이상** → 사용자에게 어느 쪽인지 묻고, 보낼 때 `"이름 [ref]"` 로 특정한다. 아무 쪽에나 보내면 두 세션이 같은 파일을 편집한다.
  > 선례(2026-09-02 `verification-photo-replace`, 팀 모드 시절): backend 가 계약 개정 통지를 **이전 feature 의 잔여 팀원**에게 보냈고, pm 도 그 보고를 읽고 이름을 거르지 못했다. 잔여 쪽이 *"배정 없이 착수하지 않는다"* 를 지켜서 파일 충돌이 안 났을 뿐이다. 레포 세션도 똑같이 **오래 살아 있는 세션**이다.
- 행이 **busy(작업 중)** 이면 착수 지시를 보내지 않는다. 사용자에게 그 세션이 무엇을 하는 중인지 확인한다. 끼어든 메시지가 진행 중인 다른 작업과 섞인다.

**2. 착수 메시지를 보낸다.** `SendMessage(to: "<세션 이름>", message: ..., notify_when_idle: true)`

첫 줄은 혼자 읽혀야 한다. 받는 쪽 사용자에게는 첫 줄만 미리보기로 보인다. 아래 항목을 빠짐없이 넣는다:

```
[challenge PM] feature `{feature-id}` {모바일|백엔드|디자인} 작업을 맡긴다 — 이전 feature 지시는 전부 종료됐다.

1. 먼저 Read (전부 절대경로):
   - {pm.path}/.claude/config/repos.json
   - {pm.path}/.claude/agents/{mobile-dev|backend-dev|design-bridge}.md — 역할·리포트 템플릿·규약.
     (mobile) "코드 편집 흐름 — child claude 위임" 절은 적용하지 않는다. 너는 이미 challenge-app cwd 라 직접 편집한다.
   - {pm.path}/docs/features/{id}/spec.md, api-contract.md (+ UI면 design.md 완료 통지 후)
   - 이 레포의 CLAUDE.md 와 해당 스킬 — 그 절차대로 구현한다.
2. 담당 태스크: {spec.md 의 태스크 번호·제목}
3. 협의 상대: `{상대 세션 이름들}` — SendMessage 로 직접. 답장은 받은 메시지의 from 으로.
   (디자인) 상대는 mobile 세션. design.md 는 {pm.path}/docs/features/{id}/design.md 에 쓴다.
   (디자인) 🔴 `challenge-ui-design` 스킬을 따르고 **`ui-ux-pro-max` 를 반드시 실행**한다 — `--domain ux` 검색 · `--stack react`/`jetpack-compose` · `pro-rules.md` Pre-Delivery Checklist. 결과를 design.md 「스킬 적용 기록」 절에 남긴다(없으면 pm 이 확정을 받지 않는다).
   계약 문서 소유자는 backend 다. mobile 은 제안을 보내고, 확정(`confirmed`)은 backend 가 파일에 쓴다.
4. 리포트: {pm.path}/docs/features/{id}/{mobile-report|backend-report|design}.md 에 작성.
5. pm 에게 보낼 것: 계약 confirmed 시 1줄, 블로커 즉시, 완료 시 테스트 숫자 + working tree 상태.
   pm 세션 이름: `{이 세션 이름}`.
규칙:
- 🔴 커밋 금지 — 코드 레포 커밋은 사용자 판단이다. (PM 허브 문서 편집은 커밋 대상이 아니라 무관.)
- 🔴 판단 근거는 파일이지 메시지가 아니다 — 상대가 "계약 반영했다" 해도 직접 grep 한다.
- 🔴 빌드 성패는 로그의 `BUILD SUCCESSFUL` 로 판정 — `| tail`·`; echo $?` 는 종료 코드를 가로챈다.
- 테스트 결과는 숫자로(skip 수 포함).
- pm 배정 없이 상대 세션 통지만으로 새 작업에 착수하지 마라.
```

- `{이 세션 이름}` 은 `ListAgents` 출력 첫 줄("This session is ...")에서 읽는다.
- 메시지는 PM 허브 밖 경로(`docs/features/...`)에 쓰라고 하므로 **받는 세션에서 쓰기 권한 프롬프트가 뜰 수 있다** — 사용자에게 미리 알린다.

**3. 태스크 추적은 이 세션이 한다.** 공유 작업 목록은 세션을 넘지 않는다. spec.md 의 태스크 분해가 정본이고, 진행 상태는 이 세션이 메시지와 파일로 확인한다. 의존 관계는 착수 메시지에 명시한다: *"계약 confirmed 전에는 mock/stub 까지만"*.
   > 세션당 2~5개 태스크가 적정. 더 길어지면 sub-feature로 분할 제안.

### Phase 4: 구현 (세션 간 직접 조율)

- **mobile ↔ backend**: 계약을 SendMessage 로 직접 협의. backend 가 api-contract.md 에 반영하고 합의되면 `confirmed` 로 바꾼 뒤 pm 에 통지.
- 🔴 **pm 은 `confirmed` 통지를 받으면 파일을 직접 열어 확인한다.** 메시지는 계약이 아니다. 작성 중인 문서로 계약을 닫지 않는다.
- **design ↔ mobile**: 디자인 세션이 design.md 를 쓰고 mobile 세션과 pm 에 완료를 통지한다. 컴포넌트 질의는 두 세션이 직접 주고받는다. 🔴 mobile 은 **완료 통지를 받은 design.md 만** 근거로 쓴다 — 작성 중인 파일을 읽고 구현하지 않는다. (서브에이전트 대체 시에만 pm 중계.)
- 디자인 세션이 Lovable 프리뷰를 고치면 **design.md 를 그 자리에서 맞추게** 한다(문서가 코드보다 낡는 사고 반복).
- 각 세션은 완료 시 리포트를 저장하고 pm 에 알린다. 유휴 알림(`notify_when_idle`)이 와도 **리포트 파일과 해당 레포 `git status` 로** 완료를 확인한다.
- 판정·지시를 보낼 때는 **지금 파일 상태로 동결해서** 보낸다(어느 파일의 어느 내용 기준인지 명시). 메시지가 상대의 수정과 엇갈린다.

**에스컬레이션:** API 계약 협의가 왕복 5회(또는 30분) 이상 진전 없으면 pm 이 **두 세션에 각각** 중재 라운드를 선언한다(세션 간에는 `to: "all"` 이 없다). 각자 근거를 정리해 제출 → pm 이 결정하거나 사용자에게 에스컬레이션.

### Phase 5: 통합 문서화 (pm-lead)
1. 리포트(`mobile-report.md` / `backend-report.md` / UI면 `design.md`)가 모두 있고, 완료 통지가 왔는지 확인. 빠진 쪽은 그 세션에 상태를 묻는다.
2. 각 코드 레포 `git status` 를 실측해 리포트의 *"Working tree 상태"* 와 대조.
3. `report-and-document` 스킬 호출.
4. 산출물:
   - `docs/features/{feature-id}/summary.md` — 통합 요약
   - `docs/features/{feature-id}/change-log.md` — Phase 2~4의 스펙/계약 변경 이력(변경이 있었다면)
   - `docs/features/INDEX.md`, `docs/backlog.md` 갱신

### Phase 6: 정리
1. 각 레포 세션에 **"`{feature-id}` 에서 손을 떼라 — pm 배정 없이 움직이지 마라"** 를 SendMessage 로 보낸다.
   ⚠️ 레포 세션은 사용자의 대화형 세션이라 **계속 살아 있고 이 feature 의 맥락을 들고 있다.** 다음 feature 착수 메시지 첫 줄의 *"이전 feature 지시는 전부 종료됐다"* 가 그래서 필요하다. 맥락이 너무 길어졌으면 사용자에게 그 세션 `/clear` 를 제안한다.
2. 디자인 세션(또는 대체 서브에이전트)에도 같은 종료 메시지를 보낸다. Lovable 레포 미커밋 변경도 완료 보고에 포함한다.
3. `_workspace/`가 생성되었다면 `docs/features/{id}/_workspace/`로 이동하여 보존(감사 추적용).
4. 사용자에게 완료 보고 — 생성 문서 경로, 엔드포인트 수, 미해결 이슈 요약, **레포별 미커밋 상태**.

## 데이터 흐름

```
사용자 기능 요청
    ↓
[PM 허브 세션 = pm-lead] → feature-spec → spec.md + api-contract.md(draft)
    ↓ ListAgents → SendMessage(착수, notify_when_idle)
    │   (UI면) [oathbound-challenges 세션] → design.md ──통지──→ [challenge-app 세션]
[challenge-app 세션] ←── 계약 SendMessage ──→ [challenge-server 세션]
     │                ↓ backend 가 반영              │
     │       api-contract.md(confirmed)              │
     ↓                                               ↓
모바일 레포 코드(자기 cwd)                   백엔드 레포 코드(자기 cwd)
     +                                               +
mobile-report.md(허브, 절대경로)            backend-report.md(허브, 절대경로)
     └──────────── Read + git status 실측 ───────────┘
                   ↓
           [pm-lead] → report-and-document
                   ↓
          summary.md + change-log.md + INDEX.md + backlog.md
```

## 에러 핸들링

| 상황 | 전략 |
|------|------|
| repos.json 경로 누락 | Phase 1에서 중단, 경로 요청. 가짜 경로로 진행 금지 |
| ADR pending + 범위 영향 | Phase 1에서 중단, 해당 ADR의 결정을 사용자에게 요청 (ADR-0001/0003 특히) |
| 백엔드 foundation 부재 (첫 기능) | sub-feature `foundation`을 먼저 제안하고 확정 후 진행 |
| 모바일 템플릿 미초기화 | ADR-0003의 `update_package.sh` 실행을 사용자에게 요청 후 진행 |
| 레포 세션 없음 / 2개 이상 | 사용자에게 열어 달라고 하거나 어느 쪽인지 묻는다. 추측해서 보내지 않는다 |
| 대상 세션이 busy | 착수 지시 보류, 사용자에게 확인 |
| `[Cross-session delivery notice]` (승인 대기·거부·만료) | 사용자에게 해당 세션에서 승인하라고 알린다. 그 사이 진행된 것으로 간주하지 않는다 |
| 유휴 알림이 왔는데 리포트 없음 | 그 세션에 상태를 1회 묻는다. 권한 프롬프트·사용자 질문에 멈춰 있을 수 있으니 사용자에게도 알린다 |
| 세션 장시간 무응답 | 1회 재시도 후 해당 영역 미완료 표기, 사용자에게 보고 |
| API 계약 합의 실패 | 2회 중재 라운드 후에도 실패 시 사용자 결정 요청 |
| 세션 간 API 상충 | api-contract.md에 A안/B안 병기, summary.md에 결정 근거 기록 |
| 빌드/테스트 실패 | 해당 report.md에 에러 전문 기록, summary.md 미해결 이슈로 반영 |
| 범위 과대 | Phase 3 직전에 sub-feature 분할 제안 |
| 디자인 자료 없음(UI) | design-bridge가 자료 수집할 동안 non-UI 태스크만 선행 착수 |

## 테스트 시나리오

### 정상 흐름: "유저 프로필 조회 기능 만들어줘"
1. Phase 1: feature-id = `user-profile-view`. repos.json 경로 검증 통과. 코드 레포 working tree 깨끗. UI 포함으로 판단.
2. Phase 2: spec.md(시나리오 1개, 수용 기준 3개) + api-contract.md 초안(`GET /api/users/{id}`) 작성. 디자인 세션 `oathbound-challenges-49` 에 착수 메시지.
3. Phase 3: `ListAgents` → `challenge-app-18`, `challenge-server-02`, `oathbound-challenges-49` 각 1개, 모두 idle. 착수 메시지(`notify_when_idle: true`), 협의 상대 세션 이름 포함.
4. Phase 4: server 세션이 응답 shape 구체화 → app 세션이 `createdAt` 포맷(`yyyy-MM-dd HH:mm:ss`), `name` nullable 여부 요구 → server 세션이 계약 `confirmed` 로 바꾸고 pm 에 통지 → pm 이 파일로 확인. 디자인 세션이 design.md 완료를 app 세션과 pm 에 직접 통지.
5. Phase 5: 리포트 2개 + design.md 확인, 두 레포 git status 대조, summary.md 생성, INDEX.md에 `user-profile-view` 행 추가.
6. 결과: `docs/features/user-profile-view/` 아래 `spec.md / api-contract.md / design.md / mobile-report.md / backend-report.md / summary.md` 생성.

### 에러 흐름: 계약 합의 실패
1. Phase 4에서 응답 필드의 nullable 여부에 결론이 나지 않는다.
2. 두 세션이 SendMessage 5회 주고받아도 합의 불가.
3. pm 이 두 세션에 각각 중재 라운드 선언 → 각자 근거 정리 제출.
4. 그래도 결정 불가 → 사용자 에스컬레이션.
5. 사용자 결정을 backend 세션이 api-contract.md 에 반영하고 `confirmed`. 나머지 Phase 진행.
6. summary.md의 "결정 사항" 섹션에 선택 근거 기록.

### 에러 흐름: 메시지 승인 대기
1. Phase 3 착수 메시지에 `[Cross-session delivery notice]` — app 세션이 권한 모드 차이로 승인 대기.
2. pm 은 사용자에게 *"challenge-app 세션에서 PM 메시지를 승인해 달라"* 고 알리고, 승인 전까지 app 쪽 착수를 가정하지 않는다.
