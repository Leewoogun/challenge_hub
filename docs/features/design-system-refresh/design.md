# Design — design-system-refresh 0단계 (기반 정비)

- **상태**: **확정** (2026-12-11 — §7 판정 4건 사용자 결정: ①은 사용자 기준으로 정정, ②③④ 추천안)
- **기획 정본**: [spec.md](./spec.md) "진행 순서" 0단계 · [audit.md](./audit.md) §3 (a)3·(a)4·(a)6·(a)8 + (b)1~4
- **앱 기준**: `challenge-app` 작업 트리 `feature/UX개선#6` HEAD `46246ee`(읽기만). 줄 번호는 이 커밋 기준
- **범위 원칙**: **톤과 무관한 것만.** 색 값·글꼴·글자 슬롯(`medium10` 정리 포함)은 2단계. 새 색 토큰 0 — 이 문서의 모든 색은 앱에 있는 시멘틱 토큰이다
- **Lovable 프리뷰**: 그리지 않는다. 근거 — ① 36dp 행은 높이만 48 로 바뀌고 가로 배치는 그대로 한 줄(§4-2 폭 계산) ② 에러 상태는 앱에 이미 있는 `EmptyStateCard` 에러 모양(알림·랭킹·보관함)을 그대로 쓴다 ③ 나머지는 치환. 화면 모양이 새로 생기는 것이 없다
- **범위 밖**: audit (b)5 거절 확인 단계(사용자 판정 대기) · `ConfirmDialog`↔`PermissionSettingsDialog` 강조 위치 규칙(코드 주석상 의도, 2단계) · 색 대비 · `medium10`

경로 표기: `DS/` = `core/designsystem/src/commonMain/kotlin/com/lwg/challenge/designsystem/components/`, `UI/` = `core/ui/src/commonMain/kotlin/com/lwg/challenge/ui/components/`, feature 는 `모듈:파일.kt:줄`.

---

## 0. 공통 규칙 (0단계에서 정하는 것)

### 0-1. 터치 영역 48dp — 두 가지 방식

| 방식 | 언제 | 어떻게 |
|---|---|---|
| **T1 실제 크기 48** | 레이아웃이 커져도 되는 곳(버튼·행·바 안) | 컴포넌트 최소 높이 `heightIn(min = 48.dp)` / IconButton 기본 48 그대로 |
| **T2 보이는 크기 유지 + 터치만 48** | 글자 줄 안의 작은 아이콘(툴팁 ⓘ, 검색 지우기 X)처럼 레이아웃이 커지면 줄 높이가 튀는 곳 | 레이아웃 크기는 아이콘 크기로 두고, 클릭 노드를 가운데 정렬로 48dp 까지 넘치게 둔다(`Box(Modifier.size(icon)) { Box(Modifier.requiredSize(48.dp).clip(CircleShape).clickable(...)) { Icon(size = icon) } }` 형태). 🔴 이웃 클릭 요소와 겹치지 않는지 **모바일이 실기기로 확인**(Compose 의 터치 확장 판정은 겹칠 때 가까운 쪽을 고른다) |

- 시각 크기(아이콘 16·20dp 등)는 바꾸지 않는다 — 보이는 모양은 그대로, 누르기만 쉬워진다.
- 이웃 터치 요소 간격은 **8dp 이상**(T1 끼리).

### 0-2. 고정 높이 → 최소 높이

- 글자를 담는 컴포넌트의 `Modifier.height(x)` 는 **`heightIn(min = x)`** 로 바꾼다. 글자는 시스템 글자 크기를 따르므로(audit §2-3, `nonScaledSp` 호출 0) 큰 글자에서 줄이 늘면 컴포넌트도 늘어야 한다.
- 버튼의 최소 높이 하한은 **48** — 호출부가 더 작게 넘겨도 48 아래로 내려가지 않는다(`coerceAtLeast(48.dp)`).

### 0-3. 비활성(disabled) 모양 — 한 규칙

- 지금 `NormalButton` 규칙을 전 버튼에 쓴다: **배경 = 원래 배경 α0.6 · 글자·아이콘·테두리 = 원래 색 α0.4** (`DS/button/Button.kt` 기본값 그대로). 새 토큰 없음 — 값은 2단계에서 다시 볼 수 있다.
- 비활성 글자 버튼(텍스트만)은 글자 α0.4.

### 0-4. 컴포넌트 배치 (§7-① 사용자 결정)

- **`:core:designsystem` = 제일 작은 단위**(버튼·상단바·텍스트 버튼·로딩 표시·pill 그릇처럼 더 쪼갤 수 없는 것).
- **`:core:ui` = 작은 단위를 조합해서 나오는 것**(카드·하단 CTA 바·다이얼로그, 도메인 모델을 pill 로 바꾸는 매핑).
- 의존 방향과 맞다 — designsystem 은 core:ui 를 모르고, core:ui 는 `api(projects.core.designsystem)`(`core/ui/build.gradle.kts:15`). 앱 CLAUDE.md:47-48 에 이 기준 한 줄 추가(모바일).
- 이 기준으로 **옮기는 것 1개**: `LoadingIconButton`(버튼 — 지금 `UI/LoadingIconButton.kt`) → `DS/button/LoadingIconButton.kt`(§1-4).
- 화면 파일 규칙(앱 CLAUDE.md:168-171 "UiState 분기마다 `screen/{Name}{State}Screen.kt`")은 **유지**한다. 공용화해도 `screen/XxxLoadingScreen.kt` · `XxxErrorScreen.kt` 파일은 남기고 본문만 공용 컴포넌트 한 줄 호출로 바꾼다(Preview 자리·규칙 그대로).

---

## 1. 공용 컴포넌트 명세

### 1-1. `ChallengeTopBarBackButton` — 40 → 48 (T1)

- 위치 `DS/TopBar.kt:102` · 상수 `ChallengeTopBarDefaults.IconButtonSize = 40.dp`(`:33`) → **삭제**하고 `IconButton` 기본(48) 사용. 아이콘 20dp 그대로.
- `ChallengeBaseTopBar` 는 뒤로가기가 있으면 start 0 그대로(`:56-57`) — 아이콘이 4dp 오른쪽으로 옮겨진다(가운데 정렬 48 안). 높이 56 은 §1-8.
- 효과: push 화면 전부(만들기·상세·맹세·인증·친구 전적·보관함·알림 — `ChallengeTopBar` 호출 9곳 중 onBack 있는 8곳).
- 사본 치환: `friends/search:FriendsSearchTopBar.kt:62-72` 의 뒤로가기 재구현 → §1-9 에서 `ChallengeBaseTopBar` 로 갈아탄다.

### 1-2. `ChallengeToolTip` 트리거 — 16dp 터치 → 48 (T2)

