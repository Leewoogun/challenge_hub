# Mobile Report — design-system-refresh 0단계 (기반 정비)

- 작성: mobile(challenge-app 레포 세션), 2026-12-11
- 기준 문서: [design.md](./design.md)(확정 + M3 질의 반영 갱신: §1-10 Plain 안쪽 패딩 0 · §3 만들기 1단계 빈 부제) · [spec.md](./spec.md) · [audit.md](./audit.md)
- 브랜치: `feature/UX개선#6`(46246ee 위, 사용자 결정). 커밋 안 함
- 진행: **M1~M5 완료**. 묶음마다 컴파일·관련 테스트 통과 후 다음 묶음. 마지막에 전 영향 모듈 Android·iOS 재실행

## 묶음별 변경

### M1 — `:core:designsystem` 기반
- §1-1 뒤로가기: `ChallengeTopBarDefaults.IconButtonSize`(40) 삭제, IconButton 기본 48.
- §1-2 툴팁 ⓘ: T2(레이아웃 16, 클릭 노드 48, 리플 반지름 20).
- §1-3 캘린더
  - 화살표: 클릭 48 안에 원 36, 간격 0.
  - 제목: heightIn(48) + 펼침/접힘 stateDescription.
  - 날짜 행: 48. 🔸 클릭은 칸 전체로 옮겼다 — 원 40 에 두면 행을 키워도 터치 영역이 늘지 않는다. 리플은 원 40.
  - 요일 heightIn(32), 연월 칩 heightIn(52).
- §1-4 버튼
  - `IconTextButton`: `icon: ImageVector? = null`, `height` → `minHeight`(≥48), 비활성 α0.6/0.4.
  - `NormalButton`: heightIn(48).
  - `SelectedButton`: 비활성 α.
  - `LoadingIconButton`: core:ui → `DS/button/` 이동(호출부 import), bold16, heightIn(52), icon nullable, 스피너 "처리 중".
- §1-5 `ChallengeTextButton` · §1-6 `ChallengeLoadingScreen`(+`LoadingAlignment`) · §1-11 `ChallengePill` 신설.
- §1-9 `ChallengeBaseTopBar` heightIn(56), `ChallengeTabTopBar` 신설.
- §4-2 36dp 행 버튼 7곳 → minHeight 48(홈 받은 도전장 2, 친구 요청 2, 검색 행 3). 친구 요청·검색 REQUEST_SENT 버튼 간격 6 → 8, 취소 Box 36 → 48·아이콘 16.
- 명세 밖 1곳: `FriendsActionRow` 의 `height = 48` 2곳은 이름 변경 컴파일 에러라 `minHeight = 48` 로만 바꿨다. 모양 변화 0.

### M2 — `:core:ui` 기반
- §1-10 `EmptyStateCard` 새 API(`EmptyStateAction`·`EmptyStateActionsLayout`·`EmptyStateContainer`). 기본값 문구·아이콘을 없앴고, 호출 8곳을 새 파라미터로 옮겼다.
- 신설: `ErrorStateCard`(부제 고정 `잠시 후 다시 시도해 주세요`, CloudOff), §1-8 `ChallengeBottomCtaBar`+`CtaNotice`/`CtaNoticeTone`.
- §1-11 pill 3종 본문을 `ChallengePill` 로 바꿨다(모양 변화 0). §1-12 `ConfirmDialog` 버튼 색 `point` → `text.point`(라이트에서 조금 진해짐).
- 보이는 변화: 친구 빈 화면 부제 `시작해 보세요`·바깥 세로 24 → 16 · 보관함 에러/첫 빈 바깥 세로 8 → 16.

### M3 — 사본 치환
- §1-6 로딩 사본 11파일 → `ChallengeLoadingScreen` 한 줄(검색 Top). 만들기 `ChallengeCreateLoading` 은 삭제하고 호출부 2곳에서 직접 부른다(`overlay`).
- §1-10 사본 치환
  - 홈 빈 `NoChallengeSection`(삭제) → `EmptyStateCard(SideBySide)`.
  - 만들기 1단계 `FriendPickPlaceholderCard`(삭제) → Empty/ErrorStateCard.
  - 알림·보관함 빈 → Plain.
  - 에러 6개 → `ErrorStateCard`.
  - 상세 제목 `챌린지를 불러오지 못했어요`.
- §1-11 상세 로컬 `ForfeitedPill` → `ChallengePill`.
- §1-12 다이얼로그 사본 3개 삭제: 맹세·인증 `ExitConfirmDialog` → `ConfirmDialog`, 인증 `CameraPermissionDialog` → `PermissionSettingsDialog`.
- 🔸 디자인 질의 2건(답 반영)
  - ① Plain 안쪽 24 → **0**(알림·보관함 빈 위치 유지)
  - ② 만들기 1단계 빈 부제 `…걸어 보세요`
