# Mobile Report — challenge-detail-ux (챌린지 상세 UX 정리)

- 작성: mobile(challenge-app 레포 세션), 2026-12-14
- 기준 문서: [design.md](./design.md)(확정 2026-12-14, §7 ①~⑧ 추천안·⑨ AI 안내 노출) · [spec.md](./spec.md)(D1·D2, R1·R2)
- 브랜치: `feature/UX개선#6`, 커밋 **`16ea725`**(27 files, cb53757 위). 푸시·머지 안 함. `CLAUDE.md`·`feature/ranking` 2파일은 제외
- 진행 순서
  - design 확정 전: VM·상태 준비만
  - 확정 후: M1·M2 를 병렬로 진행하고 이어서 M3~M5
  - 묶음 구현은 서브에이전트가 했다. 이 세션이 묶음 사이마다 검토했고, 최종 회귀를 돌렸다.

## 묶음별 변경

### VM·상태 준비 (design 확정 전)
- **마감 판단**: `HeadlineDisplay.isDeadlinePassed`. 헤드라인과 같은 now·deadline 으로 한 번만 잰다(`deadline <= now`, 서버 경계와 같다).
- **히어로**: `heroPhase`(PENDING / IN_PROGRESS / AWAITING_JUDGEMENT / RESULT), `heroRemainingText`, `myProgressChip`.
- **주 버튼·숨김**: `primaryAction`(START_NOW / VERIFY / RETAKE, 마감 뒤 null), `isForfeitVisible`(= `canForfeit && !isDeadlinePassed`).
- **그룹 기권**: `isMyForfeitedInGroup`(서버 값만).

### M1 공용 부품
- DS `ChallengeBottomSheet`(신규)
  - M3 `ModalBottomSheet` 를 감쌌다. card 면, 위 모서리 20, 손잡이 36×4, 최대 높이 90%.
  - design 에 없는 `scrollable` 인자를 추가했다. 포인트 시트는 탭을 고정하고 페이지마다 스크롤해야 해서다.
- DS `ChallengePill(size = Large)`, `ChallengeTextButton(leadingIcon)`: 기본값을 줘서 기존 호출부와 호환된다.
- core:ui `ChallengeRulesSheet(isGroup, isPointBet, onDismiss)`
  - 포인트 내기는 탭 2페이지(`SecondaryTabRow` + `HorizontalPager`), 텍스트 내기는 1페이지. AI 판별 안내는 항상 보인다.
  - 문구는 `ChallengeRulesText.kt` 상수(§9-3 그대로)이고, 판정 로직 사본은 없다.
  - 진입점은 `ChallengeRulesEntryButton` 으로 3곳에서 같이 쓴다. 열림 상태는 화면 로컬 `rememberSaveable` 이다.
- 🔸 아이콘 명세가 없는 곳(2페이지 EmojiEvents / Block / Flag)은 Lovable `RulesSheet.tsx` 를 따랐다.
- 🔸 무승부 아이콘 tint 는 design 의 `text.primary` 대신 `icon.primary` 를 썼다(Icon 에는 `icon.*` 규칙).

### M2 R1 계약서 행 삭제
- ContractCard(만들기 서명·수락)와 상세 계약서에서 `거절 시`·`정산` 행을 지웠다.
- 계약서 아래에 `이기고 지는 규칙 보기` 진입점을 두었다(3곳).
- 쓸 곳이 없어진 `RejectRuleLabel`(core:ui)·`rejectRuleLabel` 은 삭제했다(design §8).

### M3 상세 A 구조
- **LazyColumn**: 블록마다 key 를 달았다.
- **블록 순서**
  - 대기: 히어로 → 계약서 → 규칙 → 참가 행
  - 진행 중: 히어로 → 계약서 → 규칙 → 내 카드 → 다른 사람 행 → 기권
  - 완료: `VsHeaderCard`(3단계 결정 유지) → [그룹] 결과 카드 → 계약서 → 규칙 → 내 카드 → 행
