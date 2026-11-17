# 챌린지 마감 날짜 선택 — Summary

- **feature-id**: challenge-deadline-date
- **완료일**: 2026-11-16
- **상태**: **implemented** — 전 범위 구현·테스트 완료. 🔴 **양 레포 미커밋 · 미배포 · 앱 실기 미확인**
- **이슈**: challenge-app #2

## 구현 개요

마감을 `오늘 자정 / 내일 자정` 2지선다에서 **오늘 ~ 3개월 뒤 중 아무 날짜**로 넓혔다. 챌린지 성격은 그대로다 — 마감 전 사진 1장, 자정 배치 판정. 요청은 `deadlineType` enum 을 **삭제**하고 `challengeDate: "yyyy-MM-dd"` 하나로 교체했다(사용자 결정: 친구 한정 배포라 구버전 호환 없음). **마이그레이션 0 · 응답 shape 변경 0 · 중복 규칙 변경 0.**

기간이 하루에서 3개월로 늘면서 **"마감 = 오늘 또는 내일" 을 전제로 서 있던 것 3개가 거짓이 됐고**, 팀이 구현 중에 전부 찾아냈다 — 계약서 머리말 날짜(서명하지 않은 날짜가 DB 에 박제), 남은 시간 표기(`2184시간 12분`), 보관함 귀속(기권 건이 최대 3개월 안 보임). 앞의 둘은 이번에 고쳤고 마지막은 사용자 결정 대기다.

## 엔드포인트

| Method | Path | 상태 |
|--------|------|------|
| POST | `/api/v1/challenges` | implemented (요청 바디 교체 — `challengeDate` 필수, `deadlineType` 삭제. 미배포) |

## 화면 / UI 변경

- **생성 · 미션 입력**: 마감 카드 3개(`오늘 자정` / `내일 자정` / `날짜 선택`) + 바텀시트 캘린더(오늘 ~ +3개월). 표기 `M/d(요일) 24:00`. 부제 `오늘 반드시…` → `마감까지 반드시 해낼 것을 적어`. 미션 안내 `사진으로 인증할 수 있는 미션을 적어줘` — 🔄 2026-11-16 사용자 요청으로 **라벨 아래 텍스트 → `나의 미션` 라벨 옆 툴팁(?)** 으로 변경. 디자인시스템 신규 `ChallengeToolTip`(CarOwnerRenew `HmToolTip` 이식, 말풍선 `point`/`text.onPoint`) + `LabeledInputField.labelEndContent` slot. 툴팁 문구 = 제목 `사진으로 인증할 수 있는 미션을 적어줘` + 본문 `금연·금주처럼 안 하는 것을 지키는 미션은 사진으로 증명할 수 없어`. ⚠️ *"생성할 수 없다"* 로 적지 않은 이유: 생성 시점에 미션을 검사하는 곳이 없어 **거짓이 된다**(사용자 확인, A안)
- **수락 · 맹세 폼**: 미션 안내 툴팁 동일
- **남은 시간 (홈 카드 · 상세 헤드라인 · 수락 계약서 마감 행)**: 24시간 이상이면 `N일 X시간`(분 생략, `N일`). 24시간 미만은 무변경
- **계약서(서버 렌더)**: 머리말 날짜 = **서명한 날**, 마감 줄 = 선택 날짜 `24:00`. 오늘 마감이면 이전과 바이트 동일

## 주요 변경 파일

**백엔드** (challenge-server, 12파일 미커밋):
- `core/.../KstDeadlineCalculator.kt` — `DeadlineType`·`calculate(type)` 삭제, `scheduleFor(date)`·`isSelectable(date, now)`
- `controller/.../dto/ChallengeCommandDtos.kt` — `challengeDate: String?`
- `service/.../ChallengeCommandService.kt` — STRICT 파싱 + 범위 검증, `now` 1회 읽기 공유
- `service/.../ContractContent.kt` — `render(…, oathDate)` 머리말 분리
- `ChallengeHistoryService.kt` · `ChallengeRepository.kt` — KDoc 정정
- 테스트 6파일

