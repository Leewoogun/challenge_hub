# 챌린지 마감 날짜 선택 (challenge-deadline-date)

- **feature-id**: challenge-deadline-date
- **owner**: pm-lead
- **상태**: implemented (2026-11-16 — [summary.md](./summary.md))
- **생성**: 2026-11-16
- **이슈**: challenge-app #2
- **선행 feature**: [challenge-create](../challenge-create/spec.md) — 그 spec §비범위의 *"다중일 챌린지 — 마감은 오늘/내일 2지선다 고정"* 을 **부분 해제**한다(아래 §배경).

## 배경 / 문제

마감이 `오늘 자정` / `내일 자정` 2지선다라, "다음 주 금요일까지 책 한 권", "월말까지 5kg" 처럼 **하루를 넘는 약속을 걸 방법이 없다.** 사용자는 친구와 말로 먼저 합의하고 앱에서 거는 패턴이 대부분이라 기간이 하루로 묶이는 게 실사용의 걸림돌이다.

이번 feature 는 **마감 날짜만 넓힌다.** 챌린지의 성격은 그대로다 — **마감 전 아무 때나 사진 1장으로 인증**하고(교체 가능, `verification-photo-replace`), 자정 배치가 판정한다.

> 🔴 **"다중일 챌린지"(매일 인증)는 여전히 범위 밖이다.** challenge-create 가 date picker 를 기각한 이유가 *"다중일로 범위가 번진다"* 였고, 이번 해제는 **날짜 선택**만이지 **인증 구조**가 아니다. 2026-11-16 사용자 확정.

## 확정된 결정 (2026-11-16 사용자 협의)

| # | 항목 | 결정 |
|---|---|---|
| D1 | 챌린지 성격 | **그 날짜까지 사진 1장 인증** — 현행 구조 유지. 매일 인증 아님 |
| D2 | 선택 범위 | **KST 오늘 ~ 오늘 + 3개월(달력 기준), 양끝 포함.** 서버 `LocalDate.plusMonths(3)`, 앱 `LocalDate.plus(3, DateTimeUnit.MONTH)` — 둘 다 말일로 clamp 하므로 결과가 같다(11/30 → 2/28) |
| D3 | 도전장 수락 기한 | **두지 않는다 — 현행 유지.** 상대가 수락한 시점부터 마감까지 진행한다. 미응답 도전장은 마감까지 받은 도전장 목록에 남는다(lazy expiry 현행). 사용자 근거: *"말로 합의하고 거는 경우가 대부분"* |
| D4 | 같은 친구와의 중복 | **현행 규칙 유지** — `(두 사람, challengeDate)` 가 같을 때만 중복. 문구만 날짜 중립으로 수정. 근거: 이 unique index 는 1:1:1 단계에서 어차피 재설계 대상이다 |
| D5 | 요청 형식 | `challengeDate: "yyyy-MM-dd"` **필수**로 교체. 🔴 **`deadlineType` 은 서버·앱 양쪽에서 완전히 제거한다 — 구버전 하위 호환 없음.** (2026-11-16 사용자 결정: *"친구들끼리만 쓰는 앱이니까 구 버전 대응 굳이 하지 말고 깔끔하게 제거"*. 같은 날 pm 이 제안했던 "deprecated 로 계속 받기" 안을 대체) |
| D6 | 사진으로 증명 불가능한 미션(금연·금주 등) | **이번엔 안내 문구만.** AI 사전 판별은 별도 이슈로 분리(백로그 등재) |
| D7 | 1:1:1 다인 챌린지 | **다음 단계.** 이번 설계에 다인 대비 코드를 넣지 않는다 |

### 왜 timestamp 가 아니라 날짜인가
*"클라이언트는 timestamp 를 보내지 않는다"* (challenge-create 계약 §DeadlineType) 원칙은 **그대로 지켜진다.** 앱은 **날짜**를 고르고, 그 날짜의 끝(익일 00:00 KST)은 서버가 `KstDeadlineCalculator.endOfDay` 로 만든다. 기기 시계가 틀려도 앱이 보낼 수 있는 것은 서버가 검증하는 범위 안의 날짜뿐이다.

## 사용자 시나리오

