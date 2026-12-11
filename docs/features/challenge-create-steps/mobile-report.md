# Mobile Report — challenge-create-steps

- 작성: mobile(challenge-app 레포 세션), 2026-12-11
- 기준 문서: [spec.md](./spec.md)(S1~S9) · [api-contract.md](./api-contract.md)(confirmed — 변경 없음) · [design.md](./design.md)(**확정**, S9 반영본)
- 진행 단계: **T-M1 · T-M2 완료**. 실기기 확인(키보드 위 버튼·360×640 키패드 높이)은 미실시

## 구현 요약

### T-M1 상태·ViewModel
- 단계: `ChallengeCreateStep` = `FRIEND_PICK → MISSION → BET → DEADLINE → OATH`(3 → 5, S1). `WizardProgressBar` 는 이 enum 개수를 따르므로 코드 변경 없이 5칸이 된다(KDoc·Preview 만 갱신).
- UiState: 옛 `MissionInput`(미션·내기·마감 한 덩어리)을 세 개로 나눴다.
  - `MissionInput(myMission)` — `canProceed` = 미션 1~100자
  - `BetInput(betType, penalty, betPointInput, myPoints)` — `canProceed` = 텍스트 1~100자 또는 포인트 1~잔액(잔액 모르면 ≥ 1)
  - `DeadlineInput(challengeDate, today, selectableDates)` — `canProceed` = 고른 날짜가 선택 가능 범위 안(기본값 오늘이라 진입 즉시 활성)
  - 이름에 `Input` 을 붙인 이유: `Bet` 으로 두면 같은 sealed interface 안의 `Oath.bet: Bet`(도메인)을 가린다.
- ViewModel
  - `goToMissionInputStep`·`goToOathStep` → **`goToNextStep()` 하나**. 넘어갈지는 `UserInputState.canLeaveCurrentStep()` 이 정하고, **지금 단계의 입력만** 본다.
  - `goToPreviousStep()` 은 한 단계씩 내려간다. 첫 단계에서는 그대로이고, 제출 중엔 막는다.
  - 입력값은 `UserInputState` 한 곳에 있어 단계를 오가도 유지된다(미션·내기 종류·양쪽 입력·마감).
  - 잔액 조회·신청 실패 처리·자정 재기준(point-bet)은 그대로다. 친구 전적 미리 선택 진입도 그대로다(친구 선택 단계에서 그 친구가 골라진 채 시작).
- 화면(컴파일 유지 수준)
  - `MissionInputScreen` 을 미션만 남기고, `BetInputScreen`·`DeadlineInputScreen` 을 새로 뒀다(screen/ 1파일 = 1화면).
  - 기존 컴포넌트(`LabeledInputField`·`BetTypeToggle`·`BetPointInput`·`DeadlineSelector`)를 그대로 단계별로 옮겼다.
  - ⚠️ 하단 고정 버튼·키보드 대응·문구 해요체·아이콘은 **T-M2 몫이라 손대지 않았다**. 버튼은 아직 스크롤 끝 `다음`(씨름 아이콘)이다. 내기·마감 단계 제목(`진 사람은 뭘 할까요?`, `언제까지 할까요?`)은 design.md 전 임시 문구다.
- 캘린더 시트는 마감 단계에서만 열린다(`DeadlineInput` 일 때).

### S7 대비(상태 쪽만, 2026-12-11)
- 금액 상태는 지금처럼 숫자 문자열 하나(`betPointInput`)이고, 키패드·더하기 버튼이 모두 이 값을 고친다.
- ViewModel 함수 3개를 추가했다.
  - `appendBetPointDigit(digit)`: 뒤에 붙인다. 앞자리 0 은 무시하고 9자리 상한이다.
  - `deleteBetPointDigit()`: 마지막 한 자리를 지운다.
  - `addBetPoint(amount)`: 지금 금액에 더한다. `MAX_POINT_AMOUNT`(999,999,999 — 기존 9자리 상한)에서 멈춘다.
- 🔴 잔액 초과 처리(막기·잔액으로 맞추기 등)는 확정 전이라 넣지 않았다. 지금은 기존 규칙 그대로 버튼 비활성 + 안내다. 초기화·전액 버튼도 design.md 확정 후 넣는다.
- 기존 `updateBetPoint`(시스템 키보드 입력칸)는 T-M2 에서 키패드로 바꿀 때 정리한다.

