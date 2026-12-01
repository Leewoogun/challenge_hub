# Design — friend-record

- **디자인 소스**: `/Users/hwamulman/woogunProject/challenge/challenge-design/oathbound-challenges`
- **참조 route**: `src/routes/friend-record.tsx`(신규) · `src/routes/friends.tsx`(행 탭 진입 추가)
- **승계 패턴**: `friends.tsx`(친구 행·아바타) · `archive.tsx`(지난 카드·결과 pill) · `mypage.tsx`(프로필 카드 64px 이니셜) · `index.tsx`(StatCell·진행 중 카드·빈 상태)
- **스냅샷 일시**: 2026-11-16 (Lovable 미커밋. 사용자 판단 대기)
- **검증**: `npx vite build` 성공, `npx tsc --noEmit` 0 errors, `eslint src/routes/friend-record.tsx` 0 errors. `friends.tsx`의 prettier 4건은 HEAD에서부터 있던 것이다(이번 편집으로 늘어나지 않았다)
- **토큰**: 새 토큰은 없다. 값은 [tokens.md](../../design-system/tokens.md)와 [colors.md](../../design-system/colors.md)를 본다. 아래에는 의미 이름만 적는다

프리뷰 상태는 `friend-record.tsx`의 `PREVIEW_STATE` 상수 하나로 전환한다: `data` / `no_completed` / `empty` / `loading` / `error`.

---

## 1. 진입: 친구 목록 행 탭

- 참조: `friends.tsx` `FriendListItem`
- 모바일: `:feature:friends:list` `FriendListItem`의 카드 전체를 클릭 영역으로 만든다(`Surface(onClick=…)`, 리플 포함). 이동은 `Route.Friends.Record(friendId)`(이름은 레포 컨벤션을 따른다).
- 모바일 행에는 대결 버튼이 없어서 클릭 영역이 겹치지 않는다. Lovable은 행 안에 대결 버튼이 있어서 아바타와 텍스트만 링크로 묶었다. 링크 안에 버튼을 넣지 않기 위해서다.
- 트레일링 chevron은 넣지 않는다. 앱 친구 행에 그 선례가 없고, 카드 리플만으로 탭할 수 있다는 게 드러난다.
- ⚠️ Lovable 친구 행의 `N승 N패 N무 🔥연승` 줄은 모바일에 없는 목데이터다. 여기서 "패"는 *내 패*라서 이 화면의 `내 승 : 친구 승`(D3)과 축이 다르다. **이번 feature에서 구현하지 않는다**(`friends.tsx`에 주석으로 남겼다).

## 2. 화면 구조

```
┌ TopBar  [←]  친구 전적                       ┐  ChallengeTopBar(title, onBack)
├──────────────────────────────────────────────┤
│ ScoreHeroCard                                │  §3.1
│   [이니셜 64]                                 │
│   민수                                        │
│     2      :      1                          │
│     나           민수                         │
│        무 1 · 양측 패배 1                     │
│   [ ⚔ 도전장 보내기 ]  (outline, 전체 폭)      │  §3.1.4
├──────────────────────────────────────────────┤
│ 진행 중                                 3개  │  §3.2 (0건이면 헤더까지 숨김)
│   [OngoingCard] …                            │
├──────────────────────────────────────────────┤
│ 지난 챌린지                                   │  §3.3 (건수 없음)
│   [PastCard] …                               │
│   (다음 쪽 로딩 스피너)                        │
└──────────────────────────────────────────────┘
```

- 한 개의 `LazyColumn`이다. 히어로, 섹션 헤더, 카드가 모두 item이다(스크롤 컨테이너 하나, 좌우 패딩 20.dp, 섹션 간격 20.dp, 카드 간격 12.dp. 홈·보관함 값과 같다).
- 빈 상태(§3.4)는 목록이 없어서 `LazyColumn` 대신 스크롤되는 `Column`으로 그린다. 히어로와 `EmptyStateCard` 사이는 20.dp다.
- 하위 화면이라 BottomNav가 없다(보관함과 같다).
- 제목에 닉네임을 넣지 않는다. `민수와의 / 수아과의`처럼 받침에 따라 조사가 갈리고, 닉네임은 바로 아래 히어로가 크게 보여 준다.