1. (챌린저) 생성 마법사 미션 입력 단계 → 마감 카드 3개 중 `오늘 자정` / `내일 자정` 탭 → 해당 날짜로 선택됨
2. (챌린저) `날짜 선택` 카드 탭 → 바텀시트 캘린더(오늘 ~ 오늘+3개월만 선택 가능) → 날짜 탭 → 시트 닫힘, 카드에 `11/20(금) 24:00` 표시
3. (챌린저) 영혼의 맹세 서명 → `POST /challenges` 에 `challengeDate` 전송 → `PENDING` 생성
4. (상대) 받은 도전장에서 수락 → 그 시점부터 마감까지 진행. 인증은 마감 전 아무 때나 1장
5. (챌린저, 자정 경계) 23:59 에 `오늘` 을 골라 둔 채 00:00 이후 전송 → 서버가 과거 날짜로 거부 → 스낵바 + 앱이 "오늘" 기준을 다시 계산해 카드를 갱신

## 수용 기준 (Acceptance Criteria)

### 서버
- [ ] `challengeDate` 로 생성하면 `challenges.challenge_date` = 그 날짜, `deadline` = **그 날짜 + 1일 00:00:00** 로 저장된다
- [ ] 범위 경계: 서버 KST 오늘(`now.toLocalDate()`) 과 `오늘.plusMonths(3)` 은 **허용**, 어제와 `plusMonths(3) + 1일` 은 **700 거부** — 4건 모두 테스트로 고정
- [ ] 말일 clamp: `now` = 11/30 → 2/28 허용 · 3/1 거부(평년 기준) 테스트로 고정
- [ ] 형식 오류(`"2026/11/20"`, `"2026-11-20 00:00:00"`, `"2026-02-30"`) 는 **HTTP 400 이 아니라 HTTP 200 + code 700** 으로 거부된다
- [ ] `challengeDate` 가 없으면 `마감을 선택해주세요` (700) — 🔴 **구 앱 요청(`deadlineType` 만 실림)이 정확히 이 경로로 떨어진다.** 이 케이스를 테스트 1건으로 고정한다(Jackson 이 모르는 필드를 무시하므로 500 이 아니라 이 700 이 나가는 것까지)
- [ ] 🔴 **서버 코드에 `DeadlineType` · `deadlineType` 이 남지 않는다** — `grep -rn "DeadlineType\|deadlineType" --include='*.kt'` 결과가 **3줄뿐**이다 — `GlobalExceptionHandler.kt` · `GlobalExceptionHandlerTest.kt` 의 2026-07-31 실측 이력 2줄 + **구 앱 요청 테스트 1건의 본문**(이 수용 기준 자체가 구 필드명을 본문에 실어야 성립한다 — ~~2줄~~ 은 pm 오기, ddl-backend 정정) (KDoc 포함, T-B3 참조)
- [ ] 같은 친구·같은 `challengeDate` 중복 시 새 문구(계약 §1 에러 표)로 거부되고, **다른 날짜면 생성된다**
- [ ] 계약서 본문의 `· 마감: M/d 24:00` 이 선택한 날짜로 렌더된다(`ContractContent` — 3개월 뒤 날짜 1건 테스트)
- [ ] throwaway DB 실기동 1회 — 3개월 뒤 날짜로 생성 → 받은 도전장 목록에 노출 → 수락까지 왕복 (메모리 *"테스트 통과 ≠ 기동 성공"*)