### S9 — 내기 기본값
- `BetType` 선언 순서를 `POINT, TEXT` 로 바꿨다(토글이 `entries` 순으로 그린다). 초기 `betType = POINT` 이고, enum 주석은 S9 근거로 교체했다.
- 기본이 포인트여도 금액이 비어 있어 `다음` 은 꺼진 채 시작한다.

### ~~S8 ④ — 잔액 초과~~ (S12 로 폐기 — 아래 S12 참조)
- 더하기·키패드 모두 막지 않는다. 금액·안내가 error 가 되고 `다음` 이 꺼진다(기존 `isPointOverBalance` 그대로).
- 초기화는 `clearBetPoint()` 다.

### S10·S11·S12 반영 (design.md 갱신본, 2026-12-11)
- **S12 거절**: 더하기·숫자 키 입력의 결과가 잔액보다 크면 적용하지 않고 `ShowMessage("포인트가 부족해요")` 를 낸다.
  - 경계값(= 잔액)은 허용하고, ⌫·초기화는 검사하지 않는다. 잔액 null 이면 검사 없이 받는다(서버 700).
  - 9자리 상한은 그대로다.
- **스낵바 쌓임 방지**: `SnackbarHostState` 가 호출을 줄 세우므로, 거절 안내는 4초(Short 표시 시간) 안에 다시 내지 않는다(VM `showInsufficientPoints`). MainScreen 공용 스낵바 동작은 바꾸지 않았다.
- **재진입**: 내기 단계에 새로 들어와 다시 조회한 잔액이 기억한 금액보다 작으면 금액을 비우고 같은 스낵바를 낸다.
- **에러 상태 삭제**
  - 금액 error 색, 안내 `포인트가 부족해요. 내 포인트까지만…`, `StepNoticeTone.ERROR`(다른 사용처 없음), `isPointOverBalance` 공개 getter, `PointAmountPad.isError` 를 지웠다.
  - `다음` 활성 조건의 금액 ≤ 잔액 검사는 안전장치로 남겼다.
- **S10·S11**: 금액 아래 줄 `내 포인트 {잔액} · 남는 포인트 {잔액−금액}`(숫자 둘 다 bold12 text.primary, `1인당` 삭제 — 내기 단계만). 잔액 조회 실패면 둘 다 `—`. 금액이 바뀔 때마다 갱신된다(`remainingPoints`/`remainingPointsText`).
- **테스트**
  - 키·더하기 거절 + Effect 1회
  - 잔액 정확히 허용
  - 연속 거절 Effect 1회
  - 재진입 시 비움 + 스낵바 / 충분하면 유지
  - 잔액 null 상한 없음
  - 남는 포인트 비음수·`—`
- 결과: Android 64/64 · iOS 64/64.
- ⚠️ 360dp 에서 `내 포인트 … · 남는 포인트 …` 가 GmarketSans 로 한 줄인지는 실기기 확인 때 함께 본다(아직 못 잼).

### T-M2 화면 (design.md 확정본 기준)
- **공용 하단 고정 바** `component/StepBottomBar`
  - `FriendPickBottomBar` 를 꺼내 5단계가 모두 쓴다. 안내 한 줄은 `StepNotice(text, tone = WARNING/ERROR/SECONDARY)` 이다.
  - 1~4단계 아이콘 `AutoMirrored.Filled.ArrowForward`, 5단계 `Check` + `맹세한다! 🔥`(S8 ①).
  - `imePadding` 을 걸지 않았다 — `ChallengeScaffold` 가 IME 를 반영한다(§1-4).
  - 화면 구조는 `Column { 스크롤 Column(weight 1f) ; StepBottomBar }` 다.
- **StepHeader**: `subtitle: String?`(내기 단계 null).
- **미션**: `무엇을 해낼까요? ✍️`. 진입 시 입력칸에 포커스가 가고, IME Done = 다음(유효할 때만). 툴팁은 해요체다.
- **내기**
  - `진 사람은 뭘 할까요? 😈`(부제 없음). 토글 위 `내기` 라벨을 뺐다.
  - TEXT = `LabeledInputField` 라벨 `진 사람이 할 일` + 카운터(S5 — 미션과 같은 모양).
  - POINT = `component/PointAmountPad`
    - 금액 bold30 + `포인트`, `1인당 · 내 포인트 n`(liveRegion Polite)
    - `NormalButton` `+100/+1,000/+10,000`
    - 4×3 키패드(키 48dp·간격 0, `초기화`·`0`·`⌫`, 00·전액 없음)
  - 포인트 안내(`모두 같은 포인트를 걸어요 · …`)는 하단 바 버튼 위로 옮겼다.
  - TEXT → POINT 전환 시 `focusManager.clearFocus()` 로 키보드를 내린다.
  - 잔액 조회 시점을 **내기 단계에 새로 들어올 때**로 옮겼다(이전엔 생성 화면 구독 시작). 막힌 `다음` 은 다시 조회하지 않는다.
  - `BetPointInput`(시스템 키보드 입력칸)·`updateBetPoint` 는 사용처가 없어져 삭제했다.