## 3. 화면 요소

### 3.1 ScoreHeroCard (스코어 영역)

- 참조: `friend-record.tsx` `ScoreHeroCard` · `ScoreCell` · `ScoreSubLine`
- 컨테이너: 카드(`background.card` + `line.border` 1dp, radius 16, padding 20). 내용은 가운데 정렬. mypage 프로필 카드와 같은 그릇이다.
- 프로필: `ProfileImage(imageUrl = friend.profileImageUrl, nickname, size = 64.dp, shape = RoundedCornerShape(16.dp))`. 그 아래 12.dp에 닉네임 `bold18`, 1줄, 말줄임. 닉네임과 스코어 행 사이는 16.dp다.
- **스코어 행**: 3열 `[내 칸] [:] [친구 칸]`. 좌우 칸은 `weight(1f)`라서 콜론이 항상 가운데에 온다.
  - 숫자: `bold48`(Lovable `text-5xl extrabold`), tabular(`tnum`, 자릿수가 바뀌어도 폭이 흔들리지 않게). 라벨은 숫자 **아래** `medium12`·`text.secondary`, 1줄 말줄임. 홈 `StatCell`과 같은 순서(값 위, 라벨 아래)다.
  - 라벨: 왼쪽 `나`, 오른쪽 친구 닉네임. **어느 숫자가 누구 것인지는 색이 아니라 글자로 알려 준다.**
  - 콜론: `bold30`·`text.secondary`.
  - 🔴 **색: 내 승 = `text.point`, 친구 승 = `text.primary`.** (Text 색은 `text.*` 그룹에서 고른다. `text.point`의 값은 `point`와 같은 orange1이고 mypage `ProfileCard` 선례와 같다.) **친구 승에 `error`를 쓰지 않는다.** `error`는 이 앱에서 "내 패"를 뜻하는 색인데(`challengeOutcomeVisualOf` LOSE/BOTH_LOSE), 친구 승은 내 패의 일부일 뿐이다. 빨간 숫자는 "N패"로 읽혀서, D3가 막으려던 `내 승 : 내 패` 오독을 색이 되살린다.
  - 값: `myWins`·`friendWins`를 **그대로** 쓴다. 🔴 `friendWins`를 "내 패"로, 혹은 반대로 바꾸는 식을 앱에 두지 않는다.
  - 접근성: 스코어 행을 `semantics(mergeDescendants = true) { contentDescription = "나 2승, 민수 1승" }` 하나로 읽힌다.

#### 3.1.1 muted 규칙 (스코어 전부 0)

- 스코어 4값이 **전부 0**이면 두 숫자를 모두 `text.secondary`로 그린다.
- 🔴 **두 규칙은 축이 다르다** (pm 판정 2026-11-16). *스코어를 어떻게 그리느냐*(muted·보조 줄)는 스코어 값을 본다. 그리는 대상과 같은 출처이기 때문이다. *화면이나 섹션이 비었느냐*(§3.3 지난 섹션 문구, §3.4 빈 상태)는 목록(§2 첫 페이지 + `ongoing`)을 본다. 서로 바꿔 쓰지 않는다. 홈 `StatsBar(muted = true)`의 신규 사용자 선례와 같다. `0 : 0`이 점수처럼 보이지 않게 하려는 것이다.
- 단, 진행 중도 0건이면 스코어 행 자체를 그리지 않는다(§3.4 빈 상태).

#### 3.1.2 승률을 그리지 않는다

- 스코어가 이야기의 전부다. 비율을 추가하면 분모를 총 챌린지 수(무·양측 패배 포함), HALF_UP으로 해야 하는데(CLAUDE.md), 그 값은 계약에 없고 앱에서 만들면 파생식이 된다. **그리지 않는다.**

#### 3.1.3 보조 줄과 0값 표기 규칙

