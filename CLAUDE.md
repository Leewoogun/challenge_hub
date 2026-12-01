# challenge_hub — PM 하네스

이 레포는 challenge 사이드 프로젝트의 **PM 허브**다. 제품 코드는 없고, 스펙·API 계약·구현 보고·진행 현황만 둔다.

## 역할 분담
- 모바일/백엔드 코드는 각 레포에서 수정한다. 이 레포에서 직접 편집하지 않는다.
- 연관 레포 경로는 `.claude/config/repos.json`에 등록되어 있다 — 작업 전 읽고 따르라.

## 기능 단위 작업 진입점
사용자가 "○○ 기능 만들자", "신규 feature", "기능 개발" 같은 요청을 하면 `run-feature` 스킬을 사용한다(`.claude/skills/run-feature/SKILL.md`).

### 사전 조건 (레포별 세션)
- 작업할 레포마다 **그 레포 디렉터리에서 Claude 세션을 열어 둔다** — `challenge-app`, `challenge-server`, (UI면) Lovable `challenge-design/oathbound-challenges`. 이 허브 세션이 `ListAgents` 로 찾아 `SendMessage` 로 일을 맡긴다. 세션을 대신 띄우지 않는다.
- 🔴 2026-12-01 Agent Teams(`Agent(name:)` 팀원 spawn) 방식은 폐기했다. 팀원이 허브 cwd 에서 떠서 코드 레포의 훅·스킬·메모리가 발화하지 않았기 때문이다(mobile-dev 의 child claude 우회가 그 증상).

### 흐름 (세션 간 SendMessage)
1. 이 허브 세션이 pm-lead 로서 `feature-spec`으로 스펙 + API 계약 초안 작성. UI면 Lovable 레포 세션(`oathbound-challenges-*`)이 design-bridge 역할을 맡는다.
2. `ListAgents` 로 `challenge-app-*` / `challenge-server-*` / `oathbound-challenges-*` 세션을 찾아 착수 메시지 발송(`notify_when_idle: true`). 메시지에 허브의 `.claude/agents/{mobile-dev|backend-dev|design-bridge}.md` 절대경로를 주어 역할·리포트 템플릿을 읽게 한다.
3. 두 세션이 **서로 SendMessage**로 API 계약 확정 → 각자 자기 cwd 에서 구현. 계약 문서 확정은 backend 세션이 쓴다. 리포트는 허브 `docs/features/{id}/` 에 절대경로로 쓴다.
4. pm-lead가 리포트 + 각 레포 `git status` 실측 후 `report-and-document`로 summary.md + INDEX.md 작성.

상세 절차·착수 메시지 템플릿은 `run-feature` 스킬.

### 세션 간 메시지 한계 (인지)
- **세션 이름은 세션마다 바뀐다** — 매번 `ListAgents` 로 찾는다. 다른 프로젝트 세션(carownerrenew, bbaektong 등)에 보내지 않는다. 같은 레포 세션이 둘 이상이면 사용자에게 묻는다.
- **전송 성공 ≠ 읽음** — 권한 모드가 다른 세션은 메시지를 사용자 승인 대기로 묶는다. 침묵을 동의로 읽지 않는다.
- **유휴 알림 ≠ 완료** — 권한 프롬프트·질문에 멈췄을 수 있다. 완료는 리포트 파일과 git 상태로 판단.
- **레포 세션은 오래 산다** — 이전 feature 맥락을 들고 있으므로 착수 메시지에 "이전 지시 종료"를 명시한다.
- 디자인 세션이 없어 design-bridge 를 서브에이전트로 대신 띄우면, 그 세션 간 메시지는 허브 주소로 나가고 답장도 허브로 온다 — 그때만 design ↔ mobile 질의를 허브가 중계.
- **토큰 사용량 큼** — 세션마다 별도 Claude 인스턴스.

## 문서 위치
- `docs/features/{feature-id}/` — 기능별 문서 묶음
  - `spec.md`, `api-contract.md`, `mobile-report.md`, `backend-report.md`, `design.md`(UI), `summary.md`, `change-log.md`
- `docs/features/INDEX.md` — 전체 현황 (신규 feature 완료 시 갱신)
- `docs/backlog.md` — 프로젝트 전반의 TODO/미해결/대기 항목 통합 백로그 (각 feature 종료 시 `report-and-document` 스킬이 자동 갱신, "백로그 정리해줘" 요청으로 임의 시점 단독 갱신 가능)
- `docs/backlog-archive/{YYYY-MM}.md` — 백로그 "최근 완료"가 10건 초과 시 월별 아카이브
- `docs/design-system/` — 토큰/색상 카탈로그 (`tokens.md`, `colors.md`)
- `docs/status/{YYYY-Www}.md` — 주간 리포트 (`weekly-status` 스킬)
- `docs/decisions/` — ADR 용