- **신규 component**
  - `DetailHero`(대기·진행 중)
  - `ContractFoldCard`(접힌 한 줄 요약, 기본 접힘)
  - `ParticipantRowsCard`(압축 행, 사진 있는 행만 펼칠 수 있고 한 번에 한 행)
  - `DetailPrimaryActionBar`: 공용 `ChallengeBottomCtaBar` 를 감싼다. 지금 시작·인증하기는 `LoadingIconButton`, 다시 찍기는 Outlined.
- **삭제**: `OathSummaryCard`·`ParticipationCard`·`StartNowBar`.
- **펼침 상태**: design §4-3·§10 대로 화면 `remember`(VM 아님)다. 그래서 VM 준비 단계에서 VM 에 두었던 펼침 토글과 그 테스트 5개를 지웠다.
- **하단 여백**: 기존 `onSizeChanged` 로 잰 바 높이를 LazyColumn `contentPadding.bottom` 에 더한다.

### M4 표시 규칙
- 화면은 `primaryAction`·`isForfeitVisible`·`isMyPhotoVisible` 만 본다. 그래서 **마감 뒤(now ≥ deadline)에는 하단 바(인증하기·다시 찍기)와 기권을 숨긴다**(§7-③).
- 그룹 진행 중 내 기권은 `기권했어요` Large 칩으로 보여 준다(④).
- 대기 히어로: 카운트다운 없이 `시작 전 · …` + 서명 수 + `마감 {절대 시각}`.

### M5 문구·접근성
- 기권 다이얼로그 문구: `상대가 이겨요. 되돌릴 수 없어요.`
- 사진 contentDescription: `내 인증 사진` / `{닉}의 인증 사진`
- 접힘 행·사진 행: `stateDescription`(펼침/접힘)과 `Role.Button`
- liveRegion 은 칩에만 Polite 를 걸었고, 남은 시간에는 걸지 않았다.
- 판돈이 없으면(`pot == null`) 판돈 띠를 그리지 않는다(`?: 0L` 제거).

## design 과 다르게 또는 보수적으로 판단한 곳 🔸 (design §12 판정: 1·2·5 확인, 4 이번엔 허용, 3·6 반영)
1. 그룹 대기 라벨을 `시작 전 · {n}명이 함께해요` 로 했다. `시작 전` 을 1:1·그룹 모두에 붙였다(§7-② 해석).
2. 마감 지남·판정 대기 히어로는 `남은 시간` 캡션 없이 `판정 대기 중` 만 보여 준다.
3. ✅ (design §12 ③ 반영) 규칙 진입점을 `ContractFoldCard` 와 한 item 으로 묶어 간격 16 → 4.
4. "애니메이션 줄이기"는 따로 구현하지 않았다. Android 는 시스템 애니메이션 배율을 따르지만, iOS Reduce Motion 은 반영되지 않는다.
5. 칩 아이콘(Schedule / CheckCircle / Cancel / Flag)과 히어로 마감 줄 색(`text.secondary`)은 design 에 없어서 기존 pill 규칙을 따랐다. 새 색 토큰은 0 이다.
6. ✅ (design §12 ⑥ 반영) `heading()` 을 섹션 제목에만 넣었다: ParticipantRowsCard 제목, GroupResultCard 섹션 제목, 규칙 시트 제목·절 제목(이미 들어가 있었음). 히어로 값·접힌 계약서 행은 제외했다.
7. ✅ (버그 수정, design §12-1) `REJECTED`·`EXPIRED` 가 판정 대기로 그려지던 문제를 고쳤다. 아래 "파기·만료 상세" 절 참고.
8. `isVerifyVisible`·`isMyForfeitedInGroup` 은 화면에서 쓰지 않는다. 테스트가 규칙을 고정하고 있어 남겨 두었다. 정리 여부는 결정이 필요하다.

## 테스트 (XML 기준, 영향 모듈 16개 — 0단계와 같은 집합)
| 타깃 | tests | failures+errors | skipped |
|---|---|---|---|
| Android (`testDebugUnitTest`) | **554** | 0 | 0 |
| iOS (`iosSimulatorArm64Test`) | **554** | 0 | 0 |