- 위치 `DS/ToolTip.kt:168-184`. 지금 `Modifier.size(16).clip(CircleShape).clickable(...)`(`:176-182`).
- 새: 레이아웃 크기 16 유지(라벨 줄 높이가 튀지 않게), 클릭 노드 48(T2). 리플 = 원형, 반지름 20dp(`ripple(bounded = false, radius = 20.dp)`) — 48 사각이 번쩍이지 않게.
- `onClickLabel = contentDescription` 그대로.
- 사용처 2곳(`create:MissionInputScreen.kt:65`, `oath:OathFormScreen.kt:129`) — 호출부 변경 없음.

### 1-3. Calendar — 화살표·제목·날짜 칸

| 부분 | 지금 | 새 |
|---|---|---|
| 월 화살표 `CalendarArrowButton`(`DS/calendar/CalendarHeader.kt:102,110-113`) | `size(36).clip(Circle).background(field).clickable` · 두 버튼 `spacedBy 8`(`:84`) | **클릭 Box 48**(T1) 안에 보이는 원 36(`field` 배경) 그대로. 두 버튼 `spacedBy 0` → 원 사이 시각 간격 12 |
| 연월 제목(`:57-80`) | `clip(r10).clickable.padding(h8, v6)` ≈ 40 | `heightIn(min = 48)` + 세로 가운데. 펼침 아이콘(`:73`) cd = null 유지하되 클릭 노드에 `stateDescription = if (isExpanded) "펼침" else "접힘"` |
| 헤더 줄 높이 | 40 | 48(+8) |
| 날짜 칸 `CalendarDayCell`(`:28-29,75,84-87`) | 행 44 · 원 40 | **행 48** · 원 40 그대로(§7 밖 — 디자인 결정, 아래 근거). 클릭 노드에 `selected = day.isSelected` semantics + `Role.Button` |
| 요일 줄 `CalendarWeekDayRow.kt:28` | `height(32)` | `heightIn(min = 32)` |
| 연월 선택 칩 `CalendarYearMonthPicker.kt:78` | `height(52)` | `heightIn(min = 52)` |

- 날짜 칸 48 근거: 7열이라 가로는 320/7 ≈ 45.7dp 로 못 늘린다 — 세로만이라도 48. 대가는 6줄 달력에서 +24dp. 🔴 모바일이 `DeadlineCalendarSheet` 를 **360×640dp 에서 실측** — 시트가 화면을 넘어 스크롤이 생기면 알려 달라(그때 44 유지로 되돌린다).

### 1-4. 버튼 3종 — 최소 높이·비활성·아이콘 선택

**`IconTextButton`** (`DS/button/IconTextButton.kt:37`)

| 파라미터 | 지금 | 새 |
|---|---|---|
| `icon` | `ImageVector`(필수) | **`ImageVector? = null`** — 아이콘 없는 주 CTA 도 이 컴포넌트로(§1-7) |
| `height: Dp = 52.dp` → `Modifier.height`(`:51,54`) | 고정 | **`minHeight: Dp = 52.dp`** → `heightIn(min = minHeight.coerceAtLeast(48.dp))` (0-2). 이름을 바꿔 36 으로 넘기던 호출부가 컴파일에서 드러나게 한다 |
| 비활성 | 컨테이너 M3 기본, 글자·아이콘 `tint = contentColor` 고정(`:62-65,68,76,80,102,107`), Outlined 테두리 고정 | 0-3 규칙: `disabledContainerColor = containerColor α0.6`, 글자·아이콘·테두리 `α0.4` — `IconTextContent` 에 `enabled` 를 넘겨 색 계산 |
| 글자 | maxLines 없음 | 그대로(큰 글자에서 줄이 늘면 높이가 따라 는다 — 0-2) |

**`NormalButton`** (`DS/button/Button.kt:22`) — 내부 `Surface` 에 `heightIn(min = 48.dp)` 추가(지금 12+20+12 = 44). 비활성은 이미 0-3 규칙. 그 밖 그대로.

**`SelectedButton`** (`DS/button/SelectedButton.kt:52`) — 비활성 시 글자·아이콘·테두리 α0.4, 배경 α0.6(`:63-93` 색 계산에 `enabled` 반영). 높이 `heightIn(min = 60)` 이미 OK.

**`LoadingIconButton`** (`UI/LoadingIconButton.kt:27`) → **`DS/button/LoadingIconButton.kt` 로 이동**(0-4 — 버튼은 제일 작은 단위). 도메인 의존 없음(`IconTextButton`·`CircularProgressIndicator` 만 쓴다). 호출부 import 만 바뀐다(`create:StepBottomBar.kt:62` → §1-8 바, `oath:OathFormScreen.kt:172`).
- 로딩 분기 `.height(52)`(`:40`) → `heightIn(min = 52)`. 스피너에 `semantics { contentDescription = "처리 중" }`(audit 🟢).
- `icon: ImageVector?` 로 `IconTextButton` 과 같이 선택.
- 글자 `bold14` 고정(`:56`) → **`bold16`**(§1-7 주 CTA 한 갈래, §7-③).

### 1-5. 신규 `ChallengeTextButton` — 글자만 있는 작은 행동 (T1)

- 배치 `:core:designsystem` `DS/button/TextButton.kt`(범용).
- 시그니처: `ChallengeTextButton(text: String, onClick: () -> Unit, modifier: Modifier = Modifier, enabled: Boolean = true, color: Color = text.secondary, textStyle: TextStyle = typography.medium12)`
- 모양: `heightIn(min = 48)` · 가로 패딩 16 · 세로 가운데 · `clip(RoundedCornerShape(8))` 후 `clickable(role = Role.Button)` · 비활성 글자 α0.4(0-3).
- **정렬 규칙(2026-12-11 구현 후 디자인 확인)**: 파라미터 `contentPadding: PaddingValues = PaddingValues(horizontal = 16.dp)` 를 연다.
  - 가운데 단독으로 놓일 때(기권·탈퇴·사진 다시 시도) = 기본값 16.
  - **다른 글자 줄과 왼쪽 정렬로 놓일 때 = `PaddingValues(start = 0.dp, end = 16.dp)`** — 보이는 글자의 시작선을 위아래 글자 줄에 맞춘다. 터치 영역은 (글자 폭 + 16) × 48 — 글자가 32dp 이상이면 48×48 이상이 유지된다(`다시 시도` medium12 ≈ 50dp → 66×48).
  - 음수 `offset` 은 쓰지 않는다 — 터치·리플 영역이 레이아웃 밖(이웃 요소 쪽)으로 나가 겹침 판정이 흐려진다.
- 대체할 것:

