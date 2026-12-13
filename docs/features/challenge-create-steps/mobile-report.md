# Mobile Report — challenge-create-steps

- 작성: mobile(challenge-app 레포 세션), 2026-12-11
- 기준 문서: [spec.md](./spec.md)(S1~S9) · [api-contract.md](./api-contract.md)(confirmed — 변경 없음) · [design.md](./design.md)(**확정**, S9 반영본)
- 진행 단계: **T-M1 · T-M2 · S7~S12 완료**, 사용자 실기기 확인 통과, 커밋 `46246ee`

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
- 360dp 에서 `내 포인트 … · 남는 포인트 …` 한 줄 — 사용자 실기기 확인 통과(2026-12-11).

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
- 변경분: 커밋 `46246ee` `feat: #6 챌린지 만들기를 한 화면 한 결정 5단계로 개선`(수정 12 · 신규 5 · 삭제 1). 푸시·머지 안 함 — working tree clean

## 미해결 이슈
- 없음. 실기기 확인 항목(키보드 위 하단 버튼 Android·iOS, 360×640 키패드 높이, 360dp `내 포인트 … · 남는 포인트 …` 한 줄)은 **사용자 확인 통과(2026-12-11)**

## API 계약 대비 구현 차이
없음 — 요청 body·API 변경 0

---

# S13·S14 — 포인트 걸기 화면 A안 (금액/키패드 분리형, design §10, 2026-12-11)

- 브랜치 `feature/UX개선#6`, 커밋 **`cb53757`** `feat: #6 포인트 걸기 화면 금액/키패드 분리형(A)으로 재배치`(10 files, 4918719 위). 푸시·머지 안 함. `CLAUDE.md`·`feature/ranking` 2파일은 제외
- 구현은 서브에이전트가 맡았다. 이 세션이 §10-2 와 대조해 검토했고 2건을 고쳤다(아래 🔧).

## 변경
- **화면 구조(§10-2)**
  - 위에서부터 스크롤 영역(제목 · 칩 · 가운데 금액 블록), `PointKeypadPanel`, 하단 바 순서다.
  - 키패드는 스크롤 밖, 하단 바 바로 위에 고정했다.
  - 직접 적기 모드는 기존 구조(스크롤 + 일반 바)를 유지한다.
- **신규 component**
  - `PointKeypadPanel`: card 면, 위 모서리 20, 위 1dp `line.border`. 더하기 `NormalButton` 3개(최소 48)와 4×3 키(가로 간격 4, 세로 0, 키 높이 = 화면 높이 × 0.072 를 48~60 으로 제한)를 담는다. 🔧 키를 누를 때 리플 색은 `cardSub` 다.
  - `BetTypeChips`: 보이는 높이 36, 터치 48, CircleShape, `Role.RadioButton`. `BetTypeToggle` 을 대체한다.
  - `BetTypeToggle`·`PointAmountPad` 는 삭제했다.
- **금액 블록**
  - 금액은 bold48, 화면 높이 < 700dp 이거나 8자리 이상이면 bold30. 단위는 medium18 이고 baseline 을 맞췄다.
  - 비율 막대: 높이 6, 바탕 `point` α0.20, 채움 `point`.
  - 상태 한 줄: 빈 상태는 `금액을 넣어 주세요`, 입력 중은 `남는 포인트` + bold20, 초과 중은 `포인트가 부족해요`. 오른쪽에 `내 포인트 n`.
  - 잔액 조회에 실패하면 막대를 숨기고 `내 포인트 —` 로 표시한다. 🔸 §10-2 에 명시가 없어 보수적으로 처리했다.
  - 🔧 높이 기준은 **창 높이**(`LocalWindowInfo.containerSize`)다. 처음 구현은 이 화면 영역(상단바 아래) 높이를 써서 430×932 에서 키가 60 이 되지 않았다.
- **제목**: 포인트 모드 `얼마씩 걸까요? 😈`, 직접 적기 모드 `진 사람은 뭘 할까요? 😈`, 부제 없음.
- **초과 거절(S12 규칙 유지, 스낵바 제거)**
  - 상태 필드 `overflowFeedbackKey`(카운터)와 `isOverflowFeedback` 로 처리한다.
  - 금액 줄이 350ms 흔들리고(0 → −8 → 7 → −5 → 3 → 0dp), 금액·막대·한 줄이 2초 동안 `error` 색이 된다.
  - 연속으로 초과하면 2초를 다시 센다(이전 Job 취소). 재진입 시 금액을 비우는 경우도 같은 피드백이다.
  - `ShowMessage`·4초 suppress·`INSUFFICIENT_POINTS_MESSAGE` 상수는 삭제했다.
  - 🔸 햅틱은 넣지 않았다(design 의 "가능하면").