- 보이는 변화
  - 만들기 1단계 아이콘 박스 원 → r16, 실패 아이콘 CloudOff
  - 맹세·상세 에러: 가운데 → 위쪽 카드, 바깥 가로 32 → 20
  - 에러 부제 고정 문구, 카메라 권한 본문·버튼 `설정 열기`/`나중에`

### M4 — 주 CTA·하단 바
- §1-8 만들기 `StepBottomBar`(삭제)·`StepNotice` → 공용 `ChallengeBottomCtaBar`·`CtaNotice`. 만들기 상태는 `notices: List<CtaNotice>` 이고, 파일 상수로 고정해 get() 이 새 리스트를 만들지 않는다. 모양 변화 0.
- 상세 `StartNowBar` 는 공용 바 래퍼로 남겼다(Preview 유지).
  - summary → CtaNotice, 아래 패딩 16 → 20, `LoadingIconButton(loading = isStarting)`.
  - `onSizeChanged` 하단 여백 처리는 그대로다.
- 맹세 하단: 공용 바(구분선·α0.9 배경이 새로 생김), 안내 2줄 → notices, isPointShort 분기 유지.
- §1-7 시트: `IconTextButton(Outlined)` + `LoadingIconButton`, `ButtonHeight` 삭제. 인증 촬영·확인·완료 → `LoadingIconButton`. 확인의 "다시 촬영"은 Outlined, 스피너는 버튼 안. 상세 인증하기도 `LoadingIconButton`.
- 보이는 변화
  - 상세 지금 시작: 진행 중 스피너, 높이 ≈44 → 52
  - 인증 3화면: 버튼 높이 ≈44 → 52, r14 → r12
  - 시트 버튼 가로 안쪽 여백이 공용 기본 12 로 줄었다(긴 글자에서만 차이)

### M5 — 화면 수정
- §2 에러 상태
  - 홈: 기록·진행 중 실패 → Error 화면, FAB 숨김. 나머지 실패는 Data 뒤 스낵바.
  - 친구 탭: 첫 실패 → Error, 데이터 있으면 스낵바.
  - 친구 검색: 새 phase Error, 같은 검색어 재시도는 재시도 카운터로 처리, 검색어를 바꾸면 해제.
  - 마이: ProfileCard 안 `프로필을 불러오지 못했어요` + `ChallengeTextButton("다시 시도")`.
  - Error 화면 파일 신설 3개(`HomeErrorScreen`·`FriendsErrorScreen`·`FriendsSearchErrorScreen`).
- §1-5 텍스트 버튼: 상세 기권·마이 탈퇴(`ForfeitText`·`WithdrawText` 삭제), 사진 다시 시도.
- §1-9 검색 상단바 → `ChallengeBaseTopBar` + 공용 뒤로가기, 입력 48, X 48·아이콘 16. 친구·마이 → `ChallengeTabTopBar`(친구 제목 18 → 20).
- §3 맹세 문구 해요체. 그룹 시작 안내는 상태에 신청자가 있어 `…${닉네임}님이 시작하면 시작돼요.`(상세와 같은 글자). 반말 어미 grep 0(예외 `맹세한다! 🔥`, Preview 전용 서버 문장 흉내 2개).
- 🔸 판단 2건
  - 마이 첫 조회 실패는 스낵바 대신 카드 문구로 알린다(첫 실패는 화면이 말한다는 §2 공통 규칙). 기존 테스트 2개를 이 동작으로 고쳤다.
  - 검색엔 같은 결과 재조회가 없어 "데이터 후 실패" 는 행 동작 실패 스낵바(기존 테스트)와 "결과 중 새 검색어 실패 → Error"(추가)로 대신했다.

## 사용한 모바일 레포 스킬
- `design-system`(토큰·타이포·`@ThemePreviews`), `viewmodel`·`test-viewmodel`(M5 에러 상태). 묶음별 구현은 서브에이전트에 맡겼고, 본 세션이 묶음 사이마다 diff·보고를 검토하고 최종 검증을 돌렸다.

## 테스트 결과 (2026-12-11, XML 기준, 영향 모듈 16개)
| 타깃 | tests | failures+errors | skipped |
|---|---|---|---|
| Android (`testDebugUnitTest`) | **496** | 0 | 0 |
| iOS (`iosSimulatorArm64Test`) | **496** | 0 | 0 |