| 지금 | 파일:줄 | 터치 | 새 호출 |
|---|---|---|---|
| `ForfeitText` | `detail:ForfeitText.kt:21-31` | 44 | `ChallengeTextButton("기권하기", color = error, enabled = !isForfeiting)` — 파일은 지워도 되고(호출부 `ChallengeDetailScreen.kt:174-183` 에서 바로) 남겨도 된다 |
| `WithdrawText` | `mypage:WithdrawText.kt:20-30` | 44 | `ChallengeTextButton("회원 탈퇴", enabled = !isWithdrawing)` — 비활성 α0.4 로 "탈퇴 중 글자색 그대로"(audit 🟡)도 같이 풀린다 |
| 사진 `다시 시도` | `detail:VerificationPhoto.kt:122-139`(`PhotoRetryMessage`) | 28 | `ChallengeTextButton("다시 시도", color = text.point, textStyle = medium12)` — 160dp 고정 사진 칸 안에서 내용 56 → 76dp, 들어간다 |

### 1-6. 신규 `ChallengeLoadingScreen` — 전체 화면 로딩 한 개

- 배치 `:core:designsystem` `DS/LoadingScreen.kt`(범용).
- 시그니처: `ChallengeLoadingScreen(modifier: Modifier = Modifier, alignment: LoadingAlignment = LoadingAlignment.Center, overlay: Boolean = false)`
  - `enum LoadingAlignment { Center, Top }` — `Top` = 위에서 64dp(검색 결과 자리).
  - `overlay = true` = `background.screen` α0.6 깔고 터치 소비(지금 `ChallengeCreateLoading` 동작 그대로).
  - 인디케이터 `CircularProgressIndicator(color = point)`, 크기 M3 기본, `semantics { contentDescription = "불러오는 중" }`.
- 대체할 사본(12) — 각 `screen/` 파일은 남기고 본문만 한 줄(0-4):

| 파일:줄 | 새 호출 |
|---|---|
| `home:HomeLoadingScreen.kt:14` · `ranking:RankingLoadingScreen.kt:14` · `notification:NotificationLoadingScreen.kt:14` · `archive:ArchiveLoadingScreen.kt:14` · `mypage:MyPageLoadingScreen.kt:14` · `friends/list:FriendsLoadingScreen.kt:14` · `friends/record:FriendRecordLoadingScreen.kt:14` · `detail:ChallengeDetailLoadingScreen.kt:15` · `oath:OathLoadingScreen.kt:15` | `ChallengeLoadingScreen(modifier)` |
| `friends/search:FriendsSearchLoadingScreen.kt:16` | `ChallengeLoadingScreen(modifier, alignment = Top)` |
| `create:ChallengeCreateLoading.kt:18` | `ChallengeLoadingScreen(modifier, overlay = overlay)` — 파일 삭제 가능(호출부 `ChallengeCreateRoute.kt:123`, `OathScreen.kt:51`) |

- 손대지 않는 것: 스플래시(`SplashScreen.kt:38` — `onPoint` 색, 브랜드 화면), 로그인 덮개, 인증 사진 위 스피너, 전적 다음 페이지 20dp 표시.

### 1-7. 주 CTA 한 갈래

- **규칙: 화면 하단의 전체 폭 주 행동 = `LoadingIconButton`**(로딩 없는 곳은 `loading = false`) — Filled `button.background`/`button.text`, `bold16`, 최소 52, r12, 아이콘 선택. 보조 행동(같은 줄의 "다시 촬영" 등) = `IconTextButton(style = Outlined)` 같은 높이.
- 예외(바꾸지 않음): 카카오 로그인(`login:LoginButtonSection.kt:62` 브랜드 버튼), debug 테스트 로그인, 마이 로그아웃(투명 + error — 주 CTA 아님), 빈/에러 카드 안 CTA(카드 컴포넌트가 정함), 키패드 더하기 버튼.

| 화면 | 지금 | 새 |
|---|---|---|
| 만들기 5단계 `create:StepBottomBar.kt:62` | `LoadingIconButton`(bold14) | 그대로 — 글자만 bold16(§1-4) |
| 맹세 `oath:OathFormScreen.kt:172` | `LoadingIconButton`(bold14) | 그대로 + §1-8 바 안으로 |
| 상세 지금 시작 `detail:StartNowBar.kt:48` | `NormalButton` bold16, 높이 ≈44, 진행 중엔 `enabled=false` 만 | `LoadingIconButton("…", icon = null, loading = isStarting)` — §1-8 바로 치환 |
| 상세 지금 시작 시트 `detail:StartNowSheet.kt:130-155` | M3 `OutlinedButton`(52·r12 로컬) + `NormalButton.height(52)` | `IconTextButton(Outlined, icon = null)` + `LoadingIconButton(icon = null)` — 로컬 상수 `ButtonHeight`(`:36`) 삭제 |
| 상세 인증 `detail:ChallengeDetailScreen.kt:215` | `IconTextButton` bold16 52 | `LoadingIconButton(…, loading = false)` — 모양 동일, 컴포넌트만 한 갈래 |
| 인증 촬영 `verify:VerifyCaptureScreen.kt:64` | `NormalButton` | `LoadingIconButton(icon = null)` |
| 인증 확인 `verify:VerifyConfirmScreen.kt:93,101` | `NormalButton` ×2 | 왼쪽 `IconTextButton(Outlined, "다시 촬영")` + 오른쪽 `LoadingIconButton(loading = isSubmitting)` — 지금 사진 위에만 있던 스피너(`:71-73`)는 버튼으로 |
| 인증 완료 `verify:VerifyDoneScreen.kt:72` | `NormalButton` | `LoadingIconButton(icon = null)` |

- 인증 촬영·완료 화면의 버튼 위치(가운데 Column 안 → 하단 고정, audit 🟡)는 **0단계 밖**(레이아웃 변경). 컴포넌트만 바꾼다.

### 1-8. 신규 `ChallengeBottomCtaBar` — 하단 고정 CTA 바 (StepBottomBar 승격)

- 배치 `:core:ui` `UI/BottomCtaBar.kt`(구분선·안내 줄·버튼을 조합한 것 — 0-4).
- 시그니처:
  ```kotlin
  ChallengeBottomCtaBar(
      modifier: Modifier = Modifier,
      notices: List<CtaNotice> = emptyList(),   // 버튼 위 안내 줄(0~2)
      content: @Composable ColumnScope.() -> Unit, // 보통 LoadingIconButton 하나
  )
  @Immutable data class CtaNotice(val text: String, val tone: CtaNoticeTone)
  enum class CtaNoticeTone { SECONDARY, WARNING }
  ```
- 모양(지금 `StepBottomBar` 그대로): 배경 `background.screen` α0.9 · 상단 `HorizontalDivider` 1dp `line.border` · 패딩 좌우 20 / 위 12 / **아래 20** · 안내 = medium12 가운데(`text.secondary` / `warning`), 줄 사이 4, 안내↔버튼 8. 🔴 `imePadding` 금지(`ChallengeScaffold` 가 이미 반영 — create design.md §1-4).
- 대체:

