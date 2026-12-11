# Audit — design-system-refresh 1단계 (앱 전체 UI/UX 진단)

- **상태**: 진단 완료 (2026-12-11) — 코드·Lovable 수정 0
- **대상**: `challenge-app` 작업 트리 그대로(브랜치 `feature/UX개선#6`, HEAD `46246ee` — develop + 5단계 생성 화면). 15개 feature 모듈 + `:core:designsystem` · `:core:ui` (commonMain 305 파일)
- **방법**: `challenge-ui-design` 스킬(§2 문구 · §3 레이아웃 원칙 · §5 점검표) + `ui-ux-pro-max` `--domain ux` · `references/pro-rules.md` · `references/quick-reference.md`. 화면은 4묶음(A 로그인·스플래시·메인·홈 / B 친구·알림·랭킹 / C 생성·맹세·상세·인증 / D 마이·보관함 + 공용 컴포넌트)으로 나눠 코드만 읽었다. 수치(대비·글자 슬롯·간격·하드코딩)는 스크립트로 전수 측정
- **원칙**: 코드로 증명되는 것만 판정. 눈으로 봐야 하는 것은 §4 "실기기 확인 필요"로만 적었다
- **경로 표기**: 파일 이름은 레포 안에서 하나뿐이라 `파일.kt:줄` 로 적는다. 공용은 `DS/` = `core/designsystem/src/commonMain/kotlin/com/lwg/challenge/designsystem/`, `UI/` = `core/ui/src/commonMain/kotlin/com/lwg/challenge/ui/components/`
- **심각도**: 🔴 사용성·접근성을 분명히 깨는 위반(주 행동 터치 미달, 에러 상태 없음, 대비 미달 본문, 반말 문구) · 🟡 영향이 중간이거나 같은 역할이 갈리는 불일치 · 🟢 다듬기

---

## 요약

| | 🔴 | 🟡 | 🟢 | 계 |
|---|---|---|---|---|
| 1-A 로그인·스플래시·메인·홈 | 2 | 14 | 8 | 24 |
| 1-B 친구·알림·랭킹 | 5 | 10 | 10 | 25 |
| 1-C 만들기·맹세·상세·인증 | 5 | 11 | 8 | 24 |
| 1-D 마이·보관함 | 1 | 6 | 4 | 11 |
| 1-E 공용 컴포넌트 | 3 | 8 | 2 | 13 |
| 2-1 색 대비 판정 | 3 | 3 | 0 | 6 |
| **합계** | **19** | **52** | **32** | **103** |

- 개수 = 1장 표의 행 + §2-1 판정 6건. §2-2~2-6 은 같은 문제를 시스템 관점으로 묶은 근거라 따로 세지 않는다(중복 집계 방지).

핵심 3줄
1. **색은 다크 기본 화면에선 대체로 통과, 상태 색이 문제** — `error` 글자는 다크·라이트 모두 4.5:1 미달(3.44~3.90, 9곳 이상 본문에 씀), 라이트의 `warning`·`success`·`icon.point` 는 3:1 도 못 넘는다(2.55~2.88). 이것은 `Color.kt` 값 교체로 한 번에 풀린다.
2. **가장 많은 🔴는 터치 영역과 에러 상태** — 48dp 미달 주 행동 버튼(수락·거절 36dp ×3 화면, 뒤로가기 40dp 공용, 툴팁 16dp 공용, 캘린더 화살표 36dp 공용, 텍스트 버튼 28~44dp)과 실패 시 로딩이 끝나지 않는 화면 3곳(홈·친구 탭·친구 검색). 공용 4개를 고치면 터치 🔴 절반이 풀린다.
3. **같은 역할 사본이 많다** — 전체 화면 로딩 10벌(똑같은 코드), 상태 pill 8벌(4벌은 같은 모양), 빈 상태 5벌, 카드 그릇 인라인 ~22곳, 주 CTA 구현 3갈래, 탭 헤더는 친구 탭만 bold18. 백로그의 "nonScaledSp 로 글자 크기 무시"는 **사실이 아니다**(정의만 있고 호출 0) — 반대로 고정 높이 컴포넌트가 큰 글자에서 잘릴 위험이 있다.

---

## 1. 화면별 문제 표

### 1-A. 로그인 · 스플래시 · 메인(탭) · 홈

| 화면 | 문제 | 근거(규칙/수치/파일:줄) | 심각도 | 분류 |
|---|---|---|---|---|
| 홈 | **에러 상태 없음** — 상태가 `Loading`/`Data` 뿐. 기록·진행 중 조회가 실패하면 `combine` 이 값을 못 내 로딩이 끝나지 않는다. 재시도·당겨서 새로고침 없음 | §5 예외 상태 · `HomeUiState.kt:32-45`, `HomeRoute.kt:76-86`, `HomeViewModel.kt:36,49-56` | 🔴 | 화면 UX |
| 홈 · 받은 도전장 | 수락·거절 버튼 **36dp**, 사이 8dp — 이 화면의 주 행동 | §3-5 48dp · `ReceivedChallengeCard.kt:196,207,219` | 🔴 | 화면 UX |
| 홈 · 받은 도전장 | 거절이 확인 없이 바로 서버로 간다(되돌릴 수 없음) | quick-ref confirmation-dialogs · `HomeRoute.kt:40` → `HomeViewModel.kt:58-75` | 🟡 | 화면 UX |
| 홈 | 구획 제목 모양 둘 — 받은 도전장 `bold14` + "n건" point 색 / 나머지 `bold18` + "n개" `medium10` secondary | §5 같은 역할 같은 모양 · `ReceivedChallengesSection.kt:69-78` ↔ `HomeScreen.kt:185-195` | 🟡 | 디자인 시스템 |
| 홈 | 같은 목록 안 카드 그릇이 다르다 — 받은 도전장은 자체 Surface(패딩 12, 간격 10/12), 대기·진행은 공용 `ChallengeCardContainer`(16, 12) | `ReceivedChallengeCard.kt:65-71,81,102,108` ↔ `UI/card/ChallengeCardContainer.kt:51-57` | 🟡 | 디자인 시스템 |
| 홈 | 빈 상태 `NoChallengeSection` 이 `EmptyStateCard` 사본(값은 같음, CTA 2개 가로 배치 때문) | `NoChallengeSection.kt:45-109` ↔ `UI/EmptyStateCard.kt:57-120` | 🟡 | 디자인 시스템 |
| 홈 · 상단바 | 안 읽은 알림이 빨간 점(색)으로만 — 접근성 설명은 늘 "알림" | color-not-only · `HomeTopBar.kt:71,76-87` | 🟡 | 화면 UX |
| 홈 | 같은 행동을 다른 단어로 — 받은 도전장 "○○ 수락" / 대기 카드 "n/m명 서명"(둘 다 `SIGNED`) | §2 같은 대상 같은 글자 · `HomeUiState.kt:93,95` ↔ `:123` | 🟡 | 문구 |
| 홈 | 개수 단위 "건"/"개" 혼용 | `ReceivedChallengesSection.kt:75` ↔ `HomeScreen.kt:191` | 🟢 | 문구 |
| 홈 · 받은 도전장 | 마감 임박을 색으로만(error/warning) — 남은 시간 글자는 있음 | color-not-only · `ReceivedChallengeCard.kt:129-133,171-181` | 🟢 | 화면 UX |
| 홈 | 빈 상태에서 "챌린지 만들기"가 FAB 과 카드에 동시에 | primary-action · `HomeRoute.kt:72-74` + `NoChallengeSection.kt:101-106` | 🟢 | 화면 UX |
| 홈 | 연승 값에 이모지 "4🔥" — 상태 표시에 가까움 | §2 · `HomeUiState.kt:65` | 🟢 | 문구 |
| 메인 · 탭바 | 선택 탭이 색으로만 구분, Tab role·selected 없음, 아이콘 설명 = 라벨이라 두 번 읽힘 | color-not-only · `ChallengeBottomBar.kt:82-91,98,103` | 🟡 | 화면 UX |
| 메인 | 세션 만료 시 안내 없이 로그인으로 | `MainViewModel.kt:56-63`, `MainScreen.kt:120` | 🟡 | 화면 UX |
| 메인 | 뒤로가기 스낵바 하십시오체 "…종료됩니다." + "한번" 띄어쓰기 | §2 · `MainScreen.kt:151` | 🟡 | 문구 |
| 메인 · 탭바 | 탭 라벨 "MY" 만 영어(상단바는 "마이페이지") | §2 · `BottomNavItem.kt:35` ↔ `MyPageRoute.kt:73` | 🟡 | 문구 |
| 로그인 | 약관 문구 하십시오체 "…마음의 준비를 합니다." | §2 · `FooterAgreementText.kt:38` | 🟡 | 문구 |
| 로그인 | "이용약관"·"개인정보처리방침" 굵게 강조돼 링크처럼 보이나 누를 수 없음 — 약관을 볼 길이 없다 | §3-7 · `FooterAgreementText.kt:28-36,42-47` | 🟡 | 화면 UX |
| 로그인 | 구분선 문구 음슴체 "한 번 서명하면 무를 수 없음" | §2 · `LoginButtonSection.kt:58` | 🟡 | 문구 |
| 로그인 | 로딩 덮개 `Color.Black.copy(0.30f)` 하드코딩 — scrim 토큰 없음 | §1 토큰 · `LoginScreen.kt:73` | 🟡 | 디자인 시스템 |
| 로그인 | 제목 "영혼을 걸어라." 해라체 — 스킬 예외(선언·계약서) 밖. 브랜드 문구로 허용할지 판정 필요 | §2 · `ChallengeTitle.kt:31-34` | 🟢 | 문구 |
| 로그인 | 버튼 모서리 카카오 16 / 테스트·IconTextButton 12 | `LoginButtonSection.kt:71` ↔ `TestLoginSection.kt:61`, `DS/components/button/IconTextButton.kt:50` | 🟢 | 디자인 시스템 |
| 로그인(debug 전용) | 테스트 계정 버튼 44dp | `TestLoginSection.kt:58` | 🟢 | 화면 UX |
| 로그인 | `LoginUiState.Error` 정의만 있고 미사용(에러는 스낵바) | `LoginState.kt:22-23`, `LoginViewModel.kt:58-60` | 🟢 | 화면 UX |