- 주요 모듈(Android = iOS)

  | 모듈 | tests |
  |---|---|
  | detail | 97 → **147** |
  | oath | 30 → **31** |
  | create | 71 |
  | core:ui | 13 |
  | designsystem | 11 |
- `:composeApp:compileDebugKotlinAndroid` BUILD SUCCESSFUL
- 기존 동작 테스트의 의미를 유지했다.
  - "마감이 지난 날짜로 인증·재촬영·기권 진입점을 검증하던" 테스트 5개는 마감 전 날짜로 바꿨다.
  - 이 테스트들은 새 값(`primaryAction`·`isForfeitVisible`)도 함께 확인한다.
  - 마감 경계(1분 전 / 정각)와 결과가 먼저 나온 경우는 새 테스트로 고정했다.

## 파기·만료 상세 (버그 수정, design §12-1, `/bugfix`)
- **증상**: `REJECTED`(파기)·`EXPIRED`(만료) 챌린지 상세가 "판정 대기 중" 히어로로 그려졌다. 거절자도 상세를 열 수 있고 거절 알림 탭도 상세로 와서 실제로 도달한다.
- **원인**: `heroPhase` 에 두 상태 분기가 없었다. 상세 상태 상수에 `IN_PROGRESS`·`PENDING`·`COMPLETED` 만 있었다.
- **서버 계약 대조**
  - group-challenge §0.5: 1:1 거절, 또는 그룹에서 모두 응답했는데 SIGNED < 2 이면 `REJECTED`
  - challenge-result: PENDING 인데 마감이 지나면 `EXPIRED`
  - point-bet P13: SIGNED 전원 환불
- **수정**
  - `DetailHeroPhase` 에 `CANCELLED`·`EXPIRED`·`UNKNOWN_ENDED` 를 추가했다. 기존 else → 판정 대기는 `COMPLETED` 에서만 쓰고, 그 밖의 값은 `진행되지 않은 챌린지예요` 로 보낸다.
  - 중립 히어로 `CancelledHero` 를 추가했다. 아이콘은 파기·알 수 없음 = Block, 만료 = EventBusy, 색은 `icon.secondary`.
  - 문구는 §12-1 그대로다.
  - 환불 줄 `건 n 포인트는 돌려받았어요` 는 포인트 내기이고 내가 서명했을 때만 보인다.
  - 하단 바·기권·규칙 진입점·내 카드는 숨긴다. 계약서 요약은 판돈을 생략한다. 참가 행은 대기 화면처럼 응답 칩으로 보여 준다.
- ✅ **해석 확인됨**(design §12-1)
  - 파기·만료에서 그룹인지는 전체 참가자 수로 판단한다(확인됨).
  - 알 수 없는 상태의 아이콘은 `Block` → **`Info`**(24, `icon.secondary`)로 바꿨다. detail Android 147 / iOS 147, 실패 0.
- **테스트**: detail 136 → 147. 기존 1개는 의미를 COMPLETED 로 옮겼고 11개를 새로 추가했다.
  - 1:1 파기: 신청자 시점·거절자 시점
  - 그룹 파기, 만료, 알 수 없는 상태
  - 각각 heroPhase · primaryAction == null · 기권 숨김 · 문구 · 환불 줄 · 계약서 요약을 고정했다.

## 사용자 직접 지시 (2026-12-14)
- 규칙 시트(포인트·그룹 예시) 아래의 `나누고 남는 포인트(예: 1)는 받는 사람 중 맨 앞 사람(신청자부터 초대한 순서)이 받아요.` 를 삭제했다. 상수 `RULES_POINT_GROUP_EXAMPLE_NOTE` 와 그 호출을 지웠다. design §9-3 문구 표와 차이가 생기므로 디자인에 알렸다.

## Working tree
- 이번 feature 변경: 수정 16 · 삭제 4 · 신규 7. 커밋은 하지 않았다.
- 이번 feature 와 무관한 미커밋 변경
  - ` M CLAUDE.md`: 배치 규칙 줄, 사용자 확인 대기
  - `feature/ranking` 2파일: 미배정 변경. 건드리지 않았다.