| 지금 | 파일:줄 | 바뀌는 것 |
|---|---|---|
| `StepBottomBar` + `StepNotice`/`StepNoticeTone` | `create:StepBottomBar.kt:33`, `ChallengeCreateState.kt:251-253` | 이름만 공용으로(호출 5곳 `BetInputScreen.kt:90`·`DeadlineInputScreen.kt:62`·`FriendPickScreen.kt:92`·`MissionInputScreen.kt:73`·`OathScreen.kt:108`). 모양 변화 0 |
| `StartNowBar` | `detail:StartNowBar.kt:23`(호출 `ChallengeDetailScreen.kt:92`) | summary → `CtaNotice(SECONDARY)`, 아래 패딩 16 → 20, 버튼 §1-7. `onSizeChanged` 로 바 높이를 재는 하단 여백 처리(`:99,186-188`)는 그대로 |
| 맹세 하단 | `oath:OathFormScreen.kt:157-181` | 안내 2줄(`startNoticeText`·`pointNoticeText`) → `notices`, 버튼 → 바 안. **구분선·반투명 배경이 새로 생긴다**(만들기·상세와 같은 모양). `isPointShort` 이면 바를 그리지 않는 분기(`:157`) 그대로 |

### 1-9. 상단바 — 최소 높이 · 탭 제목 규칙 · 검색 상단바

- `ChallengeBaseTopBar` `.height(56)`(`DS/TopBar.kt:55`) → `heightIn(min = 56)`.
- **탭 제목 규칙(a8)**: 하단 탭의 첫 화면 = `bold20`, push 화면 = `bold18`(기본값 그대로). 신규 `ChallengeTabTopBar(title: String, modifier, actions)` = `ChallengeTopBar(titleStyle = bold20, onBack = null)` 얇은 래퍼(`DS/TopBar.kt`).
  - `friends/list:FriendsRoute.kt:59` `ChallengeTopBar("친구")`(bold18) → `ChallengeTabTopBar("친구")` — **이번에 보이는 변화는 친구 탭 제목 18 → 20 하나**.
  - `mypage:MyPageRoute.kt:72-75`(`titleStyle = bold20` 직접) → `ChallengeTabTopBar("마이페이지")`.
  - 홈 `HomeTopBar.kt:44`·랭킹 `RankingTopBar.kt:23` 은 자체 제목(아이콘·이모지)이라 그대로 — 이미 bold20.
- **검색 상단바** `friends/search:FriendsSearchTopBar.kt:41`:
  - 직접 만든 `Row(height 56, padding h20)`(`:57-58`) → `ChallengeBaseTopBar(navigationIcon = { ChallengeTopBarBackButton(onBack) }, title = { 검색 입력 })` — 뒤로 화살표 위치가 다른 push 화면과 같아진다(지금보다 왼쪽으로).
  - 입력칸 `height(40)`(`:79`) → `heightIn(min = 48)`(상단바 56 안에 들어간다).
  - 지우기 X(`:112-121`, 14dp `clickable`) → 클릭 Box **48**(T1 — 입력칸이 48 이 되어 들어간다), 아이콘 14 → **16**(검색 아이콘 16 과 맞춤), `clip(CircleShape)`. 입력 decoration 오른쪽 패딩 12 → **0**(X 칸이 자기 여백을 가진다, X 가 없을 땐 12 유지).

### 1-10. 빈 상태·에러 카드 — `EmptyStateCard` 확장 + `ErrorStateCard`

**`EmptyStateCard`** (`UI/EmptyStateCard.kt:44`) 새 시그니처:

```kotlin
EmptyStateCard(
    title: String,
    subtitle: String,
    icon: ImageVector,
    modifier: Modifier = Modifier,
    primaryAction: EmptyStateAction? = null,     // Filled
    secondaryAction: EmptyStateAction? = null,   // Outlined
    actionsLayout: EmptyStateActionsLayout = Stacked, // Stacked(세로) | SideBySide(가로 1:1, 보조 왼쪽)
    container: EmptyStateContainer = Card,       // Card(r16·card·테두리) | Plain(그릇 없음)
)
@Immutable data class EmptyStateAction(val label: String, val icon: ImageVector, val onClick: () -> Unit)
```

- 안쪽 값은 지금 그대로: 패딩 24 · 아이콘 박스 64 **r16** · `point` α0.10 · 아이콘 32 · 16 / 제목 bold16 / 4 / 부제 medium12 secondary / 20 / 버튼(52, 둘이면 사이 8).
- `Plain` = Surface 없음 + **안쪽 패딩 0**(안쪽 24 는 카드 그릇의 것). 내부 간격(16/4/20/8)은 같다. 바깥 여백은 호출부가 준다 — 알림·보관함 빈 화면·친구 검색 에러 모두 `padding(h20, top 64, bottom 24)` → 지금 화면 위치(바 아래 64, 글자 폭 320) 그대로. (2026-12-11 모바일 질의로 정정 — 처음엔 '패딩 같음'이라 24dp 내려가고 폭이 48 좁아졌다)
- 지금 기본값 `inviteLabel = "카카오톡으로 초대하기"`·`ctaIcon = PersonAdd`(`:52`) 는 **없앤다** — 문구·아이콘은 호출부가 정한다(친구 빈 화면이 넘긴다).
- 바깥 여백 통일: 카드형 에러·빈 화면은 **`padding(horizontal = 20, vertical = 16)`**(지금 8 / 16 / 24 — audit 🟡). 친구 빈 화면 24 → 16, 보관함 8 → 16.

**`ErrorStateCard`** (신규, `UI/ErrorStateCard.kt`) — 에러 화면 한 모양:

```kotlin
ErrorStateCard(
    title: String,                                  // "{무엇}을 불러오지 못했어요"
    onRetry: () -> Unit,
    modifier: Modifier = Modifier,
    container: EmptyStateContainer = Card,
) = EmptyStateCard(title, subtitle = "잠시 후 다시 시도해 주세요", icon = Icons.Filled.CloudOff,
        primaryAction = EmptyStateAction("다시 시도", Icons.Filled.Refresh, onRetry), container = container)
```

- 부제는 **고정 문구**(§7-② 판정 — 서버 message 를 부제로 쓰지 않는다).

대체할 사본·호출부:

| 지금 | 파일:줄 | 새 |
|---|---|---|
| 홈 빈 상태 `NoChallengeSection` | `home:NoChallengeSection.kt:38`(호출 `HomeScreen.kt:152`) | `EmptyStateCard(LocalFireDepartment, "진행 중인 챌린지가 없어요", "친구에게 새 챌린지를 걸어 보세요", primary = 챌린지 만들기/SportsKabaddi, secondary = 친구 등록/PersonAdd, SideBySide)` — 모양 동일 |
| 만들기 1단계 빈·실패 `FriendPickPlaceholderCard` | `create:FriendPickPlaceholderCard.kt:31`(호출 `FriendPickScreen.kt:54,63`) | 빈 = `EmptyStateCard(Group, …, primary = 친구 추가하기)`, 실패 = `ErrorStateCard("친구 목록을 불러오지 못했어요")`. 아이콘 박스 **원 → r16**(정본에 맞춤, 보이는 변화) |
| 알림 빈 상태 | `notification:NotificationEmptyScreen.kt:28` | `EmptyStateCard(NotificationsNone, …, container = Plain)` + 바깥 `padding(h20, top 64, bottom 24)` |
| 보관함 빈 달 | `archive:ArchiveEmptyMonth.kt:24` | 같은 방식(`EventBusy`, Plain) |
| 친구 빈 화면 | `friends/list:FriendsEmptyScreen.kt:28` | `primary = 친구 추가하기/PersonAdd`, `secondary = 카카오톡으로 초대하기/Send`(Stacked) — 모양 동일, 문구 §5 |
| 전적 빈 · 보관함 첫 빈 · 랭킹 빈 | `FriendRecordEmptyScreen.kt:37`, `ArchiveNoArchiveEver.kt:26`, `RankingEmptyState.kt:25` | 새 파라미터 이름으로만 |
| 에러 4개 | `NotificationErrorScreen.kt:26`, `RankingErrorScreen.kt:26`, `ArchiveErrorScreen.kt:26`, `FriendRecordErrorScreen.kt:29` | `ErrorStateCard(같은 제목, onRetry)` — 전적은 부제가 서버 message → 고정 문구 |
| 맹세·상세 에러(가운데 정렬·아이콘 없음·Outlined·서버 message — 완전 동일 사본) | `oath:OathErrorScreen.kt:25`, `detail:ChallengeDetailErrorScreen.kt:25` | `ErrorStateCard` + `padding(h20, v16)` 상단 정렬로 통일. 상세 제목 정정 §5 |

### 1-11. 신규 `ChallengePill` — 상태 pill 그릇 한 개

- 배치 `:core:designsystem` `DS/Pill.kt`(범용 — 색·아이콘·글자만 받는다).
- 시그니처: `ChallengePill(text: String, accentColor: Color, modifier: Modifier = Modifier, icon: ImageVector? = null)`
- 모양(지금 4중 사본 값 그대로): `RoundedCornerShape(10)` · 배경 accent α0.10 · 패딩 h8 v4 · 아이콘 12 · 간격 4 · 글자 `medium10` accent 색(글자 크기는 2단계 a7).
- 도메인 매핑은 `:core:ui` 에 남긴다(본문만 `ChallengePill` 호출):

| 지금 | 파일:줄 | 새 |
|---|---|---|
| `VerificationStatusPill` | `UI/VerificationStatusPill.kt:33` | 매핑(대기중/인증완료/실패 → 색·아이콘·글자) + `ChallengePill` |
| `ResponseStatusPill` | `UI/ResponseStatusPill.kt:33` | 같음 |
| `ChallengeOutcomePill` | `UI/ChallengeOutcomePill.kt:48` | 같음 |
| 상세 `ForfeitedPill`(로컬 사본) | `detail:MissionCard.kt:115-141` | `ChallengePill("기권", error, icon = Flag)` — 로컬 함수 삭제 |

- 그대로 두는 것(역할이 다르다): `StatusPillBadge`(로그인 브랜드 배지), `HeaderChip`(중립 칩), `ForfeitedTag`(이름 옆 글자 표시), `RelationBadge`(검색 행의 비클릭 상태 칸 — §4-2).

### 1-12. 확인 다이얼로그 — 로컬 사본 3개 삭제

- 공용 `ConfirmDialog` 버튼 색 토큰 정정: `colorScheme.point` → **`text.point`**(`UI/ConfirmDialog.kt:35-44`). 근거: `point` 는 "텍스트/아이콘/버튼이 아닌 자리" 토큰(`ChallengeColorScheme.kt:21` KDoc). 강조 위치 규칙(destructive 면 취소가 강조)은 그대로.

| 지금 | 파일:줄(호출) | 새 |
|---|---|---|
| 맹세 `ExitConfirmDialog` | `oath:component/ExitConfirmDialog.kt:13`(`OathRoute.kt:110`) | `ConfirmDialog(title = "작성 중인 내용이 사라져요", message = "맹세를 마치지 않고 나가면 입력한 미션과 서명이 저장되지 않아요.", confirmLabel = "나가기", dismissLabel = "계속 작성", destructive = true)` |
| 인증 `ExitConfirmDialog` | `verify:component/ExitConfirmDialog.kt:13`(`VerifyRoute.kt:129`) | `ConfirmDialog("인증을 그만둘까요?", "지금 나가면 촬영한 사진이 사라져요.", "나가기", dismissLabel = "계속하기", destructive = true)` |
| 인증 `CameraPermissionDialog` | `verify:component/CameraPermissionDialog.kt:13`(`VerifyRoute.kt:124`) | `PermissionSettingsDialog(title = "카메라 권한이 필요해요", message = "인증 사진은 실시간 촬영으로만 올릴 수 있어요. 설정에서 카메라 권한을 허용해 주세요.")` — 버튼 문구는 공용(`설정 열기`/`나중에`)으로, §5 |

---

## 2. 에러 상태 — 화면별 (b)1

공통 동작(이미 알림·랭킹·전적·보관함이 쓰는 패턴 그대로):
- **첫 조회 실패 → `Error` 상태 → `ErrorStateCard`**. 데이터가 이미 있는 상태에서 다시 불러오다 실패 → 지금 화면 유지 + 스낵바.
- `다시 시도` = `uiState.restart()`(`TriggerStateFlow`) → `Loading` → 재조회.
- 원인: 원격 데이터소스는 실패 시 아무것도 emit 하지 않고 끝나(`FriendsRemoteDataSourceImpl.kt:36-50` 등) `combine` 이 값을 못 낸다 → 로딩 영구. 구현(채널 플로우 + onError 에서 Error 송신, 또는 onEmpty)은 모바일 판단 — 알림 `NotificationViewModel.kt:47-66` 와 같은 모양을 권장.
- 스낵바: 첫 조회 실패 때는 **Error 화면만**(지금처럼 실패 개수만큼 스낵바가 쌓이지 않게).