### 1-B. 친구 목록 · 검색 · 전적 · 알림 · 랭킹

| 화면 | 문제 | 근거(규칙/수치/파일:줄) | 심각도 | 분류 |
|---|---|---|---|---|
| 친구 탭 | **에러 상태 없음** — 첫 조회 실패 시 스피너 영구, 재시도 없음(전적·알림·랭킹엔 있음) | §5 · `FriendsState.kt:10-27`, `FriendsViewModel.kt:35,49`, `FriendsRemoteDataSourceImpl.kt:38-50` | 🔴 | 화면 UX |
| 친구 검색 | 검색 API 실패 시 `Searching` 스피너에서 멈춤, Error 상태 없음 | `FriendsSearchViewModel.kt:55-63`, `FriendsRemoteDataSourceImpl.kt:27-34` | 🔴 | 화면 UX |
| 친구 검색 | 검색어 지우기(X) **14dp** `.clickable` | §3-5 · `FriendsSearchTopBar.kt:116-118` | 🔴 | 화면 UX |
| 친구 검색 | 요청 취소 **36dp** Box, 행 액션(요청·수락·다시 요청) **36dp**, "요청 보냄" 배지 36dp | §3-5 · `FriendSearchItem.kt:100,111,133,153,177` | 🔴 | 화면 UX |
| 친구 탭 | 받은 요청 수락·거절 **36dp**, 사이 **6dp**(<8) | §3-5, touch-spacing · `FriendRequestCard.kt:59,67,77` | 🔴 | 화면 UX |
| 친구 탭 | 수락·거절에 처리 중 잠금 없음(연타 → 중복 요청). 검색 쪽은 잠근다 | loading-buttons · `FriendsViewModel.kt:55-73`, `FriendRequestCard.kt:30-36` ↔ `FriendSearchItem.kt:47` | 🟡 | 화면 UX |
| 친구 탭 | 요청 거절이 확인·되돌리기 없이 실행(정책 판단 필요) | `FriendRequestCard.kt:70-73` → `FriendsViewModel.kt:65-73` | 🟡 | 화면 UX |
| 친구 탭 | 같은 탭에서 버튼 모양 갈림 — 빈 상태 CTA `medium14`·52dp / 데이터 상태 ActionRow `bold14`·48dp | `FriendsEmptyScreen.kt:28-35` ↔ `FriendsActionRow.kt:40-41,50-51` | 🟡 | 디자인 시스템 |
| 친구 탭 | 같은 동작 다른 이름 — "친구 추가하기"/"카카오톡으로 초대하기" ↔ "친구 추가"/"친구 초대" | §2 · `FriendsEmptyScreen.kt:31`, `EmptyStateCard.kt:52` ↔ `FriendsActionRow.kt:35,45` | 🟡 | 문구 |
| 친구 탭 | KDoc "단일 CTA" ↔ 실제 CTA 2개 | `FriendsEmptyScreen.kt:17` ↔ `:34` | 🟢 | 화면 UX |
| 친구 검색 | 상단바가 `ChallengeBaseTopBar` 를 안 쓴 사본 — 뒤로 있을 때 시작 패딩 20(공용 0), 뒤로 화살표가 다른 화면보다 20dp 안쪽 | `FriendsSearchTopBar.kt:54-58,64` ↔ `DS/components/TopBar.kt:56-57` | 🟡 | 디자인 시스템 |
| 친구 검색 | 입력칸에 보이는 라벨 없음(placeholder 만), 최소 2자 조건은 본문 힌트로만 | §3-3(검색바 관례라 낮춤) · `FriendsSearchTopBar.kt:103-109` | 🟢 | 화면 UX |
| 친구 탭·검색 | 친구 한 명 행인데 아바타·패딩이 갈림 — 48/16, 48/12, 44/12 → 행 높이 80/72/68 | `FriendListItem.kt:38,42`, `FriendRequestCard.kt:44,48`, `FriendSearchItem.kt:59,63` | 🟢 | 디자인 시스템 |
| 친구·전적·랭킹·알림 | 섹션 제목 스타일이 화면마다 — bold14 primary / bold16 primary / bold14 **secondary** / bold14 + 좌우 24 | `FriendsListSection.kt:31-32`, `ReceivedRequestsSection.kt:35`, `FriendRecordSectionHeader.kt:31-32`, `RankingSectionTitle.kt:20-21`, `NotificationDateHeader.kt:29-32` | 🟡 | 디자인 시스템 |
| 친구 전적 | 마감 임박을 색으로만(warning→error) | `FriendRecordState.kt:88-89` → `UI/card/component/ChallengeCardHeader.kt:83` | 🟢 | 화면 UX |
| 친구 전적 | 지난 챌린지 빈 상태만 한 줄 텍스트(다른 빈 상태는 카드) — 주석상 의도 | `FriendPastChallengesEmptyText.kt:15-29` | 🟢 | 화면 UX |
| 알림 | 빈 상태가 `EmptyStateCard` 아이콘 블록 손 복사(보관함 `ArchiveEmptyMonth` 와 완전 동일) | `NotificationEmptyScreen.kt:28-69` ↔ `EmptyStateCard.kt:70-99` | 🟡 | 디자인 시스템 |
| 알림 | 날짜 헤더 좌우 24 ↔ 카드 20 — 왼쪽 정렬선 어긋남 | `NotificationDateHeader.kt:29` ↔ `NotificationScreen.kt:62` | 🟢 | 화면 UX |
| 알림 | 카드 `clickable` 이 Surface 바깥 — 리플이 r16 에 안 잘리고 Role 없음(친구 목록은 `Surface(onClick)`) | `NotificationCard.kt:53-56` ↔ `FriendListItem.kt:30-31` | 🟢 | 디자인 시스템 |
| 알림·랭킹 | 보조 글자 `medium10`(10sp) — 알림 시각·명단 캡션·Top3 캡션 | readable-font-size, §3-4 · `NotificationCard.kt:93`, `LoserRankRow.kt:79`, `RankingColumn.kt:96` | 🟡 | 디자인 시스템 |
| 랭킹 | 🐷 이모지를 상태 배지로("🐷3", "🐷N연패", 1위 왕관 자리) — 화면낭독기 "돼지 얼굴" | §2 구조 아이콘 이모지 금지 · `RankingState.kt:63,70` → `LoserRankRow.kt:87-93`, `RankingColumn.kt:64-71` | 🟡 | 디자인 시스템 |
| 랭킹 | 참가자 2명(친구 1명)이어도 "아직 줄 세울 친구가 없어요" — 사실과 다름 | `RankingState.kt:46`, `RankingEmptyState.kt:26` | 🟡 | 문구 |
| 랭킹 | 부제 "패배의 왕좌 — 많이 진 놈이 대장" 해요체 아님(브랜드 톤 허용 여부 판정) | §2 · `RankingSubtitle.kt:19` | 🟢 | 문구 |
| 랭킹 | 명단 행 테두리만 `line.divider`(다른 카드는 `line.border`) | `LoserRankRow.kt:50` ↔ `FriendListItem.kt:35` | 🟢 | 디자인 시스템 |
| 랭킹·알림 | 투명도 하드코딩(0.20, 0.40, 0.10) | `LoserRankRow.kt:48`, `RankingCard.kt:70,74`, `NotificationEmptyScreen.kt:42` | 🟢 | 디자인 시스템 |