- 형식: `무 {draws} · 양측 패배 {bothLose}`. `medium12`·`text.secondary`, 스코어 행 아래 12dp.
- 🔴 **0인 항목은 뺀다. 둘 다 0이면 줄 자체를 그리지 않는다.** 구분자 ` · `는 보이는 항목 사이에만 들어간다.

  | draws | bothLose | 표기 |
  |---|---|---|
  | 1 | 1 | `무 1 · 양측 패배 1` |
  | 2 | 0 | `무 2` |
  | 0 | 3 | `양측 패배 3` |
  | 0 | 0 | (줄 없음) |

  근거: 보조 줄은 "큰 숫자 말고 또 무슨 일이 있었나"에 답하는 자리다. `무 0`은 정보가 0이고, "양측 패배"는 긴 단어라 0일 때 그리면 소음이 된다. 이 카드는 친구마다 정적이라(전환이 없다) 줄이 있다 없다 해도 레이아웃이 흔들릴 걱정이 없다.
- muted(스코어 전부 0)일 때는 줄을 그리지 않는다. 어차피 둘 다 0이다.
- 문구는 **"양측 패배"**(앱 공용 `RESULT_BOTH_LOSE_TEXT`)다. spec D3 예시의 "둘 다 패배"가 아니다. 2026-11-16 사용자 확정(§6-①).

#### 3.1.4 재대결 CTA (spec D8, 2026-11-16 사용자 확정)

- 위치: 히어로 카드 안, 보조 줄 아래 16dp(보조 줄이 없으면 스코어 행 아래 16dp). 전체 폭.
- 컴포넌트: `IconTextButton(text = "도전장 보내기", icon = Icons.Filled.SportsKabaddi, style = IconTextButtonStyle.Outlined)`. 아이콘·문구·목적지는 빈 상태 CTA(§3.4)와 같다. 목적지는 `Route.Challenge.Create`이고, 이 친구가 선택된 채로 시작해 친구 선택 단계를 건너뛴다.
- 🔴 **Outlined이고 Filled가 아니다.** 이 화면의 주인공은 스코어라서, 그 바로 아래 채운 버튼이 시선을 가져가면 안 된다. 친구 행의 "대결" 버튼도 outline이다. 빈 상태에서는 할 일이 이것뿐이라 Filled로 둔다(§3.4).
- 노출 조건 = **히어로가 스코어 행을 그릴 때 항상**:

  | 상태 | 재대결 CTA |
  |---|---|
  | Data | 보인다 |
  | 끝낸 판 0 + 진행 중만 있음 | **보인다.** 같은 친구와 여러 판을 동시에 진행할 수 있다(서버 중복 제한은 *같은 날짜* 한 판뿐. `ChallengeCommandService` `MSG_DUPLICATE_OWN`). 같은 날짜로 중복 생성하면 생성 화면이 서버 문구로 막는다 |
  | Empty (§3.4) | **보이지 않는다.** 히어로가 스코어 행을 그리지 않고, `EmptyStateCard`의 CTA가 같은 일을 한다. 한 화면에 같은 CTA를 두 번 두지 않는다 |
  | Loading / Error | 보이지 않는다(히어로 자체가 없다) |

- 그래서 §3.3의 "끝낸 판 0 + 진행 중 있음" 지난 섹션 본문에 CTA가 없는 것은 그대로 맞다. 재대결 진입점은 히어로 하나다.

### 3.2 진행 중 섹션