| 화면 | 지금 | Error 화면 | 자리 |
|---|---|---|---|
| 홈 | `HomeUiState` = Loading·Data(`HomeUiState.kt:25-36`), `getMyRecord`·`getActiveChallenges` 에 onEmpty 없음(`GetHomeDataUseCase.kt:25-26`) → 하나만 실패해도 로딩 영구 | `ErrorStateCard("챌린지 목록을 불러오지 못했어요")` — 기록·진행 중 **어느 하나라도** 실패하면 Error(받은 도전장·대기·안 읽음·유저정보는 지금처럼 기본값으로 흘린다) | `HomeTopBar` 아래(알림 벨은 살아 있다), 바깥 `padding(h20, v16)`. **FAB 숨김** |
| 친구 탭 | Loading·Empty·Data(`FriendsState.kt:10-19`), `GetFriendsDataUseCase.kt:11-16` onEmpty 없음 | `ErrorStateCard("친구 목록을 불러오지 못했어요")` — 만들기 1단계 실패 문구와 같은 글자 | `ChallengeTabTopBar("친구")` 아래. 검색 진입 액션은 그대로 |
| 친구 검색 | 실패 시 `Searching` 에서 멈춤(`FriendsSearchViewModel.kt:55-63`) | 새 phase `Error` → `EmptyStateCard(CloudOff, "검색하지 못했어요", "잠시 후 다시 시도해 주세요", primary = 다시 시도/Refresh, container = Plain)` — `다시 시도` = 지금 검색어로 재검색. 검색어를 바꾸면 Error 해제 | 결과 자리, `padding(h20, top 64)`(빈 결과·힌트 자리와 같음). 카드가 아닌 Plain — 검색 결과 영역은 카드 목록이라 큰 카드가 결과처럼 보이지 않게 |
| 마이페이지 🟡 | Loading 에 갇히지 않음 — `userInfo = null` 이면 빈 닉네임 카드(`MyPageScreen.kt:51`), 재시도 없음 | 화면 전체 Error 로 바꾸지 **않는다**(로그아웃·탈퇴·테마는 실패와 무관하게 써야 한다). `ProfileCard` 안에서만: 닉네임 자리 `프로필을 불러오지 못했어요`(medium14 `text.secondary`) + 그 아래 `ChallengeTextButton("다시 시도", color = text.point, contentPadding = PaddingValues(start = 0.dp, end = 16.dp))` → `restart()` — 글자 시작선 = 위 안내 글자·아래 전적 요약 줄과 같은 선(§1-5 정렬 규칙). 전적 요약 `전적을 불러오지 못했어요`(`MyPageState.kt:41`)·포인트 `—` 는 지금 그대로 | `ProfileCard` 안 |

---

## 3. 문구 — 맹세(수락) 화면 해요체 (b)4 + 0단계에서 같이 바뀌는 문구

만들기에서 확정한 글자를 **그대로 재사용**한다([challenge-create-steps design.md](../challenge-create-steps/design.md) §8).

| 자리 | 파일:줄 | 기존 | 새 |
|---|---|---|---|
| 맹세 부제 | `oath:OathFormScreen.kt:79` | `서명하면 수정 불가! 진짜야?` | `서명하면 고칠 수 없어요. 정말 맹세할까요?` (= `create:OathScreen.kt:72`) |
| 맹세 툴팁 제목 | `oath:OathFormScreen.kt:130` | `사진으로 인증할 수 있는 미션을 적어줘` | `사진으로 인증할 수 있는 미션을 적어 주세요` (= `MissionInputScreen.kt:66`) |
| 맹세 툴팁 본문 | `oath:OathFormScreen.kt:131` | `금연·금주처럼 안 하는 것을 지키는 미션은 사진으로 증명할 수 없어` | `금연·금주처럼 안 하는 것을 지키는 미션은 사진으로 증명할 수 없어요` (= `:67`) |
| 맹세 그룹 시작 안내 | `oath:OathState.kt:73` | `아직 ${n}명이 응답하지 않았어. 모두 응답하거나 신청자가 먼저 시작하면 시작돼` | `아직 ${n}명이 응답하지 않았어요. 모두 응답하거나 ${신청자 닉네임}님이 시작하면 시작돼요.` — 뒷문장 = 상세 `ChallengeDetailState.kt:138` 과 같은 글자(주어 `신청자` → 닉네임). 맹세 상태에 신청자 닉네임이 없으면 `신청자가` 를 유지(`…신청자가 먼저 시작하면 시작돼요.`) — 모바일 확인 |
| 맹세 버튼 | `oath:OathFormScreen.kt:173` | `맹세한다! 🔥` | 그대로(선언문 — create §7-①) |
| 상세 에러 제목 | `detail:ChallengeDetailErrorScreen.kt:38` | `계약서를 불러오지 못했어요` | `챌린지를 불러오지 못했어요` |
| 에러 부제(공용) | `NotificationErrorScreen`·`RankingErrorScreen`·`ArchiveErrorScreen`·`FriendPickScreen.kt:54` | `잠시 후 다시 시도해주세요` | `잠시 후 다시 시도해 주세요`(띄어쓰기 — 만들기 흐름 "해 주세요" 기준) |
| 에러 부제(서버 message) | `FriendRecordErrorScreen.kt:30`, `OathErrorScreen`, `ChallengeDetailErrorScreen` | 서버·네트워크 원문(예: `Internal Server Error`, `네트워크 오류가 발생하였습니다. …`) | `잠시 후 다시 시도해 주세요`(§7-②) |
| 친구 검색 에러(신규) | — | — | `검색하지 못했어요` / `잠시 후 다시 시도해 주세요` / `다시 시도` |
| 홈 에러(신규) | — | — | `챌린지 목록을 불러오지 못했어요` / 공용 부제 / `다시 시도` |
| 친구 탭 에러(신규) | — | — | `친구 목록을 불러오지 못했어요` / 공용 부제 / `다시 시도` |
| 마이 프로필 실패(신규) | — | (빈 닉네임) | `프로필을 불러오지 못했어요` · `다시 시도` |
| 만들기 1단계 빈 상태 부제 | `create:FriendPickScreen.kt:63` | `친구를 추가하고 챌린지를 걸어보세요` | `친구를 추가하고 챌린지를 걸어 보세요` |
| 홈 빈 상태 부제 | `home:NoChallengeSection.kt` | `친구에게 새 챌린지를 걸어보세요` | `친구에게 새 챌린지를 걸어 보세요`(보조용언 띄어쓰기, 공용 카드로 옮기며) |
| 친구 빈 상태 부제 | `FriendsEmptyScreen.kt:28` | `친구를 추가하고 함께 챌린지를 시작해보세요` | `친구를 추가하고 함께 챌린지를 시작해 보세요` |
| 카메라 권한 본문 | `verify:CameraPermissionDialog.kt:31` | `…카메라 권한을 허용해주세요.` | `…카메라 권한을 허용해 주세요.` |
| 카메라 권한 버튼 | `verify:CameraPermissionDialog.kt:41,50` | `설정으로 이동` / `닫기` | `설정 열기` / `나중에`(공용 `PermissionSettingsDialog.kt:45,54`) |
| 접근성(신규) | 로딩·스피너 | — | `불러오는 중` / `처리 중` |