### 1-C. 챌린지 만들기 · 맹세(수락) · 상세 · 인증

만들기 5단계는 [challenge-create-steps design.md](../challenge-create-steps/design.md)(확정)와 **어긋남 0** — 진행 5칸·아이콘·하단 바·키패드(48·간격 0·liveRegion)·`내 포인트 · 남는 포인트`·마감 한 줄·문구표 모두 일치. 아래는 그 밖의 것.

| 화면 | 문제 | 근거(규칙/수치/파일:줄) | 심각도 | 분류 |
|---|---|---|---|---|
| 맹세(수락) | 부제 반말 "서명하면 수정 불가! 진짜야?"(만들기는 해요체로 바뀜) | §2 · `OathFormScreen.kt:79` ↔ `OathScreen.kt:72` | 🔴 | 문구 |
| 맹세(수락) | 미션 툴팁 반말 "…적어줘" / "…증명할 수 없어" — 만들기만 고쳐지고 수락 쪽은 옛 문구 | §2 · `OathFormScreen.kt:130-131` ↔ `MissionInputScreen.kt:66-67` | 🔴 | 문구 |
| 맹세(수락, 그룹) | 시작 안내 반말 "아직 n명이 응답하지 않았어. …시작돼"(상세의 같은 문구는 "…시작돼요.") | §2 · `OathState.kt:73` ↔ `ChallengeDetailState.kt:138` | 🔴 | 문구 |
| 상세 | `기권하기` 텍스트 버튼 터치 **44dp**(14×2+16), role 없음 | §3-5 · `ForfeitText.kt:21-30` | 🔴 | 화면 UX |
| 상세 | 사진 실패 `다시 시도` clickable Text 터치 **28dp** | §3-5 · `VerificationPhoto.kt:129-137` | 🔴 | 화면 UX |
| 상세 | 기권 다이얼로그 본문 합쇼체·해요체 혼용 "상대가 승리합니다. 되돌릴 수 없어요." | §2 · `ChallengeDetailState.kt:38` | 🟡 | 문구 |
| 상세 | 에러 제목 "계약서를 불러오지 못했어요" — 수락 화면 복사, 대상과 안 맞음 | `ChallengeDetailErrorScreen.kt:23,38` ↔ `OathErrorScreen.kt:38` | 🟡 | 문구 |
| 상세 | 서버 판돈이 없으면 "판돈 0 포인트"를 화면이 지어냄 | §3-8 숫자는 서버 값 · `ChallengeDetailState.kt:279`(`pot ?: 0L`) | 🟡 | 화면 UX |
| 만들기 1단계 | 친구 행 `Role.Checkbox` 만 있고 선택 상태 semantics 없음 — 체크 여부를 못 읽음 | `FriendPickItem.kt:49,98-103` | 🟡 | 화면 UX |
| 맹세(수락) | CTA 위 작은 회색 안내 최대 2줄 누적(medium12 secondary) | §3-4 · `OathFormScreen.kt:159-170` | 🟡 | 화면 UX |
| 맹세 ↔ 만들기 ↔ 상세 | 하단 고정 CTA 영역 모양 3가지 — `StepBottomBar`(배경 90%·선·아래 20) / `StartNowBar` 사본(아래 16) / 수락은 선·배경 없음 | `StepBottomBar.kt:25,42-49` ↔ `StartNowBar.kt:19,30-37` ↔ `OathFormScreen.kt:159-181` | 🟡 | 디자인 시스템 |
| 상세(지금 시작 시트) | `더 기다리기` 가 Material `OutlinedButton` 직접 + 52dp·r12 로컬값, 확인 버튼도 높이·모양 덮어씀 | `StartNowSheet.kt:36,130-155` | 🟡 | 디자인 시스템 |
| 인증 | 이탈 확인·카메라 권한 다이얼로그 로컬 사본, 권한 버튼 문구도 공용과 다름("설정으로 이동/닫기" ↔ "설정 열기/나중에") | `verify/…/ExitConfirmDialog.kt:13-55`, `CameraPermissionDialog.kt:13-55` ↔ `UI/ConfirmDialog.kt`, `UI/PermissionSettingsDialog.kt:45,54` | 🟡 | 디자인 시스템 |
| 맹세(수락) | 이탈 확인도 `ConfirmDialog(destructive)` 로컬 사본(인증 쪽과 거의 같은 66줄) | `oath/…/ExitConfirmDialog.kt:13-55` | 🟡 | 디자인 시스템 |
| 만들기 1단계 | 빈·실패 카드 `FriendPickPlaceholderCard` = `EmptyStateCard` 사본, 아이콘 바탕만 원(정본 r16) | `FriendPickPlaceholderCard.kt:30-94,56` ↔ `EmptyStateCard.kt:73` | 🟡 | 디자인 시스템 |
| 인증 | 촬영 안내·완료 화면 주 버튼이 하단 고정이 아니라 가운데 Column 안 | §3-2 · `VerifyCaptureScreen.kt:31-71`, `VerifyDoneScreen.kt:39-79` | 🟡 | 화면 UX |
| 상세·인증 | 비동기 중 버튼 비활성만, 진행 표시 없음(`LoadingIconButton` 미사용) | loading-buttons · `StartNowBar.kt:52`, `ChallengeDetailScreen.kt:181`, `VerifyConfirmScreen.kt:101-109` | 🟢 | 화면 UX |
| 수락·상세·만들기 | 에러 화면 2벌 완전 동일, 로딩 3벌, 재시도 버튼 Outlined ↔ Filled 갈림 | `OathErrorScreen.kt` ≡ `ChallengeDetailErrorScreen.kt`, `OathLoadingScreen.kt` ≡ `ChallengeDetailLoadingScreen.kt` ≈ `ChallengeCreateLoading.kt`; `OathErrorScreen.kt:58` ↔ `FriendPickPlaceholderCard.kt:86-91` | 🟢 | 디자인 시스템 |
| 상세 | 기권 pill 로컬 재작성(공용 pill 과 같은 그릇) | `MissionCard.kt:115-141` | 🟢 | 디자인 시스템 |
| 상세 | 대기 미션 자리표시 `text.secondary.copy(0.7f)` 임의 색 | `MissionCard.kt:92` | 🟢 | 디자인 시스템 |
| 상세 | 상대 인증 사진 contentDescription null(인증 미리보기는 있음) | `VerificationPhoto.kt:93` ↔ `CapturedPhotoImage.kt:42` | 🟢 | 화면 UX |
| 만들기 | 진행 바에 진행 semantics("5단계 중 2단계") 없음 | `WizardProgressBar.kt:29-52` | 🟢 | 화면 UX |
| 인증 | 완료 문구 "…상대에게 전달돼요" 가 그룹(N명)에도 고정 | `VerifyDoneScreen.kt:25-26` | 🟢 | 문구 |
| 만들기·인증 | "해 주세요"/"해주세요" 띄어쓰기 혼용 | `ChallengeCreateState.kt:64`, `MissionInputScreen.kt:49` ↔ `FriendPickScreen.kt:56`, `VerifyViewModel.kt:30`, `CameraPermissionDialog.kt:31` | 🟢 | 문구 |