**모바일** (challenge-app `feature/캘린더#2`, 21건 미커밋):
- 삭제 `domain/model/.../DeadlineType.kt` · 신규 `feature/challenge/create/.../component/DeadlineCalendarSheet.kt`
- `ChallengeCreateInput` · `ChallengeCreateBody` · `ChallengeMappers`
- `core/utils` `KstDeadline.kt` · `DeadlineAbsoluteText.kt` · `RelativeTimeFormat.kt`
- `feature/challenge/create` State · Effect · ViewModel · Route · `DeadlineSelector` · `MissionInputScreen`
- `feature/challenge/oath` `OathFormScreen`

## 테스트 결과

- **백엔드**: **733/733 passed, 0 skipped** (Testcontainers 실기동 — colima). baseline 711/711 → 회귀 0, 순증 +22. 형식 오류 STRICT 파싱은 뮤테이션으로 확인(`ofPattern` 으로 바꾸면 `2026-09-31` 테스트 실패). throwaway Postgres 16 실기동 2회 — 3개월 뒤 생성 → 받은 도전장 → 수락 `IN_PROGRESS` 왕복 + 거부 4종(범위 밖·없는 날짜·구 앱 본문·중복) 전부 HTTP 200 + 700 확정 문구
- **모바일 Android** `testDebugUnitTest`: **232/232 passed** — utils 67 · remote:datasource 39 · create 26 · oath 17 · home 24 · detail 59
- **모바일 iOS** `iosSimulatorArm64Test`: **193/193 passed** (5개 모듈). `:remote:datasource` 는 **기존 결함으로 컴파일 불가**(이번 변경 무관 — 백로그 🔴 기존 항목)
- 숫자는 pm 이 앱 XML 을 직접 집계해 대조했다(일치). 서버 숫자는 backend-report 기준
- grep: 앱 `DeadlineType|deadlineType|daysAhead` **0건** / 서버 `DeadlineType|deadlineType` **3줄**(2026-07-31 실측 이력 2 + 구 앱 본문 테스트 1 — 의도된 예외)

## 결정 사항

| 결정 | 내용 | 근거 |
|---|---|---|
| 챌린지 성격 | 그 날짜까지 사진 1장 — 매일 인증 아님 | 사용자. 다중일은 인증 구조가 바뀌는 별개 규모 |
| 범위 | KST 오늘 ~ `plusMonths(3)` 양끝 포함, 말일 clamp | 사용자 "3개월". 서버·앱 clamp 동작이 같아 결과 일치 |
| 수락 기한 | **없음** — 수락 시점부터 마감까지 | 사용자: "말로 합의하고 거는 경우가 대부분". pm 의 +48h·`accept_deadline` 제안 철회 |
| 하위 호환 | **없음** — `deadlineType` 서버·앱 완전 삭제 | 사용자: 친구 한정 배포. 구 빌드는 *생성만* `마감을 선택해주세요` |
| 형식 오류 경로 | **B — String 수신 + STRICT 파싱** | A(`@JsonFormat`)는 SMART resolver 라 `2026-02-30` 을 **`2026-02-28` 로 조용히 받는다**(jshell + 프로젝트 ObjectMapper 실측) |
| 계약서 머리말 | 서명일(`createdAt`), 마감 줄은 `challengeDate` | 11/16 서명이 "2027년 2월 16일 … 맹세한다" 로 박제되는 것을 실기동으로 재현. 소급 수정 불가 문서라 배포 전에 닫음 |
| 남은 시간 표기 | 24h 이상 `N일 X시간` | 이 feature 를 내는 즉시 홈에 `2184시간` 이 뜬다 |
| 사진 증명 불가 미션 | 이번엔 안내 문구만, AI 사전 판별은 별도 이슈 | 지금은 fail-open 이라 금연 미션 = 아무 사진이나 올리면 이김 |
| 중복 규칙 | 현행(쌍+날짜) 유지, 문구만 날짜 중립 | 1:1:1 단계에서 어차피 재설계 |
| 바텀시트 | feature `component/` 에 Material3 `ModalBottomSheet` | 디자인시스템에 없음(pm spec 오기 정정) |

## 이번 feature 의 수확 — *"오늘 또는 내일"* 위에 서 있던 것들