### 모바일
- [ ] 마감 카드가 3개(`오늘 자정` / `내일 자정` / `날짜 선택`)이고, **선택 강조는 선택된 날짜에서 파생**된다 — 날짜 == 오늘 → 오늘 카드, == 내일 → 내일 카드, 그 외 → 날짜 선택 카드(보조 문구에 그 날짜)
- [ ] 캘린더 `boundary` = 오늘 .. 오늘 + 3개월 — 범위 밖 날짜는 탭되지 않는다
- [ ] 🔴 **보여준 날짜 = 보낸 날짜** — 전송값은 State 가 들고 있는 `LocalDate` 이며, 전송 시점에 `now` 로 다시 계산하지 않는다(자정 경계에서 카드 표기와 전송값이 갈라지는 것을 막는다)
- [ ] 생성 실패(어떤 코드든) 시 스낵바 + "오늘" 기준(빠른 선택 날짜·캘린더 boundary)을 재계산한다. 선택된 날짜가 새 범위 밖이면 기본값(오늘)으로 되돌린다
- [ ] 마감 표기는 `M/d(요일) 24:00` — 예 `11/20(금) 24:00`. 생성 화면 3카드 모두 적용
- [ ] 미션 입력란(생성 + 수락 시 상대 미션 입력 2곳)에 **사진으로 인증할 수 있는 미션** 안내 문구가 보인다 — 🔄 2026-11-16 사용자 요청으로 **`나의 미션` 라벨 옆 툴팁**으로 변경(디자인시스템 `ChallengeToolTip` 신설)
- [ ] 요청 바디에 `deadlineType` 이 **실리지 않는다** (Remote DTO 테스트로 고정)
- [ ] **남은 시간 표기에 일 단위** (2026-11-16 ddl-mobile 적발 → pm 범위 편입) — `toRelativeKoreanString`(`RelativeTimeFormat.kt:23`) 이 `"X시간 Y분"` 까지만 만들어 3개월 마감이 **`"2184시간 12분"`** 으로 나온다(홈 카드·상세 헤드라인·수락 계약서 마감 행 3곳). 규칙: **24시간 이상 → `"N일 X시간"`(분 생략), X=0 이면 `"N일"`** / 24시간 미만은 기존 그대로 / `"곧 마감"`·`"마감"` 반환 경계 그대로. 유틸 + 테스트만 수정, 호출부 3곳 무변경. 경계 테스트: 23시간 59분 · 24시간 정각 · 24시간 1분 · 48시간 · 2184시간
- [ ] 🔴 **앱 코드에 `DeadlineType` · `deadlineType` · `daysAhead` 가 남지 않는다** — grep 0건 (테스트·Preview 포함)
- [ ] ViewModel 테스트: 빠른 선택 2종 · 캘린더 선택 · 실패 후 재계산 · 범위 밖 복귀 — 숫자로 보고

## 비범위 (Out of Scope)

- **매일 인증(다중일) 챌린지** — D1
- **도전장 수락 기한** — D3. `accept_deadline` 컬럼 제안은 철회됨
- **1:1:1 다인 챌린지** — D7. 미결 사항은 백로그에 등재
- **AI 미션 판별 사전 체크** — D6. 별도 이슈
- **상세 화면·계약서의 요일 표기** — 요일은 *고르는 순간*의 방향감 용도라 생성 화면에만 둔다. `deadlineAbsoluteText`(상세)·`ContractContent`(계약서) 의 **요일** 표기는 변경 없음
  - ⚠️ 이 줄은 *요일*에 관한 비범위다 — 계약서 **머리말 날짜**는 범위 안이다(아래). 2026-11-16 ddl-backend 적발: `ContractContent.kt:58` 머리말 `"$date, A와 B는 … 맹세한다."` 의 `$date` 가 `challengeDate` 라, 새 규칙에선 11/16 서명이 *"2027년 2월 16일 … 맹세한다"* 로 **DB 에 박제**된다(소급 수정 불가). → **머리말 = `createdAt.toLocalDate()`(서명일), 마감 줄 = `challengeDate 24:00` 유지**로 pm 승인. 오늘 마감이면 두 값이 같아 기존 출력 1바이트도 안 바뀐다. 마이그레이션 0
- **구버전 앱 호환** — D5. 서버 배포 후 구 빌드는 챌린지 **생성만** 실패한다(`마감을 선택해주세요`). 조회·수락·인증 등 나머지는 영향 없다. 강제 업데이트 장치는 만들지 않는다 — 친구들에게 App Distribution 새 빌드 설치를 안내한다
- **Lovable 반영** — ADR-0004 참조 전용. 단 `challenge-new.tsx:30` 의 기각 주석이 낡게 되므로 리스크에 기재

## 태스크 분해