## 규칙
- feature-id는 kebab-case 명사형. `user-login` (O), `viewUserProfile` (X).
- `api-contract.md` 상태 전이: `draft` → `negotiating` → `confirmed`. `confirmed` 후 변경은 `change-log.md`에 기록.
- **시간 포맷은 `yyyy-MM-dd HH:mm:ss` (날짜 전용은 `yyyy-MM-dd`), 전부 KST 기준** — [ADR-0010](docs/decisions/0010-datetime-model-localdatetime.md). **ISO-8601이 아니다**(ISO는 `T` 구분자를 요구한다). `T`·`Z`·offset·밀리초를 붙이지 않으며, 서버·모바일 양쪽이 `T` 구분자와 `Z` suffix를 **거부하고 그 거부를 테스트로 고정**하고 있다. 타입은 서버 `java.time.LocalDateTime`/`LocalDate`, 모바일 `kotlinx.datetime.LocalDateTime`/`LocalDate`. DB는 `timestamp without time zone`에 **KST 벽시계 값**으로 저장한다(컬럼 주석에 명시됨).
- 페이지네이션은 프로젝트 전체에서 한 방식으로 통일 — **커서 방식** ([ADR-0012](docs/decisions/0012-list-pagination-cursor.md), 2026-09-01 accepted. notification-list 가 최초 도입). shape(🔴 2026-10-26 [ADR-0014](docs/decisions/0014-pagination-page-end-flag-and-key-naming.md)로 개정 — 구 `cursor`/`nextCursor`/`hasNext 금지`는 폐기): `?next{Entity}Id={직전 응답값}&size=N` → 응답 **nullable `next{Entity}Id`**(= **다음 페이지 첫 항목의 id**, 요청은 **포함 경계** `id <= :next{Entity}Id`) + **`isPageEnd: Boolean`**. 🔴 **두 값은 서버가 한 출처에서 만들고 불변식 `isPageEnd == (next{Entity}Id == null)` 을 테스트로 고정** — 끝 신호가 둘이라 이게 유일한 방어다. 🔴 앱은 멈춤 판단에 `isPageEnd`, 다음 요청엔 응답의 `next{Entity}Id` 를 그대로 — *"목록 마지막 항목의 id 를 꺼내 쓴다"* 는 규칙의 사본을 앱에 두지 않는다. 🔴 **정렬·커서 키는 `id DESC`, `created_at` 이 아니다** — `created_at` 은 엔티티가 실어 보내는 값이라 시계 보정에 밀리면 삽입 순서와 어긋나고, 커서가 그 위에 서면 **어긋난 구간이 예외도 로그도 없이 건너뛰어진다.** **표시는 시각, 순서는 id** — 응답의 `createdAt` 은 화면에 그리라고 있는 것이지 정렬하라고 있는 것이 아니다. ⚠️ **기존 목록 6종은 지금 따라 고치지 않는다** — 미완성이 아니라 결정이다(사유는 ADR §적용 범위). **적용 확대의 트리거는 규모 신호이지 이 규칙의 존재가 아니다.** 단 **머리에 append 되는 목록(피드·타임라인·알림류)은 규모 신호를 기다리지 않는다** — offset 의 실패가 규모와 무관하기 때문이다. 정렬 축을 검증할 때는 **두 축을 갈라놓는 시드**를 써라(ADR §차등 검증) — 안 그러면 그 테스트는 아무것도 증명하지 않는다.
- **비율 표기(승률·패율)의 분모는 총 챌린지 수(무승부 포함)** — 서버 `lossRateOf` 선례를 전 화면에 승계 (2026-08-26 확정, mypage design §1.2.5). ⚠️ **Lovable 목데이터(mypage 승률 70%)는 무를 뺀 산수라 이 규칙과 어긋난다** — 정본 목데이터를 보고 분모를 바꾸지 마라, 이 규칙이 이긴다. 반올림은 서버와 동일하게 HALF_UP.
- summary.md의 테스트 결과는 반드시 숫자로: "단위 12/12 passed" (O), "테스트 통과" (X).
- 개별 에이전트를 우회하여 mobile/backend 레포에 직접 커밋하지 않는다.

## 참고
- 에이전트: `.claude/agents/` (pm-lead, mobile-dev, backend-dev, design-bridge)
- 스킬: `.claude/skills/` (run-feature, feature-spec, api-contract, report-and-document, weekly-status)
- 하네스 구조 상세는 각 파일의 frontmatter description과 "팀 통신 프로토콜" 섹션 참조.