### 1-D. 마이페이지 · 보관함

| 화면 | 문제 | 근거(규칙/수치/파일:줄) | 심각도 | 분류 |
|---|---|---|---|---|
| 마이페이지 | `회원 탈퇴` 터치 **44dp**(14×2+16) | §3-5 · `WithdrawText.kt:23,27` | 🔴 | 화면 UX |
| 마이페이지 | 탈퇴 진행 중(`enabled=false`)에도 글자색 그대로·진행 표시 없음 | disabled-state clarity · `WithdrawText.kt:22,28`, `MyPageScreen.kt:93-96` | 🟡 | 화면 UX |
| 마이페이지 | 에러 상태 없음 — `userInfo=null` 이면 빈 닉네임 카드, 재시도 없음 | §5 · `MyPageScreen.kt:51-52`, `MyPageState.kt:21` | 🟡 | 화면 UX |
| 마이페이지 | 메뉴·테마 카드 보조 문구 `medium10` secondary | §3-4 · `MyPageMenuCard.kt:80`, `ThemeSettingCard.kt:75` | 🟡 | 화면 UX |
| 마이페이지 | "과거 영혼의 맹세 열람"(명사형) ↔ "앱 화면 색을 골라요"(해요체) | §2 · `MyPageScreen.kt:67` ↔ `ThemeSettingCard.kt:74` | 🟡 | 문구 |
| 마이페이지 | 카드 간격 12 / 8 / 24 — 같은 위계인데 다름 | section-spacing · `MyPageScreen.kt:58,62,71,79,90` | 🟢 | 화면 UX |
| 마이페이지 | 같은 36dp 아이콘 타일인데 배경 `cardSub` ↔ `field` | `MyPointsCard.kt:49` ↔ `MyPageMenuCard.kt:58`, `ThemeSettingCard.kt:56` | 🟢 | 디자인 시스템 |
| 보관함 | 월 전환 중 이전 달 라벨·목록이 그대로, 로딩 표시 없음 | progressive-loading · `ArchiveState.kt:12`, `ArchiveMonthNavBar.kt:97` | 🟡 | 화면 UX |
| 보관함·랭킹·알림·친구 | 같은 `EmptyStateCard` 를 감싸는 바깥 여백이 8 / 16 / 24 | `ArchiveErrorScreen.kt:24`, `ArchiveNoArchiveEver.kt:24` ↔ `RankingErrorScreen.kt:24`, `NotificationErrorScreen.kt:24`, `FriendRecordErrorScreen.kt:27` ↔ `FriendsEmptyScreen.kt:26` | 🟡 | 디자인 시스템 |
| 보관함 | 알파 하드코딩(0.10, 0.12, 0.25) | `ArchiveMonthNavBar.kt:114,125,139`, `ArchiveEmptyMonth.kt:43` | 🟢 | 디자인 시스템 |
| 보관함 | 목록 카드 세로 패딩 6dp | `ArchiveChallengeList.kt:33` | 🟢 | 디자인 시스템 |

- 문제 없음 확인: 보관함 월 화살표(IconButton 48, 설명 있음, 비활성 표현 `ArchiveMonthNavBar.kt:57-88,108`), 홈 알림 버튼 48·FAB 56, 탭바 탭 높이 50dp, 장식 아이콘 cd=null, 하드코딩 글자 크기 0건(전 모듈), 쓰인 글자 슬롯·색 토큰 전부 실재.

### 1-E. 공용 컴포넌트 (화면 여러 곳에 퍼지는 것)

| 컴포넌트 | 문제 | 근거 | 심각도 | 분류 |
|---|---|---|---|---|
| `ChallengeTopBarBackButton` | IconButton 을 `size(40.dp)` 로 줄임 — **모든 push 화면 뒤로가기**(알림·전적·보관함·상세…) + 검색 사본 | §3-5 · `DS/components/TopBar.kt:33,108`, `FriendsSearchTopBar.kt:64` | 🔴 | 디자인 시스템 |
| `ChallengeToolTip` | 탭하는 ⓘ 아이콘 **16dp** 그대로 clickable — 미션 입력·수락 폼 | §3-5 · `DS/components/ToolTip.kt:77,176-182`; 사용 `MissionInputScreen.kt:65`, `OathFormScreen.kt:129` | 🔴 | 디자인 시스템 |
| Calendar 월 화살표 | **36dp** Box clickable, 두 버튼 간격 8 — 마감 캘린더 시트 | §3-5 · `DS/components/calendar/CalendarHeader.kt:84,110-113` | 🔴 | 디자인 시스템 |
| Calendar 날짜 칸 | 행 44 / 클릭 원 40, 선택 semantics 없음("15"만 읽힘) | `CalendarDayCell.kt:28-29,84-87` | 🟡 | 디자인 시스템 |
| Calendar 연월 제목 | 클릭 높이 40, 펼침 아이콘 cd=null·펼침 상태 미전달 | `CalendarHeader.kt:59-61,73` | 🟡 | 디자인 시스템 |
| `NormalButton` | 최소 높이 없음 — 12+20+12 = 44dp | `DS/components/button/Button.kt:33` | 🟡 | 디자인 시스템 |
| `IconTextButton` | 높이 `Modifier.height(52)` 고정(파라미터화됐지만 `heightIn` 아님) — 큰 글자 잘림 위험. 호출부가 36dp 로 낮춰 터치 🔴 를 만든다(홈·친구 3곳). 같은 패턴 `LoadingIconButton.kt:40`, `CalendarYearMonthPicker.kt:78` | `IconTextButton.kt:51,54` | 🟡 | 디자인 시스템 |
| `IconTextButton` 비활성 | 글자·아이콘 색이 enabled 무관, Filled 비활성 배경은 M3 기본값, Outlined 테두리 그대로 | `IconTextButton.kt:62-65,68,76,80,102,107` | 🟡 | 디자인 시스템 |
| `SelectedButton` 비활성 | 색·배경·테두리가 enabled 를 안 봄 | `DS/components/button/SelectedButton.kt:63-93` | 🟡 | 디자인 시스템 |
| `ChallengeTopBar` | 높이 56 고정 — 제목 28sp 줄높이라 2배 글자에서 잘림 | `TopBar.kt:30,55` | 🟡 | 디자인 시스템 |
| `ConfirmDialog` ↔ `PermissionSettingsDialog` | 백로그 항목 — §2-5 참조 | `UI/ConfirmDialog.kt:32-44` ↔ `UI/PermissionSettingsDialog.kt:47,56` | 🟡 | 디자인 시스템 |
| `ChallengeCardContainer` | clickable 이 Surface 클립 바깥 — 리플 모서리 | `UI/card/ChallengeCardContainer.kt:49-51` | 🟢 | 디자인 시스템 |
| `LoadingIconButton` | 로딩 스피너에 의미 정보 없음 | `UI/LoadingIconButton.kt:49-53` | 🟢 | 디자인 시스템 |