- **마감**: `언제까지 해낼까요? ⏰`. `DeadlineSelector` 에서 `마감` 라벨·카드 보조 문구·아래 안내 줄을 삭제했고(S6), 카드 아래에 `DeadlineSummaryRow`(Schedule · `마감` · `12/12(토) 24:00`)를 둔다. 버튼은 항상 활성이다.
- **계약서**: 부제 `서명하면 고칠 수 없어요. 정말 맹세할까요?`. 서명란은 고정 영역 위쪽 그대로이고, 공용 바엔 버튼만 넣었다(§6).
- **문구(S3)**: §8 표대로 해요체로 바꿨다. 생성 모듈 한글 문자열 전수에서 반말 어미 0건이다(grep. 예외 `맹세한다! 🔥` — S8 ①). 캘린더 시트 부제 `…고를 수 있어요`.

## 사용한 모바일 레포 스킬
- `modify-feature`: 영향 범위 파악 → 상태 → ViewModel → 화면 → 테스트
- `design-system`: 토큰·타이포·`@ThemePreviews`. 새/수정 Composable 마다 분기별 Preview(포인트 빈/입력/초과, 텍스트, 안내 tone 3종 등)

## 변경된 파일 (`:feature:challenge:create` 한 모듈만)
- 수정 12: `ChallengeCreateState`·`ChallengeCreateViewModel`·`ChallengeCreateRoute`, component `BetTypeToggle`·`DeadlineCalendarSheet`·`DeadlineSelector`·`StepHeader`·`WizardProgressBar`, screen `FriendPickScreen`·`MissionInputScreen`·`OathScreen`, test `ChallengeCreateViewModelTest`
- 신규 5: component `StepBottomBar`·`PointAmountPad`·`DeadlineSummaryRow`, screen `BetInputScreen`·`DeadlineInputScreen`
- 삭제 1: component `BetPointInput`

## 테스트 결과 (`:feature:challenge:create`, 2026-12-11 04:47Z, XML 기준)
| 타깃 | tests | failures+errors | skipped |
|---|---|---|---|
| Android (`testDebugUnitTest`) | **64** | 0 | 0 |
| iOS (`iosSimulatorArm64Test`) | **64** | 0 | 0 |

- `compileCommonMainKotlinMetadata`·`compileDebugKotlinAndroid`·`:composeApp:compileDebugKotlinAndroid` `BUILD SUCCESSFUL`. 다른 모듈은 변경이 없다.
- 단계 전이 테스트
  - 순서 5단계
  - 단계별 버튼이 그 단계 입력만 보는지
  - 뒤로·앞으로 입력값 유지
  - 미리 선택 진입
- 키패드·내기 테스트
  - 붙이기·지우기·9자리·더하기 상한·초기화
  - 잔액 초과는 막지 않고 에러
  - 기본값 POINT·토글 순서
  - 하단 바 안내 tone
  - 잔액 조회 시점
- 기존 제출·마감·포인트 테스트는 새 단계 위로 옮겼다. 시스템 키보드 붙여넣기 정리 테스트 1건은 입력칸이 없어져 삭제했다.

## Working tree 상태
- 작업 브랜치: `feature/UX개선#6`(develop `7f2fb71` 기점)
- 변경분: 수정 12 · 신규 5 · 삭제 1, 모두 unstaged. 커밋 안 함

## 미해결 이슈
- 🔴 **실기기 미확인**
  - 수용 기준 "키보드가 올라와도 버튼이 보인다(Android·iOS 각 1회)"
  - design §4.2 "360×640dp 에서 키패드 높이 실측"
  - 넘치면 design §4.2 순서대로 줄인다: (a) 본문 위 여백 24→16 (b) 더하기 버튼 40→36. 키 48 은 유지한다.

## API 계약 대비 구현 차이
없음 — 요청 body·API 변경 0