- 모듈: core:designsystem·ui, feature:home·ranking·notification·mypage(archive·mypage)·friends(list·record·search)·challenge(create·detail·oath·verify)·login·main.
- 컴파일: 영향 모듈 `compileCommonMainKotlinMetadata` · `:composeApp:compileDebugKotlinAndroid` `BUILD SUCCESSFUL`.
- M5 새 ViewModel 테스트:
  - 첫 실패 → Error
  - 재시도 → Loading → Data
  - Data 후 실패 → 스낵바·화면 유지
  - (홈·친구 탭·검색·마이)

## Working tree 상태
- 브랜치 `feature/UX개선#6`, 커밋 **`da3d7ff`** `feat: #6 디자인 시스템 기반 정비 (터치 영역·에러 상태·공용 컴포넌트 통합)`(106 files). 푸시·머지 안 함
- 남은 변경: ` M CLAUDE.md`(배치 규칙 한 줄) — 사용자 승인을 이 세션에서 확인하지 못해 커밋에서 뺐다

## 미해결 이슈
- 🔴 **앱 CLAUDE.md 배치 규칙 한 줄(design §7-①)은 넣지 않았다.** CLAUDE.md 는 이 세션의 작업 규칙이라 다른 세션 요청만으로 고치지 않고 사용자 승인을 기다리는 중이다.
- ✅ **ProfileCard `다시 시도` 위치(후속, 해결)**: `ChallengeTextButton` 에 `contentPadding`(기본 `PaddingValues(horizontal = 16.dp)`)을 열었다. ProfileCard 호출부만 `start = 0, end = 16` 을 넘겨 시작선을 위아래 글자 줄에 맞췄다(터치 66×48 유지, 음수 offset 없음, design §1-5·§2). 다른 호출부는 기본값이다. `:core:designsystem` 컴파일, `:feature:mypage:mypage` Android 24/24 · iOS 24/24.
- 🔸 홈 Error 화면은 규칙대로 `screen/` 에 두었고, 기존 홈 Loading 은 `component/` 에 있어 폴더가 섞였다(이번 범위 밖).
- 🔸 맹세 에러 제목 `계약서를 불러오지 못했어요` 는 §3 범위 밖이라 그대로 뒀다(상세만 `챌린지를…`).
- **실기기 확인 필요**
  - 캘린더 시트(`DeadlineCalendarSheet`) 360×640dp 에서 스크롤이 생기는지(날짜 행 44 → 48) — 생기면 44 로 되돌린다(design §1-3)
  - 툴팁 ⓘ 48 터치가 이웃 클릭 요소와 겹치지 않는지(만들기 미션·맹세)
  - 360×640dp 카드 닉네임 폭(친구 요청 ≈68dp, 검색 REQUEST_SENT ≈88dp)과 큰 글자 1.3배에서 버튼이 잘리지 않고 늘어나는지
  - 상세 하단 여백(지금 시작 바 높이 증가)이 마지막 카드·기권을 가리지 않는지
  - 맹세·인증 제출 흐름, 카메라 권한 거부 흐름

## API 계약 대비 구현 차이
없음 — API 변경 0

---

# 3단계 — 색·글꼴 값 교체 (§T8, 2026-12-11)

- 브랜치 `feature/UX개선#6`, 커밋 **`4918719`** `feat: #6 색 "인장과 불꽃"·Pretendard 통일, 계약서·결과 화면 다듬기`(17 files, da3d7ff 위). 푸시·머지 안 함. `CLAUDE.md` 는 제외
- 확정안: 색 = 후보 B "인장과 불꽃", 글꼴 = Pretendard 하나

## 묶음 A — 테마 값만 (T8-4 #1·#2·#3)
- #1 색
  - `Color.kt` raw 팔레트 재명명: `vermilion1~5`·`rose1~3`·`yellow1~2`·`green1~2`·`blue1~2`·`ink1~8`·`stone1~7`·`hanji1~7`. 각 계열은 어두운 값부터 밝은 값 순이고, `stone` 은 모바일에서 붙인 이름이다.
  - `ChallengeColorScheme` Dark·Light 를 §T8-2 표 38행과 스크립트로 대조했다(38/38 일치). 시멘틱 토큰·그룹 이름은 그대로이고 화면 코드 변경은 0 이다.
  - `BrandColors`·`ChallengeBrushes` 는 표에 "그대로" 라 바꾸지 않았다.
  - 범위 밖 수정: KDoc 의 "오렌지" 를 "주홍" 으로 바꿨다. `ThemePreviews` 에 하드코딩된 Preview 배경을 새 screen 값으로 바꿨다.