---

## 2. 디자인 시스템 공통 진단

### 2-1. 색 — WCAG 대비표 (`Color.kt` hex → `ChallengeColorScheme.kt:40-152` 실제 조합)

기본 테마는 **다크**(`MyPageState.kt:24` `ThemeMode.DARK`), 라이트는 마이페이지에서 고를 수 있다(`ThemeSettingCard.kt:85-92`). ✅ 통과 · 🟡 4.5 미만이나 3 이상(큰 글자만 통과) · 🔴 3 미만.

| 조합 | 다크 | 라이트 | 기준 |
|---|---|---|---|
| text.primary / background.screen | 13.29 ✅ (`white1`/`black2`) | 15.62 ✅ (`black1`/`light1`) | 4.5:1 |
| text.primary / background.card | 11.70 ✅ (`white1`/`black3`) | 17.16 ✅ (`black1`/`white2`) | 4.5:1 |
| text.primary / background.cardSub | 10.25 ✅ (`white1`/`gray4`) | 14.56 ✅ (`black1`/`light2`) | 4.5:1 |
| text.secondary / background.screen | 5.06 ✅ (`gray5`/`black2`) | 4.74 ✅ (`gray7`/`light1`) | 4.5:1 |
| text.secondary / background.card | **4.45 🟡** (`gray5`/`black3`) | 5.21 ✅ (`gray7`/`white2`) | 4.5:1 |
| text.secondary / background.cardSub | **3.90 🟡** (`gray5`/`gray4`) | **4.42 🟡** (`gray7`/`light2`) | 4.5:1 |
| text.point / background.screen | 5.18 ✅ (`orange1`/`black2`) | **3.49 🟡** (`orange2`/`light1`) | 4.5:1 |
| text.point / background.card | 4.56 ✅ (`orange1`/`black3`) | **3.83 🟡** (`orange2`/`white2`) | 4.5:1 |
| button.text / button.background | 5.98 ✅ (`black1`/`orange1`) | 5.98 ✅ | 4.5:1 |
| button.text / gradient.fireEnd (그라데이션 끝) | **4.48 🟡** (`black1`/`orange2`) | **4.48 🟡** | 4.5:1 |
| text.onPoint / point | 5.98 ✅ | 5.98 ✅ | 4.5:1 |
| button.subText / button.subBackground | 10.25 ✅ | 14.56 ✅ | 4.5:1 |
| inputField.hint / inputField.background | **3.61 🟡** (`gray5`/`gray1`) | **4.11 🟡** (`gray7`/`light3`) | 4.5:1 |
| inputField.text / inputField.background | 9.48 ✅ | 13.54 ✅ | 4.5:1 |
| **error / background.screen** | **3.90 🟡** (`red1`/`black2`) | **3.46 🟡** (`red1`/`light1`) | 4.5:1 |
| **error / background.card** | **3.44 🟡** (`red1`/`black3`) | **3.80 🟡** (`red1`/`white2`) | 4.5:1 |
| warning / background.screen | 7.15 ✅ (`yellow1`/`black2`) | **2.55 🔴** (`yellow2`/`light1`) | 4.5:1 |
| warning / background.card | 6.30 ✅ | **2.80 🔴** (`yellow2`/`white2`) | 4.5:1 |
| success / background.screen | 5.16 ✅ (`green1`/`black2`) | **2.62 🔴** (`green1`/`light1`) | 4.5:1 |
| success / background.card | 4.55 ✅ | **2.88 🔴** (`green1`/`white2`) | 4.5:1 |
| 상태 pill 글자(medium10) / accent 10% 틴트 위 — warning · success · error | 5.19 ✅ · **3.95 🟡** · **3.11 🟡** | **2.56 🔴** · **2.62 🔴** · **3.38 🟡** | 4.5:1 |
| calendar.sundayText / background.card | 4.75 ✅ (`red2`) | **3.80 🟡** (`red1`) | 4.5:1 |
| calendar.saturdayText / background.card | 5.37 ✅ | 4.78 ✅ | 4.5:1 |
| calendar.disabledText / background.card | 2.00 | 1.93 | 면제(비활성) |
| point (비텍스트: 진행 바·강조·`icon.point`) / screen | 5.18 ✅ | **2.61 🔴** (`orange1`/`light1`) | 3:1 |
| icon.secondary / background.screen | 5.06 ✅ | 4.74 ✅ | 3:1 |
| line.border / background.screen | **1.54 🔴** (`gray3`/`black2`) | **1.23 🔴** (`light4`/`light1`) | 3:1 (경계가 유일한 구분일 때) |
| line.border / background.card | **1.36 🔴** | **1.35 🔴** | 3:1 (동상) |
| background.card / background.screen | 1.14 | 1.10 | 참고(면 구분) |
| Kakao 라벨 / Kakao 노랑 (`BrandColors.kt`) | 13.75 ✅ | 같음 | 4.5:1 |

판정(요약 표 "2-1" 6건)
- 🔴 **`error` 를 본문 글자에 쓴다** — 9곳 이상(`RankingColumn.kt:97`, `LoserRankRow.kt:91`, `ExitConfirmDialog.kt:41`(×2 사본), `VerifyConfirmScreen.kt:82`, `NameStack.kt:97`, `StartNowSheet.kt:115`, `ForfeitText.kt:29`, `ChallengeCardHeader.kt:163`). 다크·라이트 모두 3.44~3.90 → 12sp 이하 글자에 미달. 값 하나(`red1`)로 풀린다.
- 🔴 **라이트의 `warning`·`success` 글자** — 2.55~2.88, 3:1 도 미달. `warning` 은 입력 카운터(`LabeledInputField.kt:81`)·하단 바 경고(`StepBottomBar.kt:75`)·상태 pill, `success` 는 `StartNowSheet.kt:103`·상태 pill(라이트 2.56/2.62). 기본 테마가 다크라 영향 범위는 라이트 사용자.
- 🔴 **라이트의 `point`/`icon.point`(비텍스트)** — `orange1`/`light1` 2.61 < 3:1. 의미 있는 아이콘 9곳(`HomeTopBar.kt:40`, `MyPointsCard.kt:56`, `MyPageMenuCard.kt:65`, `DeadlineSummaryRow.kt:35` 등)·진행 바.
- 🟡 `text.secondary` 가 `cardSub` 위(3.90 / 4.42), `card` 위 다크(4.45) — 보조 글자 대부분이 `medium10/12` 라 경계선. `inputField.hint` 3.61 / 4.11 도 함께(placeholder 는 WCAG 상 면제지만 §3-3 라벨 원칙과 함께 보면 낮음).
- 🟡 `line.border` 1.2~1.5 — 카드는 면 색 차이(1.1)도 작아 경계를 거의 이 선이 맡는다. 입력칸은 면 색(`field`)이 따로 있어 덜 급함. "카드 경계가 보이는가" 는 실기기 확인(§4).
- 🟡 라이트 `text.point`(`orange2`) 3.49 / 3.83 — 강조 글자(`MyPointsCard.kt:70`, 다이얼로그 확인 버튼 등 13곳)에 미달(3:1 은 넘음). 다크 그라데이션 끝 `button.text`/`fireEnd` 4.48 도 경계선.