### 백엔드 (backend-dev)
- [ ] **T-B1**: `KstDeadlineCalculator` — `DeadlineType` enum 과 `calculate(type, now)` **삭제**, 날짜 입력 경로로 교체: `scheduleFor(date)` (= `endOfDay` 재사용) + 범위 판정 함수(`now` 명시 인자). `KstDeadlineCalculatorTest` 의 enum 케이스는 날짜 케이스로 **이관**(자정 경계·연말 케이스는 버리지 말고 날짜 입력으로 옮긴다)
- [ ] **T-B2**: `CreateChallengeBody` — `deadlineType` **삭제**, `challengeDate` 필수 추가(형식 오류가 700 이 되도록 수신 타입 결정 — 계약 §1 백엔드 주의사항). `ChallengeCommandController`·`ChallengeCommandService.create` 시그니처 교체. 중복 문구 교체. 응답 `deadline` 의 `@Schema` description 정정
- [ ] **T-B3**: 테스트 — 수용 기준 서버 항목 전부. 기존 `deadlineType` 사용 테스트 5개 파일(실측 2026-11-16: `ChallengeCommandServiceTest` 64곳 · `ChallengeCommandControllerTest` 12 · `KstDeadlineCalculatorTest` 14 · `ChallengeCreateIntegrationTest` 5 · `GlobalExceptionHandlerTest` 1) 갱신. ⚠️ `GlobalExceptionHandler.kt:67` 과 `GlobalExceptionHandlerTest.kt:39` 의 `{"deadlineType":"YESTERDAY"} → HTTP 500` 은 **2026-07-31 실측 이력 기록**이다 — 테스트 입력이 아니고(테스트는 입력 무관한 핸들러 단위 테스트), 당시 사실로서 참이다. **지우거나 고치지 않는다.** 아래 grep 기준의 유일한 예외
- [ ] **T-B4**: KDoc 정정 — ① *"`challengeDate` 는 생성 시점의 오늘 또는 내일"* (`ChallengeRepository.kt:93`, `ChallengeHistoryService.kt:231`) ~~🔑 불변식("소급 생성 없음 → 하한이 내려가지 않는다")은 여전히 참이다~~ → 🔴 **거짓이었다**(ddl-backend 정정): 기권 건 때문에 `firstArchivedMonth` 가 **미래 월**이 될 수 있고, 이후 더 이른 월의 기록이 생기면 **내려간다**(§리스크 "보관함 월 귀속"). KDoc 은 사실대로 정정됨. 코드 영향 없음(소비처가 null 여부만 본다). ② `ChallengeHistoryService.kt:44` 가 `DeadlineType` 을 *"서버 일원화"* 선례로 인용한다 — 선례 자체(클라는 시각을 안 보낸다)는 살아 있으니 **인용 대상만** `KstDeadlineCalculator` 로 바꾼다. `grep -rn "오늘 또는 내일"` 0건 확인(`DeadlineType` grep 기준은 수용 기준의 예외 3줄 참조)

### 모바일 (mobile-dev → challenge-app cwd child 세션 위임, `docs/agent-delegation-guide.md`)
- [ ] **T-M1**: Domain — `DeadlineType` 제거, `ChallengeCreateInput.challengeDate: LocalDate`
- [ ] **T-M2**: Remote — `ChallengeCreateBody` 에 `challengeDate: String`("yyyy-MM-dd"), `deadlineType` 제거 + Mapper + DataSource 테스트
- [ ] **T-M3**: `:core:utils` — `kstDeadlineHintText(daysAhead)` → `kstDeadlineHintText(date: LocalDate)` 일반화 + 요일. `KstDeadlineTest` 갱신(연말·윤년 케이스 유지)
- [ ] **T-M4**: `:feature:challenge:create` — State(선택 날짜 + 오늘 기준값) · ViewModel(빠른 선택·캘린더·실패 시 재계산) · `DeadlineSelector` 3카드 + 바텀시트 `ChallengeCalendar` + 미션 안내 문구. `@Preview` 동반
- [ ] **T-M5**: `:feature:challenge:oath` — 수락 시 상대 미션 입력란 안내 문구(`OathFormScreen`)
- [ ] **T-M6**: ViewModel 테스트 갱신 — 수용 기준 모바일 항목

> 캘린더 커밋 `9ed6987` 은 작업 브랜치 `feature/캘린더#2` 에 포함돼 있다(2026-11-16 `git merge-base --is-ancestor` 실측, HEAD `76ae42a`). 착수 시점에 브랜치가 바뀌었으면 다시 확인하라.

### 디자인
- design-bridge **제외**. 캘린더는 디자인시스템에 이미 구현돼 있고 Lovable 에 대응 화면이 없다. 3번째 카드·바텀시트 배치는 기존 `SelectedButton` + 바텀시트로 mobile 이 정한다. ~~디자인시스템 바텀시트~~ → 🔴 **디자인시스템에 바텀시트 컴포넌트가 없다**(2026-11-16 ddl-mobile 실측) — feature `component/` 에 Material3 `ModalBottomSheet` 로 둔다(component_placement_rule)
- 생성 화면 StepHeader 부제 *"오늘 반드시 해낼 것을 적어"* 는 마감이 미래일 때 거짓이 되므로 *"마감까지…"* 로 바꾼다(ddl-mobile 적발). 계약서 미리보기 `deadlineText` 는 서버 `ContractContent` 와 맞춰 요일 없이 `M/d 24:00` 유지(§비범위와 일치)