- 0단계 **밖**(2단계·별건): 로그인 약관·구분선, 메인 뒤로가기 스낵바(하십시오체), 네트워크 에러 원문(`remote/network/…/ApiResult.kt:50` 하십시오체 — 스낵바로 나간다, 서버·네트워크 레이어 소관), 랭킹 문구, 마이 메뉴 문구, `MY` 탭 라벨, 상세 기권 다이얼로그 혼용체.

---

## 4. 화면별 수정 목록

### 4-1. 터치 (b)3 — 텍스트 버튼·작은 아이콘

| 화면 | 대상 | 지금 | 새 | 방식 |
|---|---|---|---|---|
| 상세 | `기권하기` | 44 | 48 | §1-5 `ChallengeTextButton` |
| 상세 | 사진 `다시 시도` | 28 | 48 | §1-5 |
| 마이 | `회원 탈퇴` | 44 | 48 + 비활성 α0.4 | §1-5 |
| 친구 검색 | 검색어 지우기 X | 14 | 48 | §1-9 |
| 만들기·맹세 | 툴팁 ⓘ | 16 | 48(T2) | §1-2 |
| push 화면 전부 | 뒤로가기 | 40 | 48 | §1-1 |
| 마감 캘린더 | 월 화살표 / 제목 / 날짜 | 36 / 40 / 44 | 48 / 48 / 48 | §1-3 |

### 4-2. 36dp 행 버튼 → 48 (b)2 — 360dp 폭 한 줄 유지 계산

모든 행 버튼: `IconTextButton(minHeight = 48)`(지금 `height = 36.dp`). 글자·아이콘·패딩 그대로. 폭은 360dp 화면 기준(목록 좌우 패딩 20 → 카드 320).

| 행 | 파일:줄 | 버튼 | 높이 변화 | 가로(360) | 판정 |
|---|---|---|---|---|---|
| 홈 받은 도전장 수락·거절 | `home:ReceivedChallengeCard.kt:194-222`(`:207,219` 36) | 가로 1:1 각 144dp(내용 74) | 카드 +12 | 변화 없음 | ✅ 한 줄 |
| 친구 탭 받은 요청 수락·거절 | `friends/list:FriendRequestCard.kt:59-79`(`:67,77` 36) | 74 + **8**(지금 6, 0-1) + 74 | 카드 72 그대로(아바타 48 = 버튼 48) | 닉네임 자리 296−48−12−12−156 = **≈68dp(한글 약 5자)**, 지금 70 | ✅ 한 줄 — 5자 넘으면 말줄임(지금과 같음) · §7-④ |
| 친구 검색 NONE `친구 요청` / REJECTED `다시 요청` / RECEIVED `수락` | `friends/search:FriendSearchItem.kt:92-102,125-135,143-155` | 106 / 106 / 74 | 카드 68 → 72(+4, 아바타 44·패딩 12 기준) | 닉네임 ≈122 / 122 / 154dp | ✅ |
| 친구 검색 REQUEST_SENT `요청 보냄` + 취소 | `FriendSearchItem.kt:104-123`(취소 Box `size(36)` `:109-115`) | 배지 84(비클릭, 36 그대로) + 6 → **8** + 취소 Box **48**(아이콘 14 → 16, `clip(r12)` 유지) | 72 | 닉네임 102 → **≈88dp(약 6자)** — 가장 좁은 행 | ✅ |
| 친구 검색 FRIEND `이미 친구` | `:137-141` | 비클릭 배지 | 72 | 153 | 변화 없음 |

- 처리 중 잠금(audit 🟡 친구 탭 연타)은 0단계 밖 — 다만 `FriendRequestCard` 에 `enabled` 파라미터가 없어 `IconTextButton` 비활성 모양(0-3)을 못 쓰는 상태라는 점만 기록.
- 🔴 모바일 실측: 360×640dp 에서 위 세 카드의 닉네임이 표의 자리만큼 보이는지, 큰 글자(1.3배)에서 버튼 글자가 두 줄이 되며 높이가 늘어나는지(0-2 로 잘리지 않고 늘어나야 정상).

### 4-3. 탭 제목 (a8)

- 친구 탭 제목 bold18 → **bold20**(§1-9). 그 밖 탭은 이미 bold20.

---

## 5. 문구 표 요약 (기존 → 새)

§3 표가 전부다. 추가 — 공용 카드 파라미터 이동으로 **글자는 같은데 출처만 바뀌는 것**: `카카오톡으로 초대하기`(EmptyStateCard 기본값 → 친구 빈 화면 호출부), `친구 추가하기`(기본 아이콘 PersonAdd → 호출부 명시).

---

## 6. 모바일 작업 순서 제안 (공용 먼저 → 화면 치환, 묶음마다 회귀 확인)