### 2-2. 글꼴

- 앱 = **GmarketSans Light/Medium/Bold 3종**(`Typography.kt:14-16,79-83`). Regular·SemiBold 자산 없음 → 슬롯도 `light/medium/bold` 3계열.
- 문서·프리뷰와 불일치: PM 허브 `design-system/tokens.md`·repos.json·Lovable 은 Pretendard(스킬 §6 에 주의 문구만 추가된 상태). 같은 화면이 프리뷰와 앱에서 다른 인상 — **2단계에서 글꼴을 유지할지 결정한 뒤 문서를 코드 기준으로 고친다.**
- 글꼴을 직접 지정하는 곳 3곳: `ChallengeTitle.kt:30,33`, `FooterAgreementText.kt:28,34`(`SpanStyle(FontWeight.Bold)` — 슬롯 밖), `PointAmountPad.kt:88`(슬롯의 fontWeight 차용, 의도). 하드코딩 `fontSize`·`.sp`·`TextStyle(` 은 테마 밖 **0건**.

### 2-3. 글자 슬롯 사용 분포 (`ChallengeTheme.typography.*` 전수, 305 파일)

| 슬롯 | 사용 | | 슬롯 | 사용 |
|---|---|---|---|---|
| medium14 | 59 | | bold20 | 8 |
| medium12 | 58 | | medium20 | 7 |
| bold14 | 45 | | bold30 | 4 |
| bold16 | 25 | | bold48 | 3 |
| bold12 | 19 | | medium16 | 2 |
| **medium10** | **17** | | bold24 | 2 |
| bold18 | 16 | | light14 | 1 |
| medium24 | 8 | | light12 | 1 |

- 정의 26개 중 **사용 16개, 미사용 10개**: `light30 medium30 light24 light22 medium22 bold22 light20 light18 medium18 light16`. light 계열은 사실상 안 쓴다(2회).
- 실질 사용 크기는 **10 / 12 / 14 / 16 / 18 / 20 / 24 / 30 / 48** 9단계 — 정리 여지가 크다(2단계에서 슬롯 축소 후보).
- 🟡 **`medium10`(10sp) 17곳** — 탭 라벨·전적 라벨·알림 시각·랭킹 캡션·상태 pill·마이 보조 문구 등. 모바일 가독 최소(12sp 권장)·§3-4 에 걸린다. 위 대비표의 경계선 색과 겹치는 자리가 많다.
- 🟡 **백로그 정정 — `nonScaledSp`**: `Typography.kt:64-75` 에 확장만 정의, core·feature·composeApp **호출 0**. 슬롯은 `.sp` 라 **시스템 글자 크기를 따른다**(접근성상 맞는 동작). 백로그의 "시스템 글자 크기 무시" 는 현재 사실이 아니다. 대신 고정 높이 컴포넌트(IconTextButton 52, TopBar 56, LoadingIconButton 52, CalendarDayCell 44/40, CalendarWeekDayRow 32, YearMonthPicker 52, 검색 상단바 56·입력 40)가 큰 글자에서 잘릴 위험이 생긴다 → `heightIn(min)` 로 바꿔야 한다.
- 🟡 **탭 헤더 불일치** — §2-5 백로그 ②.

### 2-4. 간격 (padding·Spacer·spacedBy 의 dp 값 585개 전수, theme 제외)

| 값 | 24 | 20 | 16 | 8 | 12 | 4 | **6** | **2** | 32 | **10** | 64 | **14** | 28 | **5** |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 횟수 | 120 | 112 | 89 | 77 | 73 | 47 | **26** | **13** | 9 | **7** | 4 | **4** | 2 | **1** |

- 4dp 배수 밖 **51개(8.7%)**, 31개 파일에 흩어짐. 가장 많은 `6dp` 는 대부분 "라벨 ↔ 입력칸" 한 가지 용도(`LabeledInputField.kt:59,75`, `SignerList.kt:61`, `OathScreen.kt:99`, `OathFormScreen.kt:144`) — 생성 흐름은 design.md 가 6 을 명시했다. 즉 **이탈의 상당수는 실수가 아니라 "4 와 8 사이 값"이 필요하다는 신호**다.
- 🟢 판단: 지금 리듬은 사실상 4dp 그리드(12·20 다수)다. 2단계에서 간격 토큰(`spacing.xs=4 … `)을 만들지, 6 을 공식 값으로 넣을지 정하면 된다. 화면별 이탈 위치는 1장 각 표의 마지막 행 참조(A: 6dp 5·10dp 3 / B: 6dp 2·14dp 1·2dp 2 / C: 6dp 9·10dp 2·14dp 1·2dp 1 / D: 6·14 / 공용 ~43개).
- 🟢 하드코딩 색: 테마 밖 hex **0**. `Color.Transparent` 3곳(정상), `Color.Black.copy(0.30)` 1곳(scrim — 토큰 제안), 토큰에 alpha 를 덧씌운 임의 값 10여 곳(0.10·0.12·0.20·0.25·0.40·0.7).

### 2-5. 같은 역할 컴포넌트 사본 수