- #2 글꼴
  - Pretendard v1.3.9 공식 릴리스(`Pretendard-1.3.9.zip`, sha256 `04be351a…c428a`)의 `public/static` OTF 4개(Light·Medium·Bold·ExtraBold, 합계 약 6.33MB)를 추가했다.
  - GmarketSans 3개(약 7.34MB)는 삭제했다.
  - `pretendard()`: `bold20` 이상은 ExtraBold. 리소스 파일명은 `pretendard_*.otf`(소문자·밑줄)이다.
  - OFL 원문은 `core/designsystem/licenses/Pretendard-OFL.txt` 에 두었고, 빌드에는 포함되지 않는다.
  - GmarketSans 를 참조하는 코드는 0 이다.
- #3 오픈소스 고지 화면: **없음**. aboutlibraries 가 버전 카탈로그에 선언만 돼 있고 쓰이지 않는다. 그래서 새로 만들지 않았다.

## 묶음 B — 진지·장난 화면 (T8-4 #5, §T5·§T5-1)
- 디자인 질의 7건을 보냈고 답을 받아 반영했다.
- `core/ui/ContractCard`(맹세·만들기 공용)
  - 안쪽 여백 20 → 24, 행 간격 12 → 16
  - 행 값·문장 bold14 → medium14
  - 카드 제목과 `내기` 값의 색 `text.point` → `text.primary`
  - 제목 bold18, 이모지는 그대로
- 상세 `VsHeaderCard`
  - 결과 헤드라인 medium14 → bold20(ExtraBold)
  - **승리만** `brushes.fire` 배지(글자·트로피 `onPoint`, r12, 패딩 h12·v6)
  - 패배는 `error` 글자, 무승부는 `text.primary` 글자이고 배지가 없다
  - 받은 포인트: 라벨 "받은 포인트"(medium12 secondary) 아래에 숫자 bold30, 헤드라인 아래 8dp, 가운데 정렬. 색은 + 이면 `text.point`, 0 이면 `text.secondary`
- 변경 없음(디자인 답): 그룹 결과 행별 +금액, 랭킹(색 교체만), 결과 주 버튼(그라데이션 없음)
- ✅ 모바일 판단 2건 — 디자인 확인됨(그대로 유지, design §T5-1)
  - bold20 은 결과(승·패·무)에만 적용했다. 마감 전 "남은 시간"·"판정 대기 중" 헤드라인은 medium14 그대로다.
  - 승리 배지 안 트로피 아이콘 색을 `icon.onPoint` 로 바꿨다. 주홍 배지 위에서 주홍 아이콘은 보이지 않기 때문이다.

## 테스트 (XML 기준, 영향 모듈 16개, 0단계와 같은 집합)
| 타깃 | tests | failures+errors | skipped |
|---|---|---|---|
| Android (`testDebugUnitTest`) | **496** | 0 | 0 |
| iOS (`iosSimulatorArm64Test`) | **496** | 0 | 0 |

- `:composeApp:compileDebugKotlinAndroid` 는 BUILD SUCCESSFUL 이다.
- `@ThemePreviews` 다크·라이트는 렌더링하지 못했다(IDE 필요). 대신 테마 밖 `Color(0x…)` 하드코딩이 0 건임을 확인했다. 모든 색이 토큰을 거치므로 값 교체가 전 화면에 반영된다.

## Working tree
- 수정 10(designsystem 7 · ContractCard · VsHeaderCard · `CLAUDE.md`), 삭제 3(GmarketSans, 스테이징), 신규 2 폴더(`licenses/`, `composeResources/font` 의 otf 4개)
- ` M CLAUDE.md` 는 0단계 때부터 사용자 확인을 기다리는 배치 규칙 줄이다. 3단계 변경이 아니다.

## 실기기 확인 항목
- 카드 테두리(`line.border`)가 다크·라이트에서 카드와 바탕을 구분하는지(홈·친구·계약서 카드)
- 주 버튼의 밝은 글자(`button.text`)가 주홍 위에서 또렷한지, 비활성 α 에서 읽히는지
- 에러 장미색(`error`): 패배 헤드라인, 에러 카드, 기권 텍스트 버튼, 파괴적 다이얼로그 버튼
- Pretendard 로 바뀌며 생긴 줄바꿈·폭 변화: 긴 닉네임 카드, 하단 CTA 안내 2줄, 계약서 문장, 툴팁, 큰 글자 1.3배
- 승리 배지·받은 포인트 bold30 이 360dp 폭에서 넘치지 않는지(+999,999 같은 큰 금액 포함)
- 캘린더 선택 범위(`calendar.rangeBackground`)와 랭킹 1위 불꽃의 대비

## 미해결
- 🔴 `CLAUDE.md` 배치 규칙 한 줄: 사용자 확인 대기(0단계부터)
- 🔸 글꼴 리소스 파일명 표기(`pretendard_bold`, 기존 `GmarketSansTTFBold` 와 다름): 사용자 확인 대기