- 참조: `friend-record.tsx` `OngoingSection` · `OngoingChallengeCard`
- 헤더: `진행 중`(`bold16`) + 오른쪽 `{n}개`(`medium12`·`text.secondary`). 홈 "진행 중인 챌린지 N개"와 같은 문법이다. **0건이면 헤더까지 섹션째 숨긴다**(spec D4. 홈 받은 도전장 섹션과 같다).
- 순서: 서버 `deadline ASC` 그대로.
- 카드: `:core:ui` `ChallengeCard` 골격(카드 컨테이너 + 첫 줄 + 미션 2행 + `ChallengePenaltyArea`)을 쓰되 **첫 줄 왼쪽만 다르다**(앞의 🔥 `LocalFireDepartment` 아이콘은 그대로 둔다. 홈·보관함 카드와 같은 계열로 보이게 해 준다):
  - 🔴 `vs {닉네임}` 대신 **상태 라벨**을 쓴다. 이 화면의 상대는 전부 같은 사람이라 `vs 민수`가 카드마다 반복되면 정보가 없다. 이 섹션에서 카드끼리 구분해야 하는 것은 상태다:

    | status | sentByMe | 라벨 |
    |---|---|---|
    | IN_PROGRESS | (무관) | `진행 중` |
    | PENDING | true | `보낸 도전장` |
    | PENDING | false | `받은 도전장` |

  - 🔴 방향은 계약 §1 `ongoing[].sentByMe`로 정한다. **미션이 null인지로 추론하지 않는다.**
  - 첫 줄 오른쪽: 남은 시간. `deadline`으로 `toRelativeKoreanString()`을 쓰고 **접미사는 붙이지 않는다**(홈 받은 도전장과 같다. "곧 마감"/"마감"이 반환되기 때문). Schedule 아이콘 14dp. 색은 `warning`, 마감 1시간 이내면 `error`(홈 `ReceivedChallengeCard` isUrgent와 같은 규칙).
- 미션 행: `나의 미션` / `{닉네임}의 미션`. 기존 `ChallengeCardMissionRow`(내 것은 bold14 진하게, 상대는 medium14 옅게).
  - 🔴 **미션 null은 PENDING에서만 생긴다**(받는 쪽이 수락하면서 자기 미션을 정한다). 빈칸이나 `-`로 두지 않고 언제 채워지는지 알려 준다. `medium14`·`text.secondary` 70%:
    - 내 미션 null(받은 도전장): `수락할 때 정해요`
    - 친구 미션 null(보낸 도전장): `수락하면 정해져요`
  - `ChallengeCardInfo.myMission/opponentMission`이 non-null `String`이라 그대로는 담을 수 없다. 모바일이 nullable로 넓힐지, 이 화면 전용 표현 모델을 둘지는 mobile이 정한다.
- 🔴 **인증 상태 pill은 없다**(`myVerification = null`, `opponentVerification = null`). 이 카드는 상세로 가는 입구일 뿐이고, 인증 현황은 홈과 상세가 보여 준다. 그래서 계약에 인증 상태 필드를 추가로 요청하지 않았다.
- 그리는 필드: `challengeId`(탭), `status`, `sentByMe`, `deadline`, `myMission?`, `friendMission?`, `bet`. `challengeDate`는 쓰지 않는다(홈 진행 중 카드도 deadline만 쓴다). 인증 상태 필드도 쓰지 않는다.
- 탭:
  - `PENDING && !sentByMe`(받은 도전장) → `Route.Challenge.Oath(challengeId)`. 홈 받은 도전장의 "수락"과 같은 목적지다(`HomeRoute.kt`의 onAcceptClick). 수락과 서명이 한 번의 원자 요청이라, 이 화면을 거쳐야 챌린지가 시작된다.
  - 그 외(진행 중, 보낸 도전장) → `Route.Challenge.Detail(challengeId)`. 서버 상세는 PENDING도 제공하고, 앱 상세 모델은 `mission: String?`으로 미맹세 상태를 표현한다.
  - 거절은 이 화면에 두지 않는다. 홈 받은 도전장 카드에만 있다.

### 3.3 지난 챌린지 섹션 (커서 무한 스크롤)

- 참조: `friend-record.tsx` `PastSection` · `PastChallengeCard`
- 헤더: `지난 챌린지`(`bold16`). **건수를 쓰지 않는다.** 쪽 단위로 받아서 화면은 전체 건수를 모르고, 스코어 합으로 계산하면 파생값이 된다.
- 카드: 보관함 카드와 같은 문법(`ChallengeCard` + outcome pill + 날짜, 인증 pill 없음). 차이는 하나뿐이다:
  - 🔴 첫 줄 왼쪽에서 `vs {닉네임}`을 빼고 **날짜만 남긴다**(`11월 12일`. 보관함 `dateText`와 같은 형식). 빼는 이유는 §3.2와 같다.
  - → `ChallengeCardHeader`에 "닉네임 없이 leading 텍스트만" 변형이 필요하다. `opponentNickname`을 nullable로 하든 `leadingText` 오버로드를 두든 mobile이 정한다. 보관함과 홈 호출부는 바뀌지 않아야 한다.