| 역할 | 사본 | 값 갈림 | 위치 |
|---|---|---|---|
| 전체 화면 로딩 | **10 + 변형 2** | 10개는 **완전 동일**(가운데·`point`). 검색은 위 정렬·64, 스플래시는 `onPoint` | `HomeLoadingScreen.kt:19`, `RankingLoadingScreen.kt:19`, `NotificationLoadingScreen.kt:19`, `ArchiveLoadingScreen.kt:19`, `MyPageLoadingScreen.kt:19`, `FriendRecordLoadingScreen.kt:19`, `FriendsLoadingScreen.kt:19`, `ChallengeDetailLoadingScreen.kt:22`, `OathLoadingScreen.kt:22`, `ChallengeCreateLoading.kt:42` / `FriendsSearchLoadingScreen.kt:19`, `SplashScreen.kt:38` |
| 상태 pill·배지 | **8** | Verification·Response·Outcome·ForfeitedPill 은 같은 모양(r10·8/4·아이콘 12·medium10·α0.10) = 4중 사본. StatusPillBadge(원형·12/4·bold12·테두리), HeaderChip(r6·6/2), ForfeitedTag(아이콘 10), RelationBadge(r12·36·bold14) | `UI/StatusPillBadge.kt:25`, `UI/VerificationStatusPill.kt:33`, `UI/ResponseStatusPill.kt:33`, `UI/ChallengeOutcomePill.kt:48`, `UI/card/component/ChallengeCardHeader.kt:183`, `MissionCard.kt:116`, `NameStack.kt:83`, `FriendSearchItem.kt:161` |
| 빈 상태 | **5 + 텍스트형 2** | 카드형 3(`EmptyStateCard`·`NoChallengeSection`·`FriendPickPlaceholderCard`) 값 같음, FriendPick 만 아이콘 바탕 원형. 카드 없는 형 2(알림·보관함) 서로 완전 동일. 바깥 여백 8/16/24 | `UI/EmptyStateCard.kt:44`, `NoChallengeSection.kt:38`, `FriendPickPlaceholderCard.kt:31`, `NotificationEmptyScreen.kt:28`, `ArchiveEmptyMonth.kt:24` / `FriendPastChallengesEmptyText.kt:17`, `SearchHintText` |
| 카드 그릇(r16 + `line.border` Surface) | 공용 3 + **인라인 ~19** | 모양 값 거의 같음. 안쪽 패딩 16/20/24, 눌림 처리 2방식 | 공용 `ChallengeCardContainer.kt:42`, `EmptyStateCard.kt:58`, `ContractCard.kt:61` / 인라인 `ProfileCard.kt:44`, `MyPointsCard.kt:36`, `MyPageMenuCard.kt:45`, `ThemeSettingCard.kt:40`, `ReceivedChallengeCard.kt:67`, `RankingCard.kt:37`, `NotificationCard.kt:56`, `FriendRecordScoreCard.kt:38`, `FriendSearchItem.kt:54`, `FriendListItem.kt:33`, `FriendRequestCard.kt:39`, `MissionCard.kt:60`, `OathSummaryCard.kt:62`, `ParticipationCard.kt:48`, `VsHeaderCard.kt:58`, `GroupResultCard.kt:52`, `InsufficientPointsCard.kt:41` 외 |
| 상단바 | 공용 2 + 화면 전용 3 | Home·Ranking 은 Base + bold20, Home 만 배경 α0.95. 검색은 Base 미사용 사본(시작 패딩 20) | `DS/components/TopBar.kt:41,74`, `HomeTopBar.kt:26`, `RankingTopBar.kt:18`, `FriendsSearchTopBar.kt:41` |
| 주 CTA(전체 폭 primary) | **3 갈래** | `LoadingIconButton`(아이콘·bold14·52·r12) / `NormalButton`(bold16·44·r14) / `IconTextButton`(bold16·52) | `StepBottomBar.kt:62`, `OathFormScreen.kt:172` / `StartNowBar.kt:48-56`, `VerifyCaptureScreen.kt:64-71`, `VerifyDoneScreen.kt:72-79`, `VerifyConfirmScreen.kt:101-109` / `ChallengeDetailScreen.kt:215-221` |
| 확인 다이얼로그 | 공용 2 + **로컬 사본 3** | 수락·인증 ExitConfirm(= ConfirmDialog destructive), 인증 CameraPermission(= PermissionSettingsDialog, 문구 다름) | `UI/ConfirmDialog.kt:22`, `UI/PermissionSettingsDialog.kt:17` / `oath/…/ExitConfirmDialog.kt`, `verify/…/ExitConfirmDialog.kt`, `CameraPermissionDialog.kt` |
| 에러 화면 | 2벌 완전 동일 + EmptyStateCard 사용 4 | 상세가 수락 것을 복사(제목 문구까지) | `OathErrorScreen.kt` ≡ `ChallengeDetailErrorScreen.kt` |
| 하단 고정 CTA 바 | 2 + 없음 1 | `StepBottomBar` ↔ `StartNowBar`(아래 16) ↔ 수락(바 없음) | 1-C 참조 |
| 아바타 | 기반 1 + 래퍼 3 | 모두 `ProfileImage` 재사용 — 크기·모서리는 의도된 차이 | `UI/ProfileImage.kt:29`(21곳) |

### 2-6. 백로그 UI 항목 — 현재 상태

| 항목 | 현재 상태 (2026-12-11) |
|---|---|
| ① EmptyState 사본 3개(값이 갈림) | **사본은 오히려 4개로 늘었고, 값은 대부분 맞춰졌다.** 남은 값 차이는 `FriendPickPlaceholderCard.kt:56` 원형 하나 + 감싸는 화면 여백 8/16/24. 공용에 "카드 없음"·"CTA 2개 가로" 변형을 두면 전부 합칠 수 있다. 🟡 |
| ② 탭 헤더 `bold18`/`bold20` | **남아 있다.** 홈 `HomeTopBar.kt:44`·랭킹 `RankingTopBar.kt:23`·MY `MyPageRoute.kt:74` = bold20, **친구 탭만** `FriendsRoute.kt:59` 가 `ChallengeTopBar` 기본 bold18(`TopBar.kt:79`). push 화면은 전부 bold18 → "탭 = bold20 / push = bold18" 규칙이면 친구 탭 1곳만 이탈. 🟡 |
| ③ `IconTextButton` 높이 52dp 고정 | **반만 해소.** `height: Dp = 52.dp` 파라미터가 됐지만 `Modifier.height` 고정(`IconTextButton.kt:51,54`) — 큰 글자 잘림 위험은 그대로. 게다가 호출부가 36dp 로 낮춰 터치 🔴 3건을 새로 만들었다(`ReceivedChallengeCard.kt:207,219`, `FriendRequestCard.kt:67,77`, `FriendSearchItem.kt:100,133,153`). 🟡 |
| ④ `ConfirmDialog` ↔ `PermissionSettingsDialog` 버튼 색 반대 | **그대로, 코드 주석상 의도**(`ConfirmDialog.kt:32-34`). destructive 일 때 ConfirmDialog 는 확인=`error`·취소=`point`(강조가 왼쪽), Permission 은 확인=`text.point`·취소=`text.secondary`(강조가 오른쪽). 비파괴 ConfirmDialog 는 같은 배치지만 토큰이 `point` ↔ `text.point` 로 다르다. 로컬 사본 3개가 각자 이 규칙을 복사했다. 🟡 — 규칙을 하나로 정할지 2단계 판정 |
| (spec 배경) `Typography` 가 `nonScaledSp` | **사실 아님** — 정의만, 호출 0. 글자는 시스템 크기를 따른다(§2-3). 백로그에서 이 항목을 "고정 높이 컴포넌트를 `heightIn` 으로" 로 바꿔 적을 것을 제안 |
| (spec 배경) 색 hex 31개 | 확인 — `Color.kt` 28 + `BrandColors.kt` 3. 시멘틱 토큰만 화면에서 쓰고 테마 밖 hex 0 → **값 교체 비용이 작다는 전제는 맞다** |

---

## 3. 재정비 범위 제안

### (a) 시스템 값·공용 컴포넌트 교체로 풀리는 것 — 한 번 고치면 전 화면에 퍼진다

| # | 무엇 | 푸는 문제 | 톤 결정과 관계 |
|---|---|---|---|
| a1 | `Color.kt` 상태 색 값 — `error`(양 테마), 라이트 `warning`·`success`·`point`(아이콘용)·`text.point`·`calendar.sundayText` | 대비 🔴/🟡 전부(§2-1) | **톤 결정에 포함** — 2단계 후보마다 이 표를 통과 조건으로 |
| a2 | `text.secondary` vs `cardSub`·`card`, `inputField.hint`, `line.border` 대비 | 보조 글자·경계선 🟡 | 톤 결정에 포함 |
| a3 | `ChallengeTopBarBackButton` 48dp · `ChallengeToolTip` 터치 48dp(아이콘은 16 그대로, 영역만) · Calendar 화살표 48dp · `NormalButton` 최소 48 | 공용 터치 🔴 3 + 🟡 | **무관 — 바로 가능** |
| a4 | `IconTextButton`·`LoadingIconButton`·`TopBar`·Calendar 고정 높이 → `heightIn(min)`, 최소 48 을 막는 하한 | 큰 글자 잘림, 36dp 호출부 차단 | 무관 |
| a5 | 버튼 비활성 상태(`IconTextButton`·`SelectedButton`) 토큰화 | 비활성이 안 보임 🟡 | 색 값은 톤에 따름, 구조는 무관 |
| a6 | 공용화 — `FullScreenLoading` 1개(로딩 10벌), `StatusPill` 1개(4중 사본), `EmptyStateCard` 변형(카드 없음·CTA 2개), `ConfirmDialog`/`PermissionSettingsDialog` 사용 강제(사본 3 삭제), 공용 하단 CTA 바(`StepBottomBar` 승격), 주 CTA 1종 | 사본·불일치 🟡/🟢 다수 | 무관 |
| a7 | `medium10` 사용처를 `medium12` 로 올리고 슬롯 축소(미사용 10개 정리) | 작은 글자 🟡 | 글꼴·크기 체계와 함께(2단계) |
| a8 | 탭 헤더 규칙(탭 bold20 / push bold18) — `ChallengeTopBar` 에 `isTabRoot` 같은 한 갈래 | 친구 탭 🟡 | 무관 |
| a9 | 신규 토큰 제안: `scrim`(로그인 덮개), 틴트 alpha(0.10 등) 상수, 간격 토큰(6 포함 여부) | 하드코딩 🟢 | 톤에 일부 포함 |