## 실기기 확인 항목
- 하단 고정 바와 LazyColumn 마지막 항목(기권 등)이 겹치지 않는지
- 마감 직후 진입: 인증하기·다시 찍기·기권이 숨고 `판정 대기 중` 이 보이는지
- 규칙 시트
  - 포인트 내기 탭·스와이프, 텍스트 내기 1페이지
  - scrim·포커스 복귀(라이트·다크)
  - 만들기·수락·상세 3곳에서 진입
- 계약서 접기·펼치기, 참가자 행 사진 펼침(한 번에 한 행), 스크롤해도 펼침이 유지되는지
- 큰 글자 1.3·1.5배에서 히어로·행 줄바꿈
- TalkBack·VoiceOver
  - 칩 변화는 읽고, 남은 시간은 읽지 않는지
  - 펼침·접힘 상태를 읽는지
  - 사진 이름을 읽는지
- 그룹 진행 중 기권 후 `기권했어요` 칩
- iOS Reduce Motion 은 반영되지 않는다(알려진 한계)

## API 계약 대비 구현 차이
없음 — API 변경 0. 마감 뒤 기권 차단은 서버 세션 몫이다(D2).

## 정리 (2026-12-14) — 커밋 `a309488`
- **삭제**: `ChallengeDetailState` 의 화면 미사용 `isMyForfeitedInGroup`·`isVerifyVisible`. grep 결과 commonMain·androidMain·iosMain·composeApp 에서 읽는 곳이 0 이었다.
- **테스트 처리**(`ChallengeDetailViewModelTest`): 대체 값은 화면이 실제로 읽는 값이다(`ChallengeDetailScreen` 에서 확인).

  | 기존 테스트 | 처리 |
  |---|---|
  | 그룹 진행 중 내 기권 → 진행 중 히어로·기권 칩 | 옮김(`heroPhase IN_PROGRESS`·`myProgressChip FORFEITED`) |
  | 그룹 진행 중 남이 기권 | 옮김(`myProgressChip NOT_VERIFIED`), 이름 변경 |
  | 1대1 내 기권은 그룹 기권 아님 | 옮김(`heroPhase RESULT`), 이름 변경 |
  | 그룹 판정 후 내 기권은 결과 | 옮김(`heroPhase RESULT`) |
  | 마감 전 인증 전 → 인증하기·기권 보임 | **중복이라 삭제**. 같은 입력의 VERIFY 테스트와 기권 진입점 테스트가 나눠 지킨다 |
  | 마감 지나면 인증하기·기권 숨김 | 옮김(`primaryAction null`·`isForfeitVisible false`) |
  | 마감 전 인증 완료 → 다시 찍기·기권 숨김 | **중복이라 삭제**. 같은 입력의 "인증하면 기권이 닫히고 다시 찍기" 테스트가 지킨다 |
  | 마감 지나면 다시 찍기도 숨김 | 옮김(`primaryAction null`) |
  | 시작 대기 지금 시작 허락 → 지금 시작 | 옮김(`primaryAction START_NOW`·`isForfeitVisible false`) |
- **뮤테이션**(확인 후 원복)
  - ① `primaryAction` 의 마감 체크를 끄면 마감 테스트 2개가 실패했다.
  - ② `myProgressChip` 의 기권 판정을 "누구든 기권"으로 바꾸면 남이 기권한 경우 테스트 1개가 실패했다.
- **랭킹**: `RankingTopBar` KDoc 이 삭제된 `[RankingSubtitle]` 을 가리켜서 "제목만 둔다"로 고쳤다.
- **테스트**: detail Android·iOS 146 → **144**(중복 2개 삭제), ranking Android·iOS **26**. 실패·skip 0.
- `CLAUDE.md` 배치 규칙은 커밋하지 않았다. 레포 규칙상 사용자가 이 세션에서 직접 승인해야 한다.