- 결과 pill: `ChallengeOutcomePill(myResult)`. 🔴 **4값 그대로** 쓴다. `BOTH_LOSE`를 `LOSE`로 접지 않는다("패배"와 "양측 패배"는 사용자에게 다른 사실이다).
- 기권 표시: **없다.** 보관함 카드에도 없고, 기권 여부는 상세가 보여 준다. 계약 `forfeited`는 삭제됐다(§5).
- 기권 건의 `challengeDate`는 마감일이라 미래 날짜일 수 있다(fr-backend 고지). 보관함 카드와 같은 동작이므로 따로 처리하지 않는다. 순서는 id가 정한다.
- 순서: 서버 `id DESC` 그대로. 앱이 `challengeDate`로 다시 정렬하지 않는다. 날짜는 표시용이다(ADR-0014 "표시는 시각, 순서는 id").
- 다음 쪽: `:core:ui` `PaginationEffect`. 🔴 멈출지는 `isPageEnd`로 판단하고, 다음 요청에는 응답의 `nextChallengeId`를 **그대로** 넣는다. 마지막 카드의 id를 꺼내 쓰지 않는다.
- 다음 쪽 표시: **`!isPageEnd`인 동안** 목록 끝에 작은 스피너(`CircularProgressIndicator` 20dp, `point`) 한 줄을 계속 보여 준다. 요청 중일 때만 보이는 것이 아니다. "아직 더 있다"는 신호를 목록 끝에 고정해 둔다. `isPageEnd`면 아무것도 그리지 않는다(끝 문구도 없다).
- 다음 쪽 실패: 목록은 유지하고 스낵바로 서버 `message`를 보여 준다. 스크롤하면 다시 시도한다(알림 목록 `NotificationViewModel` 선례).
- **재진입 재조회 실패**(상세·Oath에서 돌아와 다시 부를 때): 이미 Data가 있으면 스낵바만 띄우고 화면은 그대로 둔다(알림 선례). 직전이 Empty였으면 Error 화면(§3.5)으로 간다.
- 탭: `Route.Challenge.Detail(challengeId)` (spec D5).
- **끝낸 판 0(§2 첫 페이지 빈 배열) + 진행 중 있음**(첫 챌린지 진행 중): 헤더는 남기고 본문에 `아직 끝낸 챌린지가 없어요`(`medium12`·`text.secondary`, 가운데, 상하 32dp)만 둔다. **CTA는 두지 않는다.** 이미 붙고 있는 중이라 "도전장 보내기"는 할 일이 아니다. "끝낸"은 보관함과 같은 어휘다.

### 3.4 빈 상태 (기록 0 + 진행 중 0)

- 참조: `friend-record.tsx` `FriendRecordEmptyState`
- 🔴 판별(계약 §2 합의, fr-backend·fr-mobile 2026-11-16): **§2 첫 페이지 `challenges`가 빈 배열이고, 동시에 §1 `ongoing`이 빈 배열.** 스코어로 판별하지 않는다. 불변식상 답은 같지만, 목록 쪽이 화면에 실제로 그릴 것을 기준으로 삼는다.
- 그래서 첫 화면은 §1과 §2 첫 페이지가 **둘 다** 도착한 뒤에 그린다. 그 전까지는 Loading이다(§3.5).
- 구성: ScoreHeroCard는 **프로필과 닉네임만** 그린다(스코어 행과 보조 줄 없음. `0 : 0` 위에 "붙어본 적 없다"를 쓰면 같은 말을 두 번 하게 된다) + 그 아래 `EmptyStateCard`:
  - `title = "아직 붙어본 적 없어요"` (spec D6)
  - `subtitle = "{닉네임}에게 첫 도전장을 보내보세요"`. "에게"는 받침과 무관하게 붙는다.
  - `ctaLabel = "도전장 보내기"`, `icon = ctaIcon = Icons.Filled.SportsKabaddi`(홈·보관함 "챌린지 만들기"와 같은 아이콘. Lovable `Swords`에 해당)