규칙(마감 범위)을 바꾸자 **코드는 하나도 안 깨지고 그 규칙의 결과를 전제로 쓴 것들이 거짓이 됐다.** 전부 테스트가 초록인 채였다.

1. **계약서 머리말** — `$date` 가 `challengeDate` 였다. 그동안 "맹세한 날 = 마감 날" 이 우연히 참이었고 `ContractContentTest` 가 그 *우연*을 규칙으로 고정하고 있었다. (backend 적발)
2. **남은 시간 유틸** — 일 단위가 없었다. 48시간 상한이 그걸 가렸다. (mobile 적발)
3. **보관함 하한 불변식** — *"`challengeDate` 는 생성 시점의 오늘 또는 내일이라 하한이 내려가지 않는다"*. 🔴 **pm 이 spec 에 "여전히 참" 이라고 적었는데 거짓이었다** — 기권이 마감 전에 `COMPLETED` 를 만들기 때문이다. pm 은 "마감 = 결과가 나온 달" 을 전제로 깔았고 기권을 빼먹었다. (backend 적발)

> 🔑 세 건 모두 **구현 지시서에 없던 것**을 팀원이 *"규칙을 바꿨으니 그 결과를 근거로 쓴 문장을 훑는다"* 로 찾았다. 그 훑기가 없었으면 1은 배포 첫날부터 서명 문서에 거짓 날짜를 박제했다.

pm 자기 정정 **4건** — 디자인시스템 바텀시트(없음) · grep 예외 2줄(실은 3줄) · 보관함 불변식 "참"(거짓) · `GlobalExceptionHandlerTest` 가 `deadlineType` 을 **입력으로 쓴다**고 적음(실은 이력 기록, 코드를 열기 전에 단정).

## 미해결 이슈

- [ ] 🔴 **양 레포 미커밋 · 미배포** — server 12파일 · app 21건. 🔴 **호환 계층이 없어 서버·앱을 같이 내야 한다** — 한쪽만 나가면 그 사이 **챌린지 생성이 전부 실패**한다(`마감을 선택해주세요`). 배포 후 친구들에게 App Distribution 업데이트 안내
- [ ] 🔴 **앱 실기·프리뷰 미확인** — 3카드 폭에 `12/31(목) 24:00` 한 줄 수용 · 바텀시트 동작/높이 · 캘린더 범위 밖 탭 차단 · 새 서버와의 실제 생성 왕복
- [x] ✅ **2026-11-16 해소 — 보관함 귀속 월 = `LEAST(challenge_date, completed_at::date)`** (사용자 결정 → ddl-backend 후속 구현, server 740/740 · 0 skip · 실기동으로 기권 건이 기권한 달에 노출 확인. 상세 [backend-report.md](./backend-report.md) "후속: 보관함 귀속 월"). ⚠️ pm 이 처음 "completedAt 월" 로 제안했으나 **월말 정상 판정이 다음 달로 밀리는 반례**로 정정. 기권 카드의 날짜 표기는 마감일 그대로(수용). 이하 원문 — ~~기권한 먼 날짜 챌린지가 보관함에서 최대 3개월 안 보인다~~ — 사용자 결정 대기. pm 추천 = 보관함 귀속을 `completedAt` 월로(정상 판정이면 지금과 같은 달, 기권이면 기권한 달). 보관함 계약·쿼리 변경이라 별도 작업
- [ ] 🟢 `V6` 마이그레이션 컬럼 주석 `TODAY 선택 시` 낡음 — 다음 마이그레이션 때 `COMMENT ON` 동반
- [ ] 🟢 기기 시계가 서버보다 늦으면 자정 직후 `오늘` 이 반복 700 — **수용**(spec 리스크)
- [ ] 🟢 Lovable `challenge-new.tsx:30` 의 *"date picker 채택 안 함"* 주석 낡음 · 노션 기획서 마감 규칙 — 사용자 확인
- 기존 결함(이번 변경 무관): `:remote:datasource` iOS 테스트 컴파일 불가 — 백로그 🔴 기존 항목에 실측 갱신

## 참조
- [spec.md](./spec.md)
- [api-contract.md](./api-contract.md) (confirmed v3)
- [backend-report.md](./backend-report.md)
- [mobile-report.md](./mobile-report.md)
- [change-log.md](./change-log.md)