## 의존 관계

- **T-B2·T-M1~M5 는 `api-contract.md` 가 `confirmed` 가 된 뒤 착수.**
- T-B1 → T-B2 → T-B3. T-B4 는 T-B2 와 병행 가능.
- T-M1 → T-M2 → T-M4. T-M3 는 독립. T-M5 는 독립.
- 🔴 **배포는 서버·앱을 같이 낸다.** 호환 계층이 없으므로 어느 쪽이 먼저 나가든 그 사이 **챌린지 생성이 실패**한다(구 서버 ← 새 앱: `challengeDate` 를 모름 / 새 서버 ← 구 앱: `deadlineType` 을 모름). 둘 다 `마감을 선택해주세요` 로 떨어진다. 서버 배포 직후 App Distribution 배포 + 친구들에게 업데이트 안내.

## 리스크 / 오픈 이슈

- **자정 경계 동작이 바뀐다** — 지금은 23:59 `TODAY` 가 00:00 이후 도착하면 서버가 **조용히 새 날짜로 바꿔** 생성한다. 날짜 방식에선 **거부**된다. 사용자에게 보이는 변화이므로 문구(계약 §1)를 확정할 때 이 케이스를 염두에 둔다
- **기기 시계가 서버보다 늦은 자정 경계** (ddl-mobile 적발) — 기기가 아직 11/16 일 때 서버는 11/17 이면, 실패 후 "오늘" 을 재계산해도 기기 기준 11/16 이 다시 나와 `오늘` 선택이 반복 실패한다. 앱만으로는 못 푼다. 기기 시계는 대개 네트워크 동기화되고 `내일`·날짜 선택으로 우회되므로 **수용**한다
- **미응답 도전장이 최대 3개월 남는다** (D3 결과) — 받은 도전장 목록이 오래된 건으로 쌓일 수 있다. 실사용에서 문제가 관측되면 그때 수락 기한을 재논의
- **동시 진행 개수 증가** (D4 결과) — 같은 친구와 마감일만 다르게 여러 건이 걸린다. 홈 진행 중 목록은 `deadline ASC` 라 급한 순으로 보인다
- ✅ **2026-11-16 해소 — 보관함 귀속 = `LEAST(challenge_date, completed_at::date)`** (후속, [summary.md](./summary.md) 참조). 아래는 해소 전 기록.
- ~~**보관함 월 귀속**~~ — 보관함은 `challengeDate` 기준이라 11/28 생성·2/5 마감 챌린지는 **2월**에 들어간다. 정상 판정 건은 의도된 동작으로 본다(마감 = 결과가 나온 달).
  - 🔴 **~~"마감 = 결과가 나온 달"~~ 은 기권에서 거짓이다** (2026-11-16 ddl-backend 적발, pm 초안의 전제 오류). 기권은 `IN_PROGRESS` 에서 **즉시** `COMPLETED` 가 된다(`ChallengeForfeitService:107`). 보관함 상한은 이번 달이고 미래 월은 *"아직 오지 않은 달이에요"* 로 거부된다(`ChallengeHistoryService.kt:89`). → **11/16 에 2/5 마감 챌린지를 기권하면 그 기록은 2월까지 보관함 어디에도 안 보인다.** 그게 유일한 기록이면 `firstArchivedMonth` = 2027-02 로 **상한보다 뒤**에 놓인다(앱의 빈 달/기록 전무 판별 동작 미확인). 이전에도 같은 구조였지만 최대 하루였고, 이제 최대 3개월이다. **처리 방향은 사용자 결정 대기** — 이번 feature 구현 범위에는 넣지 않는다(보관함 계약 변경 필요)
- **Lovable 주석 낡음** — `challenge-new.tsx:30` *"임의 날짜 date picker는 … 채택 안 함"*. 디자인 레포는 사용자/디자이너 소유라 직접 수정하지 않는다 — 사용자에게 알린다
- **노션 기획서** — 마감 규칙이 오늘/내일로 적혀 있으면 개정 필요. 사용자 확인 사항