> 🔄 2026-11-18 **② 그룹 챌린지에서 바뀐다** — 친구 선택 단계를 건너뛰지 않고 *그 친구가 미리 선택된 채* 다중 선택 step 에서 시작한다(다른 친구를 더 고를 수 있어야 하므로, [group-challenge design.md §2.1](../group-challenge/design.md)). 아래 문장은 #3 구현 시점의 사실이다.
  - CTA → `Route.Challenge.Create`에 선택 상대 = 이 친구(spec T-M3. 친구 선택 단계를 건너뛴다)
  - `onClickInvite = null` (보조 버튼 없음)

### 3.5 Loading / Error

- **Loading**(첫 조회. §1과 §2 첫 페이지가 둘 다 도착할 때까지): TopBar 아래 화면 가운데 `CircularProgressIndicator(point)`. 홈과 알림 선례이고, 앱에 스켈레톤 선례는 없다.
- **Error**(첫 조회 §1 실패): `EmptyStateCard(title = "전적을 불러오지 못했어요", subtitle = {실패 message 그대로}, ctaLabel = "다시 시도", icon = Icons.Filled.CloudOff, ctaIcon = Icons.Filled.Refresh)`. 알림·보관함 에러 화면과 같은 문법이다. 🔴 `ctaIcon`을 넘겨야 한다(기본값이 PersonAdd라서).
- 🔴 **친구 아님(705)도 이 Error 화면으로 처리한다. 다이얼로그를 따로 그리지 않는다.** (2026-11-16 fr-mobile 제약 반영)
  - 제약: 앱의 error 채널은 message 문자열뿐이라 code로 분기할 수 없다(challenge-create 계약 선례). 그래서 705와 네트워크 오류가 같은 경로를 탄다.
  - (a) 단일 버튼 다이얼로그(확인 → 뒤로)를 고르면 **네트워크 오류에서 재시도가 사라진다.** 일시적 실패가 더 흔하니 이 손실이 더 크다.
  - (b) Error 화면을 고르면 705에서도 재시도 버튼이 보인다. 눌러도 같은 문구가 다시 뜰 뿐 해는 없고, 뒤로는 상단바가 준다. 부제에 서버 message(`친구를 찾을 수 없어요`)가 그대로 나오니 사용자는 이유를 알 수 있다.
  - → **(b)**. 챌린지 상세도 지금 같은 방식이다(`ChallengeDetailViewModel.kt`에서 Error state에 message를 띄운다).
- 두 호출의 실패 범위: **첫 조회는 §1과 §2 첫 페이지를 한 단위로 본다.** 둘 중 하나라도 실패하면 위 Error 화면 하나를 띄우고, 재시도하면 둘 다 다시 부른다. 빈 상태 판별에 둘 다 필요해서(§3.4), 부분 화면을 그리면 판별할 수 없는 상태가 생긴다. 다음 쪽(§2 두 번째 페이지부터) 실패만 스낵바로 처리한다(§3.3). 병렬 호출 여부는 mobile이 정한다.

### 3.6 상태 요약

| 상태 | 히어로 | 진행 중 | 지난 |
|---|---|---|---|
| Loading | — | — | — (가운데 스피너) |
| Error | — | — | — (Error 카드) |
| Empty (§2 첫 페이지 [] + ongoing []) | 프로필만 | 숨김 | EmptyStateCard + 도전장 보내기 |
| §2 첫 페이지 [] + 진행 있음 | 프로필 + `0 : 0`(스코어 전부 0 → muted), 보조 줄 없음, 재대결 CTA(outline) | 표시 | `아직 끝낸 챌린지가 없어요` |
| Data | 프로필 + 스코어 + 보조 줄(0값 규칙) + 재대결 CTA(outline) | 0건이면 숨김 | 카드 + 무한 스크롤 |