- **하단 바**
  - 내기 단계: card 면, 구분선 없음, 안내 없음. 공용 `ChallengeBottomCtaBar` 에 `backgroundColor: Color? = null`·`showDivider = true` 인자를 열었다. 기본값은 기존 모양 그대로다.
- **계약서 단계(§10-7)**
  - 포인트 내기일 때만 `내 포인트 {n} · 신청하면 {m} 포인트가 바로 빠져요` 를 넣었다.
  - 잔액 조회에 실패하면 앞부분을 뺀다.
  - 잔액은 내기 단계에서 받은 값을 이어받는다. API 호출은 늘지 않았다.

## 360×640dp 높이 합산 (코드 값, 금액 bold30 — 640 < 700)
| 요소 | dp |
|---|---|
| TopBar | 56 |
| WizardProgressBar(위아래 12 + 막대 4) | 28 |
| 스크롤 영역 최소: 위 16 + 제목 28 + 16 + 칩 48 + 금액 블록(36 + 12 + 6 + 8 + 28) | 198 |
| `PointKeypadPanel`: 1 + 10 + 더하기 48 + 6 + 키 48×4 | 257 |
| 하단 바: 12 + 주 버튼 52 + 20 | 84 |
| **합계** | **623** |

- 640 을 **앱 콘텐츠 영역**으로 보면(Lovable 실측과 같은 기준) 여유가 **17dp** 이고 스크롤이 생기지 않는다(Lovable 8px).
- 🔴 실제 360×640dp 기기에서 640 에 **상태바·내비게이션 바가 포함**되면 31~55dp 가 모자라 스크롤 영역이 스크롤된다. 키패드와 하단 바는 고정이라 가리지 않고, 위쪽 제목·칩이 밀린다.
- §10-4 의 줄이기 순서 ①(bold30 고정)은 이미 적용돼 있다. ②(칩 위아래 16 → 12)는 4dp 만 줄인다. 실기기에서 넘치면 디자인 판단이 필요하다.

## 테스트 (XML)
| 모듈 | Android | iOS |
|---|---|---|
| `:feature:challenge:create` | **71** (64 → 71), 실패 0 | **71**, 실패 0 |
| `:core:ui` | 13, 실패 0 | 13, 실패 0 |

- ViewModel 테스트 62 → 69 (테스트 클래스 기준, 위 71 은 Koin 2 포함). 바뀐 테스트는 아래와 같다.
  - 스낵바 테스트 4개 → 피드백 상태 테스트
  - 신규 8개: 2초 해제, 연속 초과 재시작, 재진입 피드백, 모드별 제목, 계약서 안내 3종, 막대 비율
  - 내기 단계 notices 테스트 1개는 삭제했다.
- `:composeApp:compileDebugKotlinAndroid` BUILD SUCCESSFUL.

## Working tree
- 수정 7(`BottomCtaBar`, VM, State, BetInputScreen, OathScreen, VM 테스트, `CLAUDE.md`), 삭제 2, 신규 2. `CLAUDE.md` 는 이 작업과 무관하다(배치 규칙 줄, 사용자 확인 대기).

## 실기기 확인 항목
- **360×640dp 기기**(시스템 바 포함): 스크롤 없이 하단 바까지 들어오는지. 넘치면 몇 dp 넘치는지.
- 430×932 에서 키 높이 60, 금액 bold48, 금액 블록이 빈 공간 가운데에 오는지.
- 초과 피드백: 흔들림과 2초 error 색, 연속으로 누를 때 다시 세는지, 스낵바가 뜨지 않는지.
- 잔액 조회 실패 시 금액 블록(막대 숨김, `내 포인트 —`)과 계약서 안내(앞부분 생략).
- 칩 터치 48, 키패드 리플(`cardSub`)이 다크·라이트에서 보이는지.
- 직접 적기 모드 전환 시 키보드·포커스(포인트 모드로 돌아가면 포커스 해제).