### (b) 화면별 수정이 필요한 것 — 시스템을 바꿔도 남는다

1. **에러 상태 추가** 🔴 — 홈, 친구 탭, 친구 검색(+ 마이페이지 🟡). 실패 시 로딩 무한 대신 `EmptyStateCard` 에러 + 재시도.
2. **36dp 행 버튼을 48 로** 🔴 — 홈 받은 도전장, 친구 요청 카드, 친구 검색 행(행 높이 재설계 필요 — 실기기로 360 폭 확인).
3. **텍스트 버튼 터치** 🔴 — `ForfeitText`, `WithdrawText`, `VerificationPhoto` 재시도, 검색 지우기 X.
4. **맹세(수락) 화면 문구 해요체** 🔴 — 부제·툴팁·그룹 시작 안내(만들기에서 이미 정한 문구로). + 로그인·메인 스낵바·기권 다이얼로그·마이 메뉴 문구 🟡.
5. 되돌릴 수 없는 거절(도전장·친구 요청)에 확인 단계 여부 — 정책 판정 🟡.
6. 인증 화면 주 버튼 하단 고정, 수락 화면 하단 바 통일 🟡.
7. 같은 대상 같은 이름: "수락/서명", "친구 추가/추가하기", "MY/마이페이지", "건/개" 🟡/🟢.
8. 접근성 semantics: 탭바(Tab·selected), 친구 선택(체크 상태), 캘린더 날짜, 진행 바 🟡/🟢.

### (c) 그대로 둘 것

- 다크 기본 + 라이트 선택 구조, 시멘틱 토큰 그룹 구조(`background.*`·`text.*`…) — 화면 778곳이 이미 이 이름을 쓴다. 바꿀 것은 **값**이지 구조가 아니다(PM 허브 `colors.md` 를 코드 구조로 다시 쓰는 쪽).
- `nonScaledSp` 를 쓰지 않는 현재 동작(글자 확대 허용) — 유지하고 고정 높이만 고친다.
- 만들기 5단계(방금 확정) · Kakao 브랜드 색(13.75:1) · `ProfileImage` 기반 아바타 · 제목 이모지(`😈` `📜` `🐷` 제목).
- 브랜드 말투(로그인 "영혼을 걸어라.", 랭킹 부제)는 **규칙 위반이 아니라 판정 대상** — 2단계 톤 결정 때 함께.

### 추천 — 2단계는 진행하되, 순서를 "기반 → 톤 → 화면" 으로

> **추천: 2단계를 진행한다. 다만 톤(팔레트·글꼴) A/B/C 보다 먼저, 톤과 무관한 공용 컴포넌트 정비(a3·a4·a6·a8)를 0단계로 앞에 둔다.**

1. **0단계 — 기반 정비(모바일, 디자인 결정 거의 불필요)**: a3 터치 48 · a4 `heightIn` · a6 공용화 · a8 탭 헤더. 🔴 공용 3건과 사본 다수가 여기서 풀리고, 이후 색을 바꿀 때 고칠 곳이 수십 군데 → 한 군데로 줄어든다. 동시에 (b)1~4(에러 상태·36dp·텍스트 버튼·수락 문구)는 톤과 무관하니 같이 처리.
2. **2단계 — 톤 결정**: 사용자가 앱 톤을 정한 뒤 `--design-system` 후보 A/B/C 를 핵심 화면 3개(홈·만들기 내기 단계·상세 추천)에 그린다. **후보의 통과 조건 = §2-1 대비표 전 행 ✅(라이트 포함)**. 글꼴(GmarketSans 유지 vs 교체)과 슬롯 축소(a7)도 이때.
3. **3단계 — 값 교체 + 문서**: `Color.kt`·`Typography.kt` 교체, (b) 나머지, PM 허브 `tokens.md`·`colors.md` 를 코드 구조로 재작성, Lovable 글꼴 맞춤.

근거: 🔴 19건 중 **톤 결정이 필요한 것은 색 대비 3건뿐**이고 나머지 16건(터치 10 — 그중 공용 컴포넌트 3 · 에러 상태 3 · 문구 3)은 지금 고칠 수 있다. 사본을 먼저 합쳐 두면 2단계 A/B/C 를 앱에 반영하는 비용도 줄어든다.

---

## 4. 실기기 확인 필요 (추측으로 판정하지 않은 것)

- **작은 터치 대상의 실제 범위**: 40dp 뒤로가기, 36dp 캘린더 화살표(8dp 간격으로 붙어 확장 영역이 겹침), 16dp 툴팁, 36dp 수락·거절(사이 8/6dp) — Compose 최소 터치 확장이 이웃과 겹칠 때 오탭이 나는지.
- **큰 글자(1.3배·2배)**: IconTextButton 두 개 나란히(`NoChallengeSection`), TopBar 제목·랭킹 "개돼지 랭킹 🐷", 탭바 라벨, 전적 4칸 bold18 수치, 받은 도전장 제목 줄, 캘린더 날짜 칸, 검색 상단바 입력(40 고정), 마이 메뉴 10sp, 랭킹 Top3 받침대 64/80 이름·캡션.
- **대비·면 구분**: 카드 경계(`line.border` 1.2~1.5)가 다크·라이트에서 보이는지, `text.secondary`+`medium10/12`, alpha 를 낮춘 색(`MissionCard.kt:92` 70%, 상한 친구 행 40%, 비활성 마감 카드 50%, 월 화살표 비활성 25%), 상단바·탭바 배경 α0.95 위로 비치는 내용, 불꽃 그라데이션 위 `onPoint` 글자(스플래시·로고), 비활성 IconTextButton(M3 기본 배경).
- **레이아웃**: 로그인 360×640 에서 로고 140·bold48 두 줄·약관까지 스크롤 없이 들어오는지(+ debug 테스트 섹션), 배경 원 500/400dp 균형, 360 폭에서 친구 요청·검색 행 닉네임 잘림, 만들기 내기 단계 키패드↔하단 바 여유·`내 포인트 · 남는 포인트` 한 줄(GmarketSans), 상세 `StartNowBar` 가 마지막 카드·`기권하기` 를 가리는지.
- **동작**: 알림·카드 리플이 모서리 밖으로 번지는지, 수락 폼 서명 중 스크롤 잠금, 보관함 느린 월 전환, 탈퇴 진행 중 재탭, 🐷 이모지 기준선·1위 wiggle 애니메이션.
- **화면낭독(TalkBack/VoiceOver)**: 탭 라벨 두 번 읽힘·선택 상태, 캘린더 날짜 선택, 테마 SelectedButton 라디오 상태, 친구 선택 체크 상태, 로딩 스피너.

---

## 변경 이력
| 일시 | 변경 |
|------|------|
| 2026-12-11 | 최초 작성 — 4묶음 화면 진단(97건, 공용 컴포넌트 포함) + 디자인 시스템 공통(대비 판정 6건 포함, 총 103건: 🔴19 🟡52 🟢32)(대비표·글꼴·슬롯 분포·간격 분포·사본 수·백로그 재확인) + 재정비 범위 제안(추천: 0단계 기반 정비 → 2단계 톤 → 3단계 값 교체). 앱 `46246ee`(`feature/UX개선#6`) 기준, 코드 수정 0 |