---

## 4. 컴포넌트 매핑

| Lovable 소스 (`friend-record.tsx`) | Compose 제안 | 비고 |
|---|---|---|
| header + ArrowLeft + `친구 전적` | `ChallengeTopBar(title = "친구 전적", onBack)` | 있음 (`:core:designsystem`) |
| `ScoreHeroCard` | 신규 `FriendRecordScoreCard` | feature `component/` (배치 규칙: 도메인 전용) |
| 이니셜 64px | `ProfileImage(size = 64.dp, shape = RoundedCornerShape(16.dp))` | 있음 (`:core:ui`) |
| `ScoreSubLine` | 위 카드 내부 private | §3.1.3 규칙 |
| `SectionHeader` | feature 내부 private | 홈 섹션 헤더와 같은 스타일 |
| `OngoingChallengeCard` | `ChallengeCard` 골격 + 첫 줄 leading=상태 라벨 + 남은 시간 | ⚠️ `ChallengeCardHeader` leading 변형 필요, 미션 nullable 표현 필요 |
| `PastChallengeCard` | `ChallengeCard` 골격 + 첫 줄 leading=날짜 + `ChallengeOutcomePill` | 같은 leading 변형 |
| `MissionRow` (null 문구) | `ChallengeCardMissionRow` + null 문구 분기 | 있음 + 확장 |
| `BetStrip` | `ChallengePenaltyArea("내기: …")` | 있음 |
| `outcomeConfig` | `challengeOutcomeVisualOf` / `RESULT_*_TEXT` | 있음. 단일 출처 |
| IntersectionObserver sentinel | `PaginationEffect` | 있음 |
| 히어로 안 `도전장 보내기` (outline) | `IconTextButton(style = Outlined, icon = SportsKabaddi)` | 있음 (`:core:designsystem`) · §3.1.4 |
| `FriendRecordEmptyState` | `EmptyStateCard(..., ctaIcon = SportsKabaddi)` | 있음 |
| `FriendRecordError` | `EmptyStateCard(CloudOff, Refresh)` | 있음 |
| `FriendRecordLoading` | `CircularProgressIndicator(point)` 가운데 | 홈·알림과 같다 |
| `friends.tsx` `FriendListItem` Link | `FriendListItem(onClick)` → `Route.Friends.Record` | 기존 컴포넌트에 클릭 추가 |

## 5. 계약 대조 (2026-11-16 fr-backend에 전달. 계약 반영은 backend 소관)

| # | 계약 위치 | 내용 | 분류 |
|---|---|---|---|
| ① | §1 `ongoing[]` | PENDING 방향 필드 추가. 미션 null로 추론하지 않으려는 것 | ✅ `sentByMe`로 반영 |
| ② | §1 `ongoing[].myMission` | **nullable이어야 한다.** 친구가 보낸 PENDING은 내 미션이 아직 없다. 초안은 friendMission만 nullable | ✅ 반영 |
| ③ | §1 `ongoing[].challengeDate` | 화면에서 쓰지 않는다. 진행 중 카드는 deadline만 쓴다 | 삭제 확답 (2026-11-16, 반영은 backend) |
| ④ | §2 `forfeited` | 화면에서 쓰지 않는다(보관함 카드 문법, 기권은 상세가 보여 준다) | ✅ 삭제 반영 |
| ⑤ | §1·§2 에러 700 | 700=스낵바(ADR-0002)라 첫 조회에서는 빈 화면 + 재시도 무의미. 챌린지 상세 not-found는 705(`ChallengeDetailService.kt:39`). 705 제안 | ✅ 705 반영. 단 앱은 code로 분기하지 못해 Error 화면으로 처리(§3.5) |
| — | §2 `myResult` | 4값(BOTH_LOSE 분리)이 **필수**다 | 확인 |
| — | §1 `score.*` | 4값 그대로 쓴다. 앱에서 파생하지 않는다 | 확인 |