| 묶음 | 내용 | 바뀌는 화면 | 회귀 확인 |
|---|---|---|---|
| **M1 designsystem 기반** | §1-1 뒤로가기 48 · §1-2 툴팁 T2 · §1-3 캘린더 · §1-4 `IconTextButton`(`minHeight`·비활성·icon nullable) / `NormalButton` 48 / `SelectedButton` 비활성 / `LoadingIconButton` **core:ui → DS 이동**(bold16·minHeight·icon nullable·스피너 설명, 호출부 import) · §1-9 `heightIn(56)`·`ChallengeTabTopBar` · §1-5 `ChallengeTextButton` · §1-6 `ChallengeLoadingScreen` · §1-11 `ChallengePill` (신규 3개는 아직 호출 없음) | push 화면 뒤로가기, 캘린더 시트, 만들기·맹세 툴팁, 만들기·맹세 CTA 글자 bold14 → 16(§7-③). 🔴 `height` → `minHeight` 이름 변경으로 36dp 호출부 5곳이 컴파일 에러 → **이 묶음에서 48 로 같이 고친다**(= §4-2 를 M1 에 흡수) | 전 화면 Preview(`@ThemePreviews` 다크·라이트), 캘린더 시트 360×640 실측, 툴팁 실기기 탭 |
| **M2 core:ui 기반** | §1-10 `EmptyStateCard` 새 API + `ErrorStateCard` · §1-8 `ChallengeBottomCtaBar` · §1-11 pill 3종 본문 치환 · §1-12 `ConfirmDialog` 토큰 | EmptyStateCard 호출 8곳(파라미터 이름), pill 쓰는 카드·상세 | 빈·에러 화면 전부 Preview, 만들기 5단계 360×640 키패드 여유 다시(글자만 커져 높이 변화 0 예상) |
| **M3 사본 치환** | §1-6 로딩 12곳 · §1-10 빈·에러 사본(NoChallengeSection·FriendPickPlaceholderCard·Notification/Archive 빈·Oath/Detail 에러) · §1-11 ForfeitedPill · §1-12 다이얼로그 사본 3 · 에러 부제 고정(§7-②) | 홈 빈, 만들기 1단계 빈·실패(아이콘 원 → r16), 알림·보관함 빈, 맹세·상세 에러(가운데 → 카드), 인증 다이얼로그 | 각 화면 Preview + 맹세·인증 나가기 동작, 카메라 권한 거부 흐름 |
| **M4 CTA·하단 바** | §1-7 주 CTA 치환(상세·시트·인증 3화면) · §1-8 바 치환(만들기 이름만, 상세 `StartNowBar`, 맹세 하단) | 상세 지금 시작(로딩 표시 생김), 시트, 인증 3화면, 맹세 하단(구분선·배경 생김) | 상세 하단 여백(`onSizeChanged`)이 마지막 카드·기권을 가리지 않는지, 맹세 서명 → 제출, 인증 촬영 → 제출 |
| **M5 화면 수정** | §2 에러 상태 4화면(ViewModel·UiState·테스트) · §4-1 텍스트 버튼(기권·탈퇴·사진 재시도) · §1-9 검색 상단바 · §4-3 친구 탭 제목 · §3 맹세 문구 | 홈·친구 탭·검색·마이·상세·맹세 | ViewModel 테스트: 첫 조회 실패 → Error, 재시도 → Loading → Data, Data 후 실패 → 스낵바·화면 유지. 문구 grep(맹세 모듈 반말 어미 0) |

- M1·M2 는 화면 동작을 바꾸지 않고 모양만 바꾼다 → 먼저 넣고 실기기 한 바퀴. M5 만 ViewModel 이 바뀐다.
- 각 묶음 = 커밋 1개 이상, 묶음 사이에 사용자 실기기 확인(특히 M1 터치·M4 하단 바).

---

## 7. 판정됨 (2026-12-11 사용자)

| # | 항목 | **판정** | 기각 | 근거 |
|---|---|---|---|---|
| ① | 공용 컴포넌트 배치 규칙 | **사용자 기준: 버튼·상단바처럼 제일 작은 단위 = `:core:designsystem` / 카드처럼 조합해서 나오는 것 = `:core:ui`.** 앱 CLAUDE.md 에 한 줄 추가(모바일). 결과: `LoadingIconButton` 을 DS 로 이동, 나머지 배치는 디자인 제안과 같음(DS — 텍스트 버튼·로딩·pill·탭 상단바 / UI — 빈·에러 카드·하단 CTA 바·다이얼로그·pill 매핑) | 디자인 제안 "도메인을 모르면 DS / 알면 UI"(이 기준이면 `LoadingIconButton` 은 core:ui 에 남았다) | 사용자 결정. 크기(단위) 기준이 도메인 기준보다 판단이 쉽다 |
| ② | 에러 카드 부제 | **판정: 추천안 —** **고정 문구 `잠시 후 다시 시도해 주세요`**(서버 message 를 부제로 쓰지 않는다) | 서버 message 그대로(지금 전적·맹세·상세) | 실패 문구 출처가 섞여 있다 — HTTP 실패는 영문(`Internal Server Error`), 네트워크는 하십시오체(`ApiResult.kt:50`). 에러 화면의 일은 "다시 시도" 로 이끄는 것. 원인 문구가 필요하면 스낵바가 맡는다 |
| ③ | 주 CTA 글자 | **판정: 추천안 —** **`bold16` 로 통일**(만들기·맹세의 `LoadingIconButton` bold14 → 16) | bold14 로 통일(상세·인증 5곳이 바뀜) | 주 CTA 사용처 다수(상세·시트·인증 4·지금 시작)가 bold16. 만들기 design.md(확정)에는 버튼 글자 크기 명세가 없어 뒤집는 결정 아님 — 다만 만들기 하단 바 높이는 그대로(52 안) |
| ④ | 친구 받은 요청 카드 | **판정: 추천안 —** **한 줄 유지**(버튼 높이만 48, 닉네임 ≈68dp·약 5자 넘으면 말줄임 — 지금과 같음) | 두 줄(닉네임 한 줄 전체 폭 + 아래 수락·거절 1:1, 카드 72 → 128) | 0단계 범위는 터치 — 배치 재설계는 2단계 화면 수정과 함께 보는 게 회귀가 작다. 아바타로 사람을 알아볼 수 있고, 요청 카드는 몇 장 되지 않는다. 닉네임이 잘려 문제가 되면 2단계에서 두 줄 안을 Lovable 로 비교 |

---

## 변경 이력
| 일시 | 변경 |
|------|------|
| 2026-12-11 | 최초 작성(draft) — 0단계 공통 규칙(터치 T1/T2·최소 높이·비활성·배치), 공용 컴포넌트 12항목(뒤로가기·툴팁·캘린더·버튼 3종·텍스트 버튼·전체 로딩·주 CTA·하단 CTA 바·상단바/탭 제목/검색 상단바·빈/에러 카드·pill·다이얼로그) + 대체할 사본 파일:줄, 에러 상태 4화면, 36dp 행 360dp 폭 계산, 맹세 문구 해요체 표, 모바일 묶음 M1~M5. 판정 요청 4건. Lovable 프리뷰 없음(새 모양 0) |
| 2026-12-11 | **확정본** — §7 판정 4건(사용자): ① 배치 = 제일 작은 단위(버튼·상단바) DS / 조합(카드 등) core:ui — 이 기준으로 `LoadingIconButton` DS 이동(§0-4·§1-4·§1-8) ② 에러 부제 고정 문구 ③ 주 CTA bold16 ④ 친구 요청 카드 한 줄 유지 — 추천안. 판정 대기 0 |
| 2026-12-11 | 모바일 M3 질의 반영 — §1-10 `Plain` 안쪽 패딩 0(지금 위치 유지, 바깥 h20·top 64 그대로) · §3 만들기 1단계 빈 상태 부제 `걸어 보세요` 행 추가 |
| 2026-12-11 | 구현 후 디자인 확인(모바일 mobile-report 🔸) — `ChallengeTextButton` 에 `contentPadding`(기본 가로 16) 추가, 글자 줄과 왼쪽 정렬일 때 start 0 규칙(§1-5). 마이 ProfileCard `다시 시도` 에 적용 — 시작선을 위아래 글자 줄에 맞춤, 터치 66×48 유지, 음수 offset 불채택 |