> ✅ 표시는 2026-11-16 기준 `api-contract.md`(negotiating)에서 확인한 것이다. 계약은 아니다. 최종 필드는 confirmed된 `api-contract.md`를 본다.

## 6. ⚠️ 확인 필요 (pm-lead → 사용자)

1. ✅ **사용자 확정(2026-11-16): "양측 패배".** 아래는 당시 질의 원문이다 — **"양측 패배" vs "둘 다 패배"**: spec D3 예시는 `무 1 · 둘 다 패배 1`이다. 그런데 같은 화면의 지난 카드 pill은 앱 단일 출처 `RESULT_BOTH_LOSE_TEXT = "양측 패배"`(보관함·홈·상세 공용)다. 한 화면에 한 개념을 두 단어로 쓰지 않으려고 Lovable과 이 문서는 **"양측 패배"로 맞췄다.** 사용자가 "둘 다 패배"를 원하면 보조 줄만 바꿀지, 상수까지 바꿔 전 화면을 바꿀지 정해야 한다.
2. ~~받은 도전장 탭 → 상세~~ → **해소(2026-11-16)**: pm이 결정한 사항이다(spec D5). 받은 도전장은 맹세 화면(`Route.Challenge.Oath`)으로 간다(§3.2). 앱의 홈 수락은 다이얼로그 없이 [수락] → Oath로 바로 간다(`HomeRoute.kt:37-39`, fr-mobile 코드 확인). 초판에서 말한 `AcceptChallengeDialog`는 Lovable `index.tsx`에만 있고 앱에는 없다. 그러니 두 곳에서 같은 흐름을 따로 유지할 일도 없다. 계약 §1 `sentByMe` 설명과도 일치한다. 거절은 홈에만 있다.
3. ✅ **사용자 확정(2026-11-16, spec D8): 기록이 있는 친구에게도 `도전장 보내기`를 둔다** → §3.1.4. ~~기록이 있는 친구에게 재대결 진입점이 없다(제안, 범위 밖)~~

## 변경 이력

| 일시 | 변경 |
|------|------|
| 2026-11-16 | 초판. Lovable `friend-record.tsx` 신규 + `friends.tsx` 행 탭 진입. 계약 대조 5건 fr-backend 전달 |
| 2026-11-16 | fr-backend 질문 2건 회신(forfeited 삭제, 진행 중 카드 필드 확정. challengeDate 불필요, 인증 pill 없음). `requestedByMe`→`sentByMe`. 받은 도전장 탭 → Oath(§6-② 해소). 첫 조회 실패 UI = Error 화면 단일(705 포함, fr-mobile 제약 반영). Lovable 동기화 |
| 2026-11-16 | pm 정정 4건 반영. 빈 상태·끝낸 판 0 판별을 계약 합의안(§2 첫 페이지 [] && ongoing [])으로 통일했다. 스코어로 판별하지 않는다. 첫 조회 = §1+§2 첫 페이지 한 단위(Loading·Error 공통). 홈 수락은 다이얼로그 없이 Oath로 바로 간다(fr-mobile 코드 확인) |
| 2026-11-16 | pm 판정 반영: muted·보조 줄은 스코어 기준으로 되돌렸다(그리는 대상과 같은 출처). 빈 상태·지난 섹션 문구만 목록 기준으로 둔다. 두 축을 §3.1.1에 명시 |
| 2026-11-17 | 사용자 확정 2건 반영: §6-① "양측 패배" 닫음. §6-③ → §3.1.4 재대결 CTA 신설(히어로 안 outline, 빈 상태에서는 숨김, 끝낸 판 0 + 진행 중만 있을 때도 노출). 도식·§3.6 갱신. Lovable 동기화 |
| 2026-11-17 | 모바일 구현과 동기화(pm 승인, 동작 결정 아님): 내 승 색 `point`→`text.point`, leading 헤더 🔥 유지, 간격 12/16/20dp, 빈 상태는 Column, 다음 쪽 스피너는 `!isPageEnd` 동안 상시 표시, 스코어 tnum, 재진입 실패 처리. Lovable 스피너 동기화 |
