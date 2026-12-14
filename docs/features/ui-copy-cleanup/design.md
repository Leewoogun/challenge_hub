# Design — ui-copy-cleanup 1단계 (UI 문구 전수 판정)

- **상태**: **확정** (2026-12-14 사용자 — spec K1~K3). **범위 = 챌린지 화면만**(K1): §2-A 만들기·맹세·인증 · §2-B 상세 · §2-D 중 챌린지 화면에 그려지는 `:core:ui` 공용 3건. 나머지(§2-C · §2-D 마이·보관함 · 로그인 · §3 서버 · 알림 말투)는 **백로그(K1)**. 버그 3건(§1-4 🔴)은 모바일 수정(K3)
- **이번 범위 개수**: 지우기·줄이기 **39건**(A 14 · B 22 — 그중 화면에 안 그려지는 죽은 문자열 정리 2 · core/ui 3 — `ContractCard.kt:27`·`SignerList.kt:81`·`ResponseStatusPill.kt:52`) + `BetText` 호출부 2곳(만들기·맹세 계약서 `내기` 행 `1인당` 생략)
- **기획 정본**: [spec.md](./spec.md) 원칙 C1~C5(라벨+값만 · 설명문은 실수 막을 때만 · 한 줄 = 정보 하나 · 괄호·대시·반복 금지 · 규칙은 규칙 창에만)
- **대상**: `challenge-app` `feature/UX개선#6`(읽기만) — `feature/*` 전부 + `:core:ui` · `:core:designsystem` 의 한글 문자열 **667개 전수**(상수·State 문자열·Composable 리터럴. 추출 스크립트로 모은 뒤 줄마다 그려지는 자리를 코드로 확인해 판정) + 서버(`challenge-server` main)가 내려 주는 문구 + 앱 네트워크 기본 문구
- 앱 코드·Lovable 수정 0. 앱 반영 후 Lovable 동기화는 별건.

---

## 1. 요약

### 1-1. 개수

| 범위 | 지우기 | 줄이기 | 그대로 | 해당 없음* | 계 |
|---|---|---|---|---|---|
| A 만들기 · 맹세(수락) · 인증 | 7 | 7 | 85 | 10 | 109 |
| B 챌린지 상세 | 7 | 15 | 68 | 37 | 127 |
| C 홈 · 친구 · 알림 · 랭킹 · 메인 · 로그인 · 스플래시 | 1 | 6 | 111 | 100 | 218 |
| D 마이페이지 · 보관함 · 공용(core/ui · designsystem) | 4 | 5 | 138 | 66 | 213 |
| **앱 합계** | **19** | **33** | **402** | **213** | **667** |
| 서버 문구(§3 — backend 작업) | 0 | 35 | 154 | 2 | 191 |

\* 해당 없음 = Preview 전용 데이터·픽스처(대부분) · 개발자용 예외·로그 · debug 전용 테스트 로그인. **화면에 실제로 나가는 앱 문자열은 454개, 그중 52개(11%)를 지우거나 줄인다.** 규칙 창(`ChallengeRulesText`) 52개는 확정 문구라 전부 그대로(C5 의 목적지).

### 1-2. 대표 사례

| # | 위치 | 기존 | 새 | 원칙 |
|---|---|---|---|---|
| 1 | 상세 계약서 — `ChallengeDetailState.kt:173` | `지금 판돈 · 서명한 사람 몫` | `판돈` | C1·C3 (사용자 예시) |
| 2 | 맹세 대기 안내 — `OathState.kt:73` | `아직 2명이 응답하지 않았어요. 모두 응답하거나 민수님이 시작하면 시작돼요.` | `아직 2명이 응답하지 않았어요` | C5·C2 |
| 3 | 상세 파기 히어로 — `State.kt:75·85` | `시작되지 않은 도전장 · 나 vs 민수` / `민수님이 도전장을 거절했어요` / `챌린지가 시작되지 않았어요.` | `나 vs 민수` / `민수님이 도전장을 거절했어요` | C2·C4 ("시작되지 않" 3번 반복) |
| 4 | 인증 촬영 — `VerifyCaptureScreen.kt:55` | `인증 사진은 실시간 촬영으로만 올릴 수 있어요.\n촬영한 사진을 확인한 뒤 제출을 확정해요.` | `실시간 촬영 사진만 올릴 수 있어요` | C2 |
| 5 | 서명 명단 — `SignerList.kt:81` | `지연 거절 — 이 맹세에서 빠졌어요` | `지연 거절` | C4 |
| 6 | 보관함 빈 달 — `ArchiveState.kt:56` | `화살표로 다른 달을 볼 수 있어요` | (지움) | C2 |
| 7 | 앱 네트워크 — `ApiResult.kt:50` | `네트워크 오류가 발생하였습니다. 네트워크를 확인하여 주세요.` | `인터넷 연결을 확인해 주세요` | 해요체 · C4 |

### 1-3. 판정됨 (2026-12-14 사용자 — spec K1~K3)

| # | 항목 | 추천(당시) | 다른 안 | 근거 · **판정** |
|---|---|---|---|---|
| ① | **확정 문구 변경**(이번 주에 정한 상세·만들기 문구 중 C1~C5 에 걸리는 것 — §2-B 🔸 9건: 파기·만료 히어로 아래 줄 3개·접두어, `n명이 함께해요`, 시작 조건 둘째 문장, 거절자 행 `참여하지 않아요`, 하단 바 `n명 모임 · n명 응답 대기`, 기권 다이얼로그) | **전부 새 문구로**(이번 정리가 그 결정들보다 뒤의 사용자 요청) | 확정 문구는 유지 | 사용자 요청이 "전체를 돌면서 불필요한 설명문을 걷어내라" — 같은 기준을 예외 없이. 바뀌는 곳은 design.md(challenge-detail-ux)에 폐기 표시로 남긴다 · ✅ **판정(K2): 새 문구로 9건 전부** |
| ② | 만들기·맹세 하단 `내 포인트 n · 신청하면(서명하면) n 포인트가 바로 빠져요`(C3 가운뎃점) | **그대로**(되돌릴 수 없는 차감 경고 — C2 예외) | `신청하면 n 포인트가 바로 빠져요` 로 줄이기(잔액 생략) | 차감 직전 잔액과 차감액을 함께 보는 것이 실수를 막는 정보다 · ✅ **판정(K2): 그대로** |
| ③ | 공용 에러 카드 부제 `잠시 후 다시 시도해 주세요`(`ErrorStateCard.kt:30` — 오류 화면 10곳) | **지우기**(제목 + `다시 시도` 버튼으로 충분) | 그대로 | C2·C4. 단 `EmptyStateCard.subtitle` 을 nullable 로 바꾸는 컴포넌트 변경이 따른다 · ✅ **판정(K2): 이번엔 빼고 그대로**(부제 유지 — `EmptyStateCard` 변경 없음) |
| ④ | 로그인 약관 `…에 동의하며,\n친구의 도발에 응할 마음의 준비를 합니다.` | **`…에 동의해요.`**(꾸밈 문장 삭제 + 해요체) | 브랜드 말투로 유지 | 법적 고지에 꾸밈 문장. 브랜드 판단이라 사용자 결정 · ⏸ **백로그(K1)** — 로그인은 범위 밖 |
| ⑤ | 로그인 히어로 `피할 수 없는 1:1 도전장` | **`피할 수 없는 도전장`**(그룹 3명+ 가 생겨 "1:1" 이 사실과 어긋남) | 유지 | 브랜드 문구 — 사실만 맞춘다 · ⏸ **백로그(K1)** |
| ⑥ | 서버 알림 본문 전부 합쇼체(`…서명했습니다`) — 앱 알림 목록(해요체 화면)에 그대로 | **해요체로 통일**(backend) | 유지(파일 주석 "임의로 통일하지 마라") | 알림 목록만 말투가 다르다. 확정 문구라 사용자 결정 · ⏸ **백로그(K1)** — 서버·알림은 범위 밖 |

### 1-4. 문구와 별개로 고칠 것 (사실 오류·로직) — 🔴 1~3 모바일 수정(K3)

| # | 위치 | 문제 | 제안 |
|---|---|---|---|
| 🔴 1 | `ApiResult.kt:45` · `ApiResultConverterFactory.kt:57` | HTTP 401 외 실패(404·500)면 **영문 `Internal Server Error`·`Not Found` 가 스낵바에 그대로** 뜬다(`response.status.description`) | 앱 대체 문구 `잠시 후 다시 시도해 주세요`. 문자열이 아니라 로직 — 우선순위 높음 |
| 🔴 2 | `verify/VerifyConfirmScreen.kt:52` `제출을 확정하면 사진을 바꿀 수 없어요.` | 사실과 다름 — 상세에서 다시 찍기로 바꿀 수 있다(`isReplace`) | 지움(§2-A) |
| 🔴 3 | `detail/…/ChallengeDetailState.kt:59` 둘째 문장 `기다리지 않고 지금 시작할 수도 있어요.` | `canStartNow` 가 false 여도 신청자에게 늘 보인다 — 버튼이 없을 때 사실과 다름 | 지움(§2-B) |
| 4 | `HeadlineDisplay.kt:13` `남은 시간: ` · `State.kt:21` `의 미션` | 화면에 안 그려지는 죽은 문자열 | 코드 정리 |

### 1-5. 레이아웃이 바뀌는 곳 (줄이 통째로 빠짐 ⚠️) — 컴포넌트 변경 동반

> K1·K2 반영: 오류 화면 10곳(③ 그대로)·알림·보관함·마이·로그인 행은 이번 범위 밖(⏸).

| 화면 | 빠지는 줄 | 따라오는 변경 |
|---|---|---|
| ~~오류 화면 10곳(공용 에러 카드)~~ | ~~부제~~ | ⏸ K2-③ 그대로 — 변경 없음 |
| 만들기 미션·마감 단계 | `StepHeader` 부제 | `subtitle = null`(이미 nullable) |
| 마감 캘린더 시트 | 시트 부제 | 시트 부제 슬롯 비움 |
| 맹세 포인트 부족 카드 | 보조 줄 2개(위·아래) | — |
| 인증 확인 · 인증 완료(첫 제출) | 제목 아래 줄 | `text` nullable + if |
| 상세 파기·만료 히어로 | 아래 줄 | — |
| 상세 거절자 행 | 둘째 줄(최소 높이 56 유지) | — |
| 상세 대기 하단 바 | 버튼 위 안내 줄 | 바가 낮아짐(본문 여백은 측정값) |
| ⏸ 백로그(K1) · 알림 빈 상태 | 부제 | Plain 빈 상태 = 아이콘 + 제목 |
| ⏸ 백로그(K1) · 보관함 빈 달 | 부제 | `emptyMonthSubtitle` nullable · 테스트 1건 |
| ⏸ 백로그(K1) · 마이 테마 카드 · 보관함 메뉴 카드 | 보조 줄 | `MyPageMenuCard.description` nullable |
| ⏸ 백로그(K1) · 로그인 약관 | 2줄 → 1줄 | — |

---

## 2. 앱 화면별 표

판정: **지우기** / **줄이기** / **그대로**. 🔸 = 확정 문구 변경(§1-3 ①). "그대로" 는 화면마다 끝에 파일:줄로 묶었다. 경로는 모듈부터 줄여 썼다.

### A. 만들기 · 맹세(수락) · 인증 (109 — 지우기 7 · 줄이기 7 · 그대로 85 · 해당 없음 10: Preview 값)

#### 만들기 — 친구 고르기
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| create/FriendPickScreen.kt:51 | `함께할 친구를 골라 주세요 · 최대 ${MAX}명` | 줄이기 | `최대 ${MAX}명까지 골라요` | C3 — 앞부분은 제목과 같은 말 | |
| create/ChallengeCreateState.kt:253 | `최대 ${MAX}명까지 함께할 수 있어요 (나 포함 ${MAX+1}명)` | 줄이기 | `더 고를 수 없어요` | C4 괄호 — 상한은 부제가 이미 말한다 | |
- 그대로 8: ChallengeCreateState.kt:61·62·63 · FriendPickScreen.kt:50·59·65·66·68

#### 만들기 — 미션
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| create/MissionInputScreen.kt:52 | `마감까지 꼭 해낼 미션 하나를 적어 주세요` | 지우기 | — | C2 — 제목 `무엇을 해낼까요? ✍️` 를 풀어 쓴 문장 | ⚠️ 부제 줄 없음(`StepHeader subtitle = null`) |
- 그대로 6: MissionInputScreen.kt:51·58·61·69·70·78 (툴팁 2줄은 인증 불가 미션 실수를 막는 안내)

#### 만들기 — 내기(포인트)
- 그대로 15: ChallengeCreateState.kt:106(×2)·258·259 · BetInputScreen.kt:162·197·200·209·275·318·323·329·343 · PointKeypadPanel.kt:130·139 (확정 문구 · 라벨+값)

#### 만들기 — 마감
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| create/DeadlineInputScreen.kt:47 | `고른 날 자정까지가 챌린지 기간이에요` | 지우기 | — | C2 — 카드 라벨·마감 한 줄이 같은 정보 | ⚠️ 부제 줄 없음 |
| create/DeadlineCalendarSheet.kt:65 | `오늘부터 3개월 뒤까지 고를 수 있어요` | 지우기 | — | C2 — 못 고르는 날은 달력에서 이미 비활성 | ⚠️ 시트 제목 아래 줄 없음 |
- 그대로 7: DeadlineInputScreen.kt:46·67 · DeadlineCalendarSheet.kt:57 · DeadlineSummaryRow.kt:38 · ChallengeCreateState.kt:264·265·266

#### 만들기 — 계약서(서명)
- 그대로 8: ChallengeCreateViewModel.kt:343·344(`내 포인트 n · 신청하면 n 포인트가 바로 빠져요` — 확정 문구·되돌릴 수 없는 차감 경고, 🔸 C3 저촉 — 바꾸려면 확정 문구 변경) · OathScreen.kt:80·81(되돌릴 수 없는 경고)·106·122 · ChallengeCreateState.kt:179(×2)

#### 맹세(수락)
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| oath/OathState.kt:73 | `아직 ${n}명이 응답하지 않았어요. 모두 응답하거나 ${닉}님이 시작하면 시작돼요.` | 줄이기 | `아직 ${n}명이 응답하지 않았어요` | C5 — 뒷문장은 시작 규칙(규칙 창) · C2 | 하단 안내 2줄 → 1줄 |
| oath/OathRoute.kt:109 | `맹세를 마치지 않고 나가면 입력한 미션과 서명이 저장되지 않아요.` | 줄이기 | `입력한 미션과 서명이 저장되지 않아요.` | C4 — 제목 `작성 중인 내용이 사라져요` 와 앞부분 중복 | |
| oath/InsufficientPointsCard.kt:75 | `이 맹세엔 ${n} 포인트가 필요해요` | 지우기 | — | C4 — 바로 아래 `필요한 포인트 n` 행과 같음 | ⚠️ 카드 제목 아래 보조 줄 없음 |
| oath/InsufficientPointsCard.kt:98 | `포인트는 챌린지에서 이겨야 늘어나요` | 지우기 | — | C5 — 포인트 규칙 설명, 다음 행동 없음 | ⚠️ 카드 맨 아래 줄·간격 12 없음 |
- 그대로 22: OathRoute.kt:78·108·110·113 · OathViewModel.kt:32 · InsufficientPointsCard.kt:67·91·92 · OathState.kt:43·57(×2)·61·95(차감 경고 — 확정 문구) · OathErrorScreen.kt:20 · OathFormScreen.kt:81·89(경고)·132·135·142·143·151·173

#### 인증
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| verify/VerifyCaptureScreen.kt:55 | `인증 사진은 실시간 촬영으로만 올릴 수 있어요.\n촬영한 사진을 확인한 뒤 제출을 확정해요.` | 줄이기 | `실시간 촬영 사진만 올릴 수 있어요` | C2 — 둘째 줄은 진행 순서 풀어 쓰기 | 2줄 → 1줄 |
| verify/VerifyConfirmScreen.kt:52 | `제출을 확정하면 사진을 바꿀 수 없어요.` | 지우기 · 🔴 사실 오류 | — | 실제로는 상세에서 다시 찍기로 바꿀 수 있다(`isReplace`, 완료 화면 `사진이 교체됐어요`). 경고가 아니라 틀린 안내 | ⚠️ 제목 아래 줄·간격 8 없음 |
| verify/VerifyRoute.kt:126 | `인증 사진은 실시간 촬영으로만 올릴 수 있어요. 설정에서 카메라 권한을 허용해 주세요.` | 줄이기 | `설정에서 카메라 권한을 허용해 주세요.` | C2 — 앞문장은 촬영 화면 반복 | |
| verify/VerifyDoneScreen.kt:24 | `오늘의 미션 인증이 상대에게 전달돼요.` | 지우기 | — | C2 — 제목 `인증이 완료됐어요 🔥` 풀어 쓰기 | ⚠️ 첫 제출 완료 화면 제목 아래 줄 없음 |
| verify/VerifyDoneScreen.kt:25 | `사진이 교체됐어요. 상대는 최신 사진을 보게 돼요.` | 줄이기 | `사진을 바꿨어요` | C2·C4 | |
| verify/VerifyViewModel.kt:30 | `사진을 가져오지 못했어요. 다시 촬영해주세요` | 그대로(띄어쓰기만 `촬영해 주세요`) | | 에러 원인 + 다음 행동 | |
- 그대로 16: VerifyRoute.kt:90·125·132·133·134·137 · VerifyViewModel.kt:29 · CapturedPhotoImage.kt:42·48 · VerifyState.kt:26(×2) · VerifyCaptureScreen.kt:47·64 · VerifyConfirmScreen.kt:44·91 · VerifyDoneScreen.kt:55·72

### B. 챌린지 상세 (127 — 지우기 7 · 줄이기 15 · 그대로 68 · 해당 없음 37: Preview)

경로 `detail/…/` = `feature/challenge/detail/src/commonMain/kotlin/com/lwg/challenge/feature/challenge/detail/`. 🔸 = challenge-detail-ux 에서 정한 확정 문구를 바꾸는 것(§1 판정 요청 ①).

#### 히어로 (대기 · 진행 · 파기·만료)
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| detail/contract/ChallengeDetailState.kt:59 | `모두 응답하면 시작돼요. 기다리지 않고 지금 시작할 수도 있어요.` | 줄이기 🔸 | `모두 응답하면 시작돼요.` | C2·C4 — 둘째 문장은 하단 `지금 n명으로 시작` 버튼과 같은 말. 🔴 `canStartNow` 가 false 일 때도 신청자에게 늘 보여 **사실과 달라진다** | |
| detail/contract/ChallengeDetailState.kt:75(·77 별칭) | `시작되지 않은 도전장 · ` | 줄이기 🔸 | (접두어 삭제 → `나 vs {닉}` / `{n}명`) | C3·C4 — 큰 줄·아래 줄과 "시작되지 않" 이 한 카드에 3번 | |
| detail/contract/ChallengeDetailState.kt:85 | `챌린지가 시작되지 않았어요.` | 지우기 🔸 | — | C2 — 큰 줄 `{닉}님이 도전장을 거절했어요` 와 같은 뜻 | ⚠️ 1:1 파기 히어로 한 줄 없음 |
| detail/contract/ChallengeDetailState.kt:89 | `서명한 사람이 2명보다 적어 시작되지 않았어요.` | 지우기 🔸 | — | C5 — 최소 인원 규칙 설명. 참가 현황 칩이 이유를 보여 준다 | ⚠️ 그룹 파기 히어로 한 줄 없음 |
| detail/contract/ChallengeDetailState.kt:93 | `마감까지 모두 응답하지 않았어요.` | 지우기 🔸 | — | C2 — 큰 줄과 같은 내용, 누가 안 했는지는 `대기` 칩 | ⚠️ 만료 히어로 한 줄 없음 |
| detail/contract/ChallengeDetailState.kt:209 | `${n}명이 함께해요` | 줄이기 🔸 | `${n}명` | C1 — 대기 중엔 응답 안 한 사람까지 세서 "함께해요" 가 사실보다 많이 말한다. 파기·만료 `{n}명`(:205)과 통일 | |
| detail/contract/HeadlineDisplay.kt:13 | `남은 시간: ` | 지우기(코드 정리) | — | 화면에 안 그려진다(진행 히어로는 `remainingText` + 라벨 따로) — 상수·조립(:67) 정리 | |
- 그대로 23: DetailHero.kt:42·44·246·248·250·252·254 · ChallengeDetailState.kt:17·79·81·83·87·91·95·97·205(×2)·209(나 vs)·210(`시작 전 · $who`)·213·245(환불 줄)·271 · HeadlineDisplay.kt:15

#### 계약서 접기
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| **detail/contract/ChallengeDetailState.kt:173** | **`지금 판돈 · 서명한 사람 몫`** | 줄이기 | **`판돈`** | **C1·C3 — 사용자 예시 그대로.** `potLabelText` 분기 삭제. 같은 파일 :168 접힌 요약의 `지금 판돈` 도 `판돈` 으로(슬라이스 밖 — 같은 원칙) | |
- 그대로 9: ContractFoldCard.kt:48·50·52·73·172·186 · ChallengeDetailState.kt:164·173(판돈)·175

#### 내 미션 · 참가자 행 · 인증 사진
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| detail/contract/ChallengeDetailState.kt:21 | `의 미션` | 지우기(코드 정리) | — | 쓰이지 않는 분기(`missionLabelOf` 는 `me` 로만) | |
| detail/contract/ChallengeDetailState.kt:57 | `인증이 인정되지 않았어요: ` | 줄이기 | `반려 이유: ` | C1·C4 — 칩 `인증이 반려됐어요`·pill 과 같은 말 → 라벨 + 값(뒤는 서버 `aiReason`) | |
| detail/contract/ChallengeDetailState.kt:65 | `참여하지 않아요` | 지우기 🔸 | — | C4 — 거절자 행은 취소선 이름 + `거절` pill 로 이미 두 번 말한다 | ⚠️ 거절자 행 둘째 줄 없음(최소 높이 56 유지) |
- 그대로 18: MissionCard.kt:33 · NameStack.kt:27 · ChallengeDetailState.kt:19·63·67·69·71·73·193·426 · VerificationPhoto.kt:35·36·37·38·39·132 — 🔸 비고: `:193` 행 카드 `n/m명 서명` 은 대기 히어로 `n/m 명 서명` 과 같은 값이 두 번 → 대기 단계에선 행 카드 count 숨김 검토

#### 하단 바 · 지금 시작 시트
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| detail/component/StartNowSheet.kt:31 | `시작하면 되돌릴 수 없어요.` | 줄이기 | `되돌릴 수 없어요.` | C4 — 제목 `지금 시작하면` 과 반복. 경고는 남김 | |
| detail/component/StartNowSheet.kt:32 | `응답하지 않아 거절로 처리돼요` | 줄이기 | `거절로 처리돼요` | C4 — 이유 절 군더더기, 결과는 경고라 남김 | |
| detail/contract/ChallengeDetailState.kt:278 | `${n}명 모임 · ${m}명 응답 대기` | 지우기 🔸 | — | C3 — 히어로 `n/m 명 서명`·버튼 `지금 n명으로 시작`·시트 명단과 같은 정보 | ⚠️ 하단 바 안내 줄 없음(바가 낮아짐 — 본문 여백은 측정값이라 자동) |
- 그대로 8: DetailPrimaryActionBar.kt:22·24 · StartNowSheet.kt:30·33 · ChallengeDetailEffect.kt:32·33·34 · ChallengeDetailState.kt:280

#### 기권
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| detail/contract/ChallengeDetailState.kt:43 | `기권하면 이 챌린지는 바로 끝나고, 상대가 이겨요. 되돌릴 수 없어요.` | 줄이기 🔸 | `상대가 바로 이겨요. 되돌릴 수 없어요.` | C4 — 제목 `정말 기권하시겠어요?` 와 "기권하면" 반복. 경고는 남김 | |
| detail/contract/ChallengeDetailState.kt:46 | ` 걸었던 포인트는 돌려받지 못해요.` | 줄이기 | ` 건 포인트는 돌려받지 못해요.` | 환불 줄 `건 n 포인트는…` 과 표현 맞춤(경고 유지) | |
| detail/contract/ChallengeDetailState.kt:307 | `기권하면 나는 바로 패배로 확정되고, 나머지 ${n}명은 계속 진행해요. 되돌릴 수 없어요.` | 줄이기 | `바로 패배로 끝나요. 되돌릴 수 없어요.` | C4·C5 — "나머지는 계속" 은 규칙 창에 있는 기권 규칙 | |
- 그대로 5: ChallengeDetailState.kt:40·48·50·52·54

#### 결과 (VS 헤더 · 그룹 결과 카드)
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| detail/contract/ChallengeDetailState.kt:61 | `이긴 사람이 없어 내기를 주고받지 않아요` | 줄이기 | `내기는 주고받지 않아요` | C4 — 이유는 제목·히어로가 이미 말함 | |
| detail/contract/ChallengeDetailState.kt:495 | `받을 사람이 없어 판돈 ${pot}가 사라졌어요` | 줄이기 | `판돈 ${pot}가 사라졌어요` | C4 — 제목 `전원 패배` 와 겹침 | |
| detail/contract/ChallengeDetailState.kt:628 | `모두 인증 — 무승부` | 줄이기 | `무승부` | C4 대시 | |
| detail/contract/ChallengeDetailState.kt:630 | `모두 인증 못 함 — 전원 패배` | 줄이기 | `전원 패배` | C4 대시 | |
| detail/contract/ChallengeDetailState.kt:632 | `기권으로 패배` | 줄이기 | `기권한 사람` | C4 — 이름마다 `기권` 태그, `이긴 사람`·`진 사람` 과 같은 형식 | |
- 그대로 5: VsHeaderCard.kt:123 · ChallengeDetailState.kt:491·493·610·611

> ⏸ **백로그(K1) — 이 절 전체는 이번 범위 밖**(챌린지 화면만).

### C. 홈·친구·알림·랭킹·메인·로그인·스플래시 (218 — 지우기 1 · 줄이기 6 · 그대로 111 · 해당 없음 100: 프리뷰 픽스처 96 · 로그 1 · debug 전용 테스트 로그인 3)

#### 친구 목록
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| friends/list/FriendsViewModel.kt:27 | `사용자 정보를 불러오는 중이에요. 잠시 후 다시 시도해주세요.` | 줄이기 | `잠시 후 다시 시도해 주세요` | C2 — 앞 문장은 사용자가 할 일이 없는 내부 상태 | |
- 그대로 14: FriendsRoute.kt:62 · FriendsViewModel.kt:28 · FriendRequestCard.kt:61·71 · FriendsActionRow.kt:35·45 · FriendsListSection.kt:30 · ReceivedRequestsSection.kt:34·39 · FriendsEmptyScreen.kt:31·32·34·35 · FriendsErrorScreen.kt:16

#### 친구 전적
- 그대로 27: FriendRecordRoute.kt:69 · FriendOngoingChallengeCard.kt:50·54·57·61·63 · FriendPastChallengeCard.kt:38·44·49 · FriendPastChallengesEmptyText.kt:25 · FriendRecordScoreBoard.kt:57·86 · FriendRecordState.kt:34·61·66·69·76·77·78·79·102·108 · FriendRecordEmptyScreen.kt:39·42 · FriendRecordErrorScreen.kt:16 · FriendRecordScreen.kt:66·89 (`내기: …` 라벨+값, `수락하면 정해져요` 빈 미션 자리 표시)

#### 친구 검색
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| friends/search/FriendsSearchEmptyScreen.kt:14 | `검색 결과가 없어요. 닉네임을 더 정확히 입력해보세요.` | 줄이기 | `일치하는 닉네임이 없어요` | C2 — 두 문장을 하나로, 다음 행동은 "일치하는" 에 담는다 | |
- 그대로 10: FriendSearchItem.kt:93·108·118·126·138·144 · FriendsSearchTopBar.kt:87·104 · FriendsSearchErrorScreen.kt:18 · FriendsSearchIdleScreen.kt:14

#### 홈
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| home/contract/HomeUiState.kt:120 | `${challenger}의 도전장 · ${total}명` | 줄이기 | `${challenger}의 도전장` | C3 — 인원은 바로 아래 `n/m명 서명` 에 또 나온다. 1:1 이면 `· 2명` 은 정보 0 | |
| home/contract/HomeUiState.kt:128 | `${nickname}의 응답을 기다리는 중` | 줄이기 | `${nickname} 응답 대기` | 상태 풀어 쓰기 → 받은 도전장의 `… 대기` 와 같은 모양 | |
| home/contract/HomeUiState.kt:103 | `${n}명 수락 · ${m}명 대기` | 그대로 | | 짧은 집계 한 쌍(아바타 점과 짝) | |
| home/contract/HomeUiState.kt:132 | `$base · ${r}명 거절` | 그대로 | | 거절 수가 시작 판단에 필요 | |
- 그대로 33: HomeScreen.kt:117·143·159·160·162·163·175·201 · HomeFab.kt:29 · HomeTopBar.kt:43·71 · ReceivedChallengeCard.kt:85·107·151·199·211 · ReceivedChallengesSection.kt:70·75 · StatsBar.kt:57·59·61·63 · WaitingChallengeCard.kt:47·49·63 · HomeUiState.kt:89·101(×2)·103·117·131·132 · HomeErrorScreen.kt:16

#### 로그인
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| login/FooterAgreementText.kt:38 | `에 동의하며,\n친구의 도발에 응할 마음의 준비를 합니다.` | 줄이기 · 🔸 확인 | `에 동의해요.` | C4 — 법적 고지에 꾸밈 문장 + 하십시오체. 브랜드 말투로 둘지 사용자 확인 | ⚠️ 약관 고지 2줄 → 1줄 |
| login/ChallengeSection.kt:64 | `피할 수 없는 1:1 도전장` | 그대로 · 🔸 확인 | | 브랜드 히어로. 단 그룹(3명+)이 생겨 "1:1" 이 사실과 어긋남 — 사용자 판단 | |
| login/LoginButtonSection.kt:58 | `한 번 서명하면 무를 수 없음` | 그대로 | | 브랜드 태그라인(구분선) | |
- 그대로 9: ChallengeSection.kt:57·64 · ChallengeTitle.kt:31·34 · FooterAgreementText.kt:26·29·35 · LoginButtonSection.kt:58·63

#### 메인
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| main/MainScreen.kt:151 | `뒤로 버튼을 한번 더 누르면 종료됩니다.` | 줄이기 | `한 번 더 누르면 종료돼요` | 해요체 · 짧게(스낵바) | |
- 그대로 3: BottomNavItem.kt:20·25·30

#### 알림
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| notification/NotificationEmptyScreen.kt:25 | `챌린지가 오가면 여기에 쌓여요` | 지우기 | — | C2 — 상태 풀어 쓰기, 다음 행동 없음. 제목 `아직 알림이 없어요` 로 충분 | ⚠️ Plain 빈 상태가 아이콘 + 제목만 |
- 그대로 3: NotificationRoute.kt:67 · NotificationEmptyScreen.kt:24 · NotificationErrorScreen.kt:16

#### 랭킹 · 스플래시
- 그대로 랭킹 11: RankingEmptyState.kt:28·29·32 · RankingSectionTitle.kt:19 · RankingTopBar.kt:23 · RankingState.kt:10·11·58·63·65 · RankingErrorScreen.kt:17 (`n패 · 패배율 n%` 숫자 지표 2개 — 정렬 기준이라 유지) · 스플래시 1: SplashScreen.kt:33

### D. 마이페이지 · 보관함 · 공용(core/ui · designsystem) (213 — 지우기 4 · 줄이기 5 · 그대로 138 · 해당 없음 66: Preview 64 · 개발자 예외 2)

#### designsystem (캘린더 · 툴팁 · 상단바 · 로딩)
- 그대로 16: Calendar.kt:127·132·133·139(×2)·141·146·147 · LoadingScreen.kt:61 · ToolTip.kt:61·62 · TopBar.kt:128 · LoadingIconButton.kt:53 · CalendarHeader.kt:67(×2) · CalendarYearMonthPicker.kt:50 (제목·접근성·월 표기)

#### core/ui 규칙 창(`ChallengeRulesText`) — C5 의 목적지
- 그대로 52(확정 문구)

#### core/ui 계약서 카드 · 서명 명단 — ✅ **이번 범위**(만들기·맹세·상세에 그려진다)
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| core/ui/ContractCard.kt:27 | `(수락 시 기재)` | 줄이기 | `수락하면 정해져요` | C4 괄호 — `SignerList.kt:36` 과 같은 글자로 | |
| core/ui/SignerList.kt:81 | `{이름} 거절 — 이 맹세에서 빠졌어요` | 줄이기 | `{이름} 거절` | C4 대시 + 같은 말 반복 | |
- 그대로 13: ContractCard.kt:44·45·46·68·95·98·116 · SignerList.kt:34·35·36·37·56·126

#### core/ui 상태 알약 · 내기 표기 · 카드 — ✅ `ResponseStatusPill.kt:52`·`BetText` 호출부(만들기·맹세)만 이번 범위
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| core/ui/ResponseStatusPill.kt:52 | `신청 · 서명` | 줄이기 | ~~`서명 완료`~~ → **`신청자`**(2026-12-14 구현 후 확인) | C3 — 정보 하나로. 🔴 처음 근거("왕관이 신청자를 구분")는 틀렸다: 이 칩은 상세 미션 카드(대기)에만 쓰이고 그 자리엔 왕관이 없다(왕관은 계약서 서명 명단에만). `서명 완료` 로 바꾸면 신청자가 다른 서명자와 구분되지 않는다. 신청자는 언제나 이미 서명했으므로 역할 한 단어 `신청자`(색·아이콘은 서명 완료와 같은 `success`·`CheckCircle`)로 둘 다 전한다 | |
| core/ui/BetText.kt:23 | `1인당 ${n} 포인트` | 그대로 · 🔸 호출부 | | 상세는 판돈과 같이 나와 구분 필요. **만들기·맹세 계약서 `내기` 행은 판돈 없이 혼자 → 그 두 호출부만 `n 포인트` 로**(C1) | |
- 그대로 20: ResponseStatusPill.kt:52(서명 완료)·57·62 · VerificationStatusPill.kt:50·55·60(띄어쓰기 `대기 중`·`인증 완료` 정리 여지) · ChallengeOutcomePill.kt:21·24·27·30·33 · BetText.kt:16 · ChallengePenaltyArea.kt:71 · ChallengeCard.kt:52 · ChallengeCardHeader.kt:126 · ChallengeCardMissionRow.kt:72·83 · ChallengeCardOthersRow.kt:74·84

#### core/ui 에러 카드 · 다이얼로그 · 서명
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| core/ui/ErrorStateCard.kt:30 | `잠시 후 다시 시도해 주세요` | ~~지우기~~ → **그대로(K2-③)** | — | C2·C4 — 제목(`…불러오지 못했어요`)과 버튼(`다시 시도`)이 같은 말. **오류 화면 10곳 전부**에 영향 | ⚠️ 모든 오류 카드에서 부제 줄 없음(`EmptyStateCard.subtitle` nullable 로) |
- 그대로 8: ErrorStateCard.kt:33 · ConfirmDialog.kt:29 · PermissionSettingsDialog.kt:45·54 · PlaceholderScreen.kt:22 · SignatureField.kt:34·92 · SignatureSlot.kt:36

#### 보관함 — ⏸ 백로그(K1)
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| archive/ArchiveState.kt:56 | `화살표로 다른 달을 볼 수 있어요` | 지우기 | — | C2 — 보이는 조작법을 문장으로 | ⚠️ 빈 달 카드 부제 없음(`emptyMonthSubtitle` nullable · 테스트 `ArchiveViewModelTest:433` 함께) |
- 그대로 11: ArchiveRoute.kt:60 · ArchiveMonthNavBar.kt:59·86 · ArchiveNoArchiveEver.kt:28·29·31 · ArchiveState.kt:38·41·45·54 · ArchiveErrorScreen.kt:16

#### 마이페이지 — ⏸ 백로그(K1)
| 파일:줄 | 기존 | 판정 | 새 문구 | 근거 | 레이아웃 |
|---|---|---|---|---|---|
| mypage/MyPageRoute.kt:26 | `지난 챌린지의 계약서와 결과는 상대방의 기록이라 남아요 — 상대 화면에서 나는 '탈퇴한 사용자' 로 보여요.` | 줄이기 | `지난 챌린지 기록은 상대 화면에 '탈퇴한 사용자'로 남아요.` | C4 대시 · 되돌릴 수 없는 행동 정보라 내용은 남긴다 | |
| mypage/component/ThemeSettingCard.kt:74 | `앱 화면 색을 골라요` | 지우기 | — | C2 — 라벨·선택지 풀어 쓰기 | ⚠️ 테마 카드 높이 줄어듦 |
| mypage/screen/MyPageScreen.kt:70 | `과거 영혼의 맹세 열람` | 지우기 | — | C2 — 메뉴 라벨 `계약서 보관함` 반복 | ⚠️ 메뉴 카드 설명 줄 없음(`description` nullable) |
| mypage/contract/MyPageState.kt:50 | `총 ${total}챌린지 · 승률 ${rate}%` | 줄이기 | `승률 ${rate}%` | C3 — 바로 아래 `n승 n패 n무` 가 총계를 말한다 | |
- 그대로 18: MyPageRoute.kt:22·25(되돌릴 수 없는 경고)·73·102 · MyPointsCard.kt:61 · ProfileCard.kt:69·74·102·106·110 · ThemeSettingCard.kt:69·83·90 · MyPageState.kt:44·47 · MyPageScreen.kt:69·85·97

---

## 3. 서버가 내려 주는 문구 (backend 작업 대상) — ⏸ 백로그(K1)


**화면에 나가는 경로**: 700번대 에러(HTTP 200 · 스낵바/다이얼로그/전체 화면)는 앱이 `message` 를 그대로 띄운다 → 주 대상. 401·404·500 은 앱이 서버 한국어 message 대신 영문 `status.description` 을 띄운다(아래 🔴) → 서버 문구는 "미노출". `ruleSentence`·`settlementSentence` 는 상세가 더 이상 그리지 않는다(R1) — 계약서 본문에만.

### S-1. 에러 — 줄이기 28
| 파일:줄 | 기존 | 새 문구 | 근거 | 비고 |
|---|---|---|---|---|
| controller/GlobalExceptionHandler.kt:47 | `입력이 올바르지 않습니다` | `입력이 올바르지 않아요` | 해요체 | |
| GlobalExceptionHandler.kt:89·202·228 | `요청 형식이 올바르지 않습니다` | `요청 형식이 올바르지 않아요` | 해요체 | 3곳 함께 |
| GlobalExceptionHandler.kt:156 | `사진 용량이 너무 커요 (최대 5MB)` | `사진은 5MB까지 올릴 수 있어요` | C4 괄호 | |
| SendFriendRequestBody.kt:11 | `receiverId 가 올바르지 않습니다` | `사용자를 찾을 수 없어요` | 필드명 노출 · 해요체 | |
| KakaoLoginRequest.kt:9 · :10 | `카카오 토큰이 누락되었습니다` · `카카오 토큰 길이가 비정상입니다` | `카카오 로그인 정보가 없어요` · `카카오 로그인 정보가 올바르지 않아요` | 개발 용어 · 해요체 | |
| FcmTokenRequest.kt:17 | `FCM 토큰 길이가 비정상입니다` | `FCM 토큰 길이가 올바르지 않아요` | 해요체 | 백그라운드 — 낮음 |
| ChallengeCommandDtos.kt:46·250 · ChallengeCommandService.kt:604 | `미션은 1자 이상 100자 이하로 입력해주세요` | `미션은 1~100자로 써 주세요` | 길이 | 🔴 api-contract 확정 문구 — 계약 문서·테스트 함께 |
| ChallengeCommandService.kt:605 | `내기 내용은 1자 이상 100자 이하로 입력해주세요` | `내기 내용은 1~100자로 써 주세요` | 길이 | 위와 같음 |
| ChallengeCommandService.kt:619 | `최대 4명까지 함께할 수 있어요` | `친구는 4명까지 고를 수 있어요` | 나 포함 5명이라 "4명" 이 헷갈림 | 계약 확정 문구 |
| FriendService.kt:77·121 | `이미 요청 보냈습니다` | `이미 요청을 보냈어요` | 해요체 | |
| FriendService.kt:78·95 | `이미 친구입니다` | `이미 친구예요` | 해요체 | |
| FriendService.kt:87·100 | `요청을 보낼 수 없는 사용자입니다` | `요청을 보낼 수 없는 사용자예요` | 해요체 | |
| FriendService.kt:94 | `상대가 이미 친구 요청을 보냈어요. 확인해보세요` | `상대가 먼저 친구 요청을 보냈어요` | C2 | |
| FriendService.kt:138·161·184 | `이미 처리된 요청입니다` | `이미 처리된 요청이에요` | 해요체 | |
| AuthService.kt:202 | `카카오 로그인이 만료되었습니다. 다시 시도해주세요` | `카카오 로그인이 만료됐어요. 다시 로그인해 주세요` | 해요체 · 다음 행동 | |
| AuthService.kt:207 | `일시적인 장애로 로그인할 수 없습니다` | `일시적인 문제로 로그인하지 못했어요` | 해요체 | 전체 화면(703) |
| SignatureValidator.kt:98 · :99 | `서명 데이터가 너무 큽니다` · `서명 형식이 올바르지 않습니다` | `서명이 너무 커요. 다시 서명해 주세요` · `서명 형식이 올바르지 않아요` | 개발 용어 · 해요체 | |

- 그대로 111: 401·404·500 미노출 문구(`인증이 필요합니다` 등 — 노출되게 바뀌면 해요체로), 이미 해요체이고 짧은 원인 문구(`인증 마감 시간이 지났어요`, `포인트가 부족해요`, `이미 기권한 챌린지예요` 등), 개발용(테스트 로그인).
- 🔸 선택: 서버 에러 전체 `~해주세요` → `~해 주세요` 띄어쓰기(한 번에).

### S-2. 알림 (`domain/model/…/NotificationMessages.kt`)
| 파일:줄 | 기존 | 판정 | 새 문구 | 비고 |
|---|---|---|---|---|
| :127–128 | `{닉}과 계약을 하시렵니까?` | 줄이기 · 🔸 확정 문구 변경 | `{닉}님과 계약하시렵니까?` | 조사 결함("민수과"). 2026-08-07 사용자 확정 문구 — 백로그에 이미 있음 |
| 나머지 25 | `{닉}님이 서명했습니다` · `{닉}님이 도망쳐 맹세가 깨졌습니다`(G29 로 미사용 추정) 등 | 그대로 | | 🔸 **알림 본문은 전부 합쇼체** — 앱 알림 목록(해요체 화면)에 그대로 보인다. 파일 주석이 "임의로 통일하지 마라" — **해요체로 맞출지 사용자 결정** |

### S-3. 계약서 본문 (`service/…/ContractContent.kt`) — 해라체는 의도, 길이·분명함만
- 그대로 11: 규칙 문장(:54) · 정산 문장(:57, 2026-12-10 확정) · `· 내기: 10,000 포인트`(본문에 총액이 없어 1인당 표기 불필요) · `서명한 맹세는 무를 수 없다.` 등. 본문은 DB 저장이라 고쳐도 새 계약서부터.

### S-4. 기타 표시 문구
| 파일:줄 | 기존 | 판정 | 새 문구 | 비고 |
|---|---|---|---|---|
| NotificationMessages.kt:190 · ActiveChallengeService.kt:110 · ChallengeHistoryService.kt:157 · ChallengeDetailService.kt:96 · ChallengeCommandService.kt:631 | `(알 수 없음)` | 줄이기 | `알 수 없음` | 닉네임 대체값 5곳 — C4 괄호. 알림에선 "(알 수 없음)님이…" |
| AI 판별 대체 문구(NoOp/Gemini) | `AI 검증이 비활성 상태입니다 (API 키 미설정)` 등 | 그대로 | | 게이트로 미노출 — 노출되면 해요체 |

### S-5. 앱 네트워크 기본 문구 (앱 `remote/network`)
| 파일:줄 | 기존 | 판정 | 새 문구 | 비고 |
|---|---|---|---|---|
| remote/network/…/ApiResult.kt:50 | `네트워크 오류가 발생하였습니다. 네트워크를 확인하여 주세요.` | 줄이기 | `인터넷 연결을 확인해 주세요` | 하십시오체 + 같은 말 반복. 앱 전 화면 스낵바 |
| ApiResult.kt:55 | `요청을 처리하지 못했어요` | 그대로 | | |
| 🔴 **ApiResult.kt:45 · ApiResultConverterFactory.kt:57** | HTTP 401 외 실패 시 `message = response.status.description` | **로직** | 대체 문구 `잠시 후 다시 시도해 주세요` | **500·404 면 "Internal Server Error"·"Not Found" 가 스낵바에 그대로 뜬다** — 문구가 아니라 앱 로직. 집계 밖, 우선순위 높음 |

---

## 4. 스킬 적용 기록 (ui-ux-pro-max — 2026-12-14)

| 쿼리(원문) | 결과 | 반영 / 불채택 |
|---|---|---|
| `"microcopy concise label" --domain ux` | Compact Label Overflow(High) · Input Labels(High) · Compact Label Semantics(High) | **Compact Label Overflow** — 줄이는 라벨이 한 줄에 들어가게(`판돈`, `n명`, `무승부`). Input Labels — 이번 정리로 입력 라벨을 지운 곳 0(확인) |
| `"helper text field hint" --domain ux` | Error Placement · Alt Text · Text Reflow and Spacing(Web) | 직접 해당 없음 — 입력 아래 도움말을 지운 곳 없음. Alt Text → 접근성 설명(contentDescription)은 전부 그대로 |
| `"error message actionable" --domain ux` | **Actionable Error Messages**(무엇이 잘못됐고 어떻게 고치나 · **서버 원문·코드 노출 금지**) · Persistent Error Messages · Clear Errors After Correction | 서버 에러 해요체·원인 유지(§3) · 필드명 노출(`receiverId`) 정리 · **영문 status 노출(§1-4 🔴1)** 을 이 규칙으로 최우선 |
| `"confirmation destructive warning" --domain ux` | **Confirmation Dialogs**(되돌릴 수 없는 행동 전 확인) · **Confirmation Messages**(짧은 성공 안내) · Unsaved Changes Warning | 되돌릴 수 없는 경고(기권·탈퇴·지금 시작·차감)는 남기고 짧게(C2 예외). 성공 안내는 짧게(`사진을 바꿨어요`). 이탈 경고(`입력한 미션과 서명이 저장되지 않아요.`)는 유지 |
| `"empty state message" --domain ux` | **Empty States**(helpful message and action) · Active State · Deep Linking | 다음 행동을 알려 주는 빈 상태 문장은 그대로(친구·홈·랭킹). 행동 없이 상태만 풀어 쓴 부제(알림·보관함 빈 달)는 지움 — 제목이 메시지 |
| `"number formatting units label" --domain ux` | Number Formatting(Low) · Viewport Units · Date Formatting | 숫자·단위 표기는 이미 쉼표·`포인트` — 변경 없음 |

- 불채택: Text Reflow(Web) · Deep Linking · Active State — 이번 범위(문구) 밖.
- Pre-Delivery Checklist 중 문구 관련: "Interactive labels are descriptive" ✅(버튼 라벨은 그대로) · "Meaningful images have text alternative" ✅(접근성 설명 유지) · "Color is not the only indicator" — 문구를 지운 곳에서 정보가 색만 남는 곳이 없는지 확인 ✅(거절자 행은 취소선 + `거절` pill, 파기 히어로는 큰 줄 문장).

## 5. 다음 단계

> 확정 후(K1~K3): ① 모바일 — 버그 3건(K3) + §2-A·§2-B·core/ui 3건 문구 교체 ② 디자인 — 모바일 반영 통지 후 Lovable 챌린지 화면 문구 동기화 + challenge-detail-ux / challenge-create-steps design.md 의 바뀐 확정 문구에 폐기 표시 ③ 나머지는 백로그.

### (이력) 작성 당시 제안

1. 사용자 판정(§1-3) → 확정.
2. 모바일: §1-4 🔴1(영문 노출 로직)을 먼저 → §2 문구 교체 → §1-5 컴포넌트 nullable 변경. 묶음은 화면 단위(A·B·C·D).
3. 서버: §3 에러 해요체·괄호·필드명 · `(알 수 없음)` · (판정되면) 알림 해요체.
4. 디자인: 앱 반영 후 Lovable 문구 동기화 · challenge-detail-ux / challenge-create-steps design.md 의 바뀐 확정 문구에 폐기 표시.

---

## 6. 가운뎃점(`·`) 나열 → 모바일 표현 (후속 — 2026-12-14 사용자 요청, pm 배정)

> 사용자: "`·` 나열은 AI 티가 난다. 쉼표로 바꾸는 건 같은 나열이라 의미가 없다. 모바일 UI 에 맞게 다르게 표현하라."
> 기준 앱: `feature/UX개선#6` 작업 트리(commonMain 화면 문구 · 주석·Preview 제외 · 45곳 확인). 🟡 = 판정 요청(§6-4).

### 6-1. 원칙 — 점의 종류부터 가른다

| 종류 | 예 | 처리 |
|---|---|---|
| **D1. 다른 정보를 ` · `(띄어 쓴 점)로 이어 붙임** | `5패 · 패배율 40%`, `3/5명 서명 · 1명 거절` | **바꾼다.** 정보마다 자리를 준다: ⓐ 하나만 남기고 나머지는 이미 화면에 있으면 **삭제** ⓑ 주 정보 + 꼬리 표식 = **아이콘 + 짧은 글자**(색만으로 말하지 않는다) ⓒ 성격이 다르면 **두 줄**(주 정보 위·크게, 보조 아래·작게) ⓓ 숫자 묶음은 **라벨-값 쌍을 간격으로 나란히**(구분 기호 없이 12dp) |
| **D2. 같은 종류 이름을 붙여 나열(`민수·지연`)** | 상대 이름, 거절자 이름, `금연·금주` | **그대로(추천 🟡①).** 한글 맞춤법 문장 부호 규정의 가운뎃점 본래 쓰임(열거된 같은 자격의 어구 묶기)이고, 띄어 쓴 D1 과 달리 "정보를 이어 붙인" 인상이 아니다. 쉼표(`민수, 지연`)는 더 길어지고 줄 넘침만 늘린다 |
| **D3. 구분 기호(글자가 아닌 점)** | 카드 머리글 `vs 민수 · 12/3`, 약관 링크 사이 | 간격·글자 위계로 대신한다(아래 표) |

- 공통 모양(ⓑ 꼬리 표식): 아이콘 14 + `medium12`, 간격 4 · 주 정보와 간격 8. 색은 의미 색(`error`·`warning`·`success`) **+ 아이콘**(색만으로 구분 금지). 줄 높이는 그대로라 카드 높이 변화 없음.
- 공통 모양(ⓓ 라벨-값 쌍): 마이 프로필의 승/패/무 행(`ProfileCard` `Row(spacedBy(12))`)과 같은 모양을 재사용한다.

### 6-2. 항목별 표 (기존 → 새 표현)

| # | 화면 · 파일:줄 | 기존 | 새 표현 | 구조 | 레이아웃 | 근거 |
|---|---|---|---|---|---|---|
| 1 | 홈 받은 도전장 · `home/contract/HomeUiState.kt:101·103`(→ `ChallengeCardOthersRow` 요약) | `민수 수락 · 지연 대기` / `3명 수락 · 1명 대기` | 대기가 있으면 **`지연 응답 대기`**(2명 이하 이름) / **`1명 응답 대기`**(3명+) · 대기가 없으면 **`모두 수락했어요`** | ⓐ 삭제 — 수락은 옆 아바타 스택이 보여 주고, 받은 사람이 궁금한 건 "누가 아직인가" 하나 | — | D1 · C3 |
| 2 | 홈 대기 카드 제목 · `HomeUiState.kt:120` | `지연의 도전장 · 3명` | **`지연의 도전장`** | ⓐ 삭제 — 인원은 바로 아래 `2/3명 서명` 이 말한다 | — | D1 (§2-C 판정과 같음) |
| 3 | 홈 대기 카드 요약 · `HomeUiState.kt:132` | `3/5명 서명 · 1명 거절` | **`3/5명 서명`** + 꼬리 표식 **[Block 아이콘] `거절 1`**(`error`) | ⓑ 아이콘 + 글자 | ⚠️ 한 줄 안에서 요소 2개(높이 같음) — `MemberAvatarStackWithSummary` 에 `trailing: (@Composable () -> Unit)?` 슬롯 | D1 · Color Only |
| 4 | 홈·보관함 카드 머리글 · `core/ui/card/component/ChallengeCardHeader.kt:66` | `🔥 vs 민수 · 12/3` | `🔥 vs 민수` **간격 8** `12/3` — 점 노드 삭제, 날짜는 그대로 `CaptionText` | D3 간격 | ⚠️ 점 노드 1개 제거 | D3 |
| 5 | 홈 카드 다른 사람 행 · `domain/model/…/ChallengeCardInfo.kt:68` | `3명 중 2명 인증 · 기권 1` | **`3명 중 2명 인증`** + 꼬리 표식 **[Flag 아이콘] `기권 1`**(`error`) | ⓑ (3번과 같은 슬롯) | ⚠️ 3번과 같음 | D1 · Color Only |
| 6 | 랭킹 목록 행 · `ranking/contract/RankingState.kt:58` → `LoserRankRow.kt:78` | 이름 아래 `5패 · 패배율 40%` | 이름 아래 **`패배율 40%`** · 행 오른쪽 끝에 **`5패`**(bold14 — 순위를 정하는 값) · 연패 뱃지 `🐷3` 은 `5패` 왼쪽 간격 8 | ⓒ 순위 값을 오른쪽 열로 | ⚠️ 행 오른쪽 열 추가(높이 같음) | D1 — 리더보드는 순위 기준 값을 오른쪽에 둔다 |
| 7 | 랭킹 단상 · `RankingState.kt:63` → `RankingColumn.kt:95` | `🐷3연패 · 5패` | 1줄 **`5패`** / 2줄 **`🐷3연패`**(`error`) — 연패 중 1위일 때만 2줄 | ⓒ 두 줄 | ⚠️ 1위 단상 캡션 1줄 추가(1위 단상은 원래 가장 높다 — 단상 정렬 확인) | D1 |
| 8 | 마이 프로필 · `mypage/contract/MyPageState.kt:50` | `총 12챌린지 · 승률 58%` | **`승률 58%`** | ⓐ 삭제 — 바로 아래 승/패/무 행이 총수를 말한다 | — | D1 (§2-D 판정과 같음) |
| 9 | 친구 전적 점수 아래 줄 · `friends/record/contract/FriendRecordState.kt:63` | `무 2 · 둘 다 패 1` | **`무 2`** `둘 다 패 1` — 라벨-값 쌍을 간격 12 로 나란히 | ⓓ | ⚠️ `subLineText: String?` → 항목 목록(`List<Pair<String,String>>`)로 바꿔 Row 로 그린다 | D1 |
| 10 | 상세 대기 히어로 라벨 · `detail/contract/ChallengeDetailState.kt:187` | `시작 전 · 나 vs 수아` / `시작 전 · 4명` | **`나 vs 수아`** / **`4명`**(다른 단계와 같은 라벨) — 🟡② | ⓐ 삭제 — 대기는 히어로 큰 줄 `n/m 명 서명`·`모두 응답하면 시작돼요` 와 하단 `지금 n명으로 시작` 이 이미 말한다 | — | D1 · C4 |
| 11 | 상세 그룹 결과 띠 · `ChallengeDetailState.kt:446` → `GroupResultCard.kt:102`(`ChallengePenaltyArea`) | `지연·현우 → 나·민수 · 치킨 사기` | 1줄 **`치킨 사기`**(주 — 무엇을 하나) / 2줄 **`지연·현우 → 나·민수`**(`medium12` `text.secondary` — 누가 누구에게) | ⓒ 두 줄 | ⚠️ 띠 1줄 → 2줄 — `ChallengePenaltyArea(title, caption)` 또는 상세 안에서 `Column` | D1 (이름 나열 `·` 는 D2 그대로) |
| 12 | 만들기 계약서 단계 안내 · `create/ChallengeCreateViewModel.kt:343` | `내 포인트 1,000,000 · 신청하면 10,000 포인트가 바로 빠져요` | 안내 2개로 나눈다: **`내 포인트 1,000,000`** / **`신청하면 10,000 포인트가 바로 빠져요`** — 잔액 조회 실패면 둘째만 | ⓒ 두 줄(`CtaNotice` 2개 — 이미 `List<CtaNotice>`) | ⚠️ 하단 바 안내 1줄 → 2줄 — 360×640 에서 버튼까지 보이는지 확인(스킬 §5) | D1 — K2-② "그대로" 는 **문구 유지**, 점만 걷는다 |
| 13 | 맹세 하단 안내 · `oath/contract/OathState.kt:95` | `내 포인트 n · 서명하면 m 포인트가 바로 빠져요` | 12번과 같게: **`내 포인트 n`** / **`서명하면 m 포인트가 바로 빠져요`** | ⓒ (`notices` 목록 — 이미 `listOfNotNull`) | ⚠️ 12번과 같음 | D1 |
| 14 | 규칙 창 버튼 · `core/ui/ChallengeRulesText.kt:14` | `다음 · 포인트 분배 규칙` | **`포인트 분배 규칙 보기`** + 끝에 `ChevronRight` 아이콘 16 | 아이콘 + 글자 | — | D1 — "다음" 은 화살표가 말한다 |
| 15 | 규칙 창 예시 제목 · `ChallengeRulesText.kt:54` | `예시 · 1인당 10,000 포인트` | **`1인당 10,000 포인트를 걸었다면`** | 문구 하나로 | — | D1 |
| 16 | 규칙 창 예시 · `ChallengeRulesText.kt:23` | `나 인증 · 상대 못 함` → `내가 이겨요` | **`나만 인증했을 때`** → `내가 이겨요` | 문구(상황 한 덩어리) | — | D1 |
| 17 | 규칙 창 예시 · `ChallengeRulesText.kt:43` | `무승부 · 모두 짐` → `주고받지 않아요` | **`비기거나 모두 졌을 때`** → `주고받지 않아요` | 문구 | — | D1 |
| 18 | 규칙 창 예시 · `ChallengeRulesText.kt:62` | `4명 · 3명 이기고 1명 짐` | **`4명 중 3명이 이겼을 때`** | 문구 | — | D1 |
| 19 | 규칙 창 예시 · `ChallengeRulesText.kt:63` | `1명 기권 · 남은 3명 모두 인증(무승부)` | **`1명 기권, 남은 3명이 비겼을 때`** | 문구(괄호도 제거 — C4) | — | D1 · C4 |
| 20 | 로그인 약관 · `login/component/FooterAgreementText.kt:32` | `이용약관·개인정보처리방침에 동의…` | **`이용약관과 개인정보처리방침에 동의해요.`** — 두 링크(굵게)를 조사로 잇는다 | 문구 | — | D3 — ⏸ 로그인은 K1 백로그(문구 ④ 와 함께) |
| — | 이름 나열(D2) · `create/…/ChallengeCreateState.kt:181` `민수·지연` · `oath/…/OathState.kt:61` · `ChallengeDetailState.kt:430` · `core/ui/SignerList.kt:81` `민수·지연 거절` · `ChallengeCardInfo.kt:59` · 툴팁 `금연·금주처럼`(`MissionInputScreen.kt:70`·`OathFormScreen.kt:143`) | | **그대로** — 🟡① | | | D2 |

- 규칙 창(14~19)은 challenge-detail-ux §9-3 **확정 문구**를 바꾼다 → 확정되면 그 표 앞줄에 폐기 표시. Lovable `RulesSheet.tsx` 도 함께.
- 집계: 바꾸는 곳 **19**(+ 로그인 1 백로그) · 그대로(이름 나열) 7 · 레이아웃이 바뀌는 곳 ⚠️ **9**(3·4·5·6·7·9·11·12·13 — 컴포넌트 변경: `MemberAvatarStackWithSummary` 꼬리 슬롯 1개로 3·5 해결, `ChallengePenaltyArea` 2줄, 친구 전적 sub line 목록화, 랭킹 행 오른쪽 열·단상 2줄).

- 🔸 구현 후 확인(모바일 K4, 2026-12-14) — 13번 맹세 하단:
  - **잔액 조회 실패면 `서명하면 m 포인트가 바로 빠져요` 한 줄은 띄운다**(12번 만들기와 같게). 차감 경고는 잔액과 무관하게 서명 직전에 알아야 할 정보다(C2 예외 — 되돌릴 수 없는 차감). 잔액 줄만 숨긴다. 기존 "실패면 안내 없음" 테스트는 이 동작으로 바꾼다.
  - **안내 3줄**(그룹 · 미응답 있음 · 포인트 내기)은 **그대로 둔다.** 360×640 에서 하단 바 149dp — 버튼은 보이고 본문 스크롤 영역만 약 20dp 준다(본문은 스크롤이라 가려지는 정보 없음, 스킬 §5 점검 통과). 세 줄이 모두 서명 직전 정보다.
  - 14번 `ChevronRight` 를 위해 DS `NormalButton` 에 `trailingIcon: ImageVector? = null` 인자 추가(모바일) — 기본 null 이라 기존 화면 영향 없음. 확인.

### 6-3. 모바일 컴포넌트 변경 요약

| 컴포넌트 | 변경 | 쓰는 항목 |
|---|---|---|
| `core/ui` `MemberAvatarStackWithSummary` | `trailing: (@Composable () -> Unit)? = null` 슬롯 — 꼬리 표식(아이콘 14 + `medium12`, 의미 색) | 3 · 5 |
| `core/ui` `ChallengeCardHeader` | 점 `CaptionText("·")` 삭제, 날짜 앞 간격 8 | 4 |
| `core/ui` `ChallengePenaltyArea` | 2줄 지원(`title` bold + `caption` medium12 `text.secondary`) | 11 |
| `ranking` `LoserRankRow` · `RankingColumn` | 행 오른쪽 `5패` 열 · 1위 단상 캡션 2줄 | 6 · 7 |
| `friends/record` 점수 카드 | sub line → 라벨-값 쌍 Row(간격 12) | 9 |
| 만들기 · 맹세 | 포인트 안내를 `CtaNotice` 2개로 | 12 · 13 |

### 6-4. 판정 요청 (pm 경유)

| # | 항목 | 추천 | 다른 안 | 근거 |
|---|---|---|---|---|
| ① | 이름 나열 `민수·지연`(붙여 쓴 점, D2) | **그대로** | 쉼표 `민수, 지연` / 아바타로 대체 | 맞춤법 본래 쓰임이고 띄어 쓴 D1 과 인상이 다르다. 쉼표는 같은 나열이고 더 길다(사용자도 "쉼표는 의미 없다") |
| ② | 상세 대기 히어로 라벨 `시작 전 · 나 vs 수아` | **`시작 전` 삭제 → `나 vs 수아`** | `시작 전` 을 `warning` 상태 pill 로 분리 | 대기임은 히어로 큰 줄·시작 조건·하단 버튼이 세 번 말한다. 단 §11-1 에서 사용자가 확인한 문구라 결정 필요 |
| ③ | 규칙 창 예시·버튼 문구(14~19) | **새 문구로** | 그대로 | 규칙 창은 C5 의 목적지라 이번 정리의 예외였지만, 점 나열은 따로 걸린다. 확정 문구 변경 |

### 6-5. 스킬 적용 기록 (ui-ux-pro-max — 2026-12-14)

| 쿼리(원문) | 결과 | 반영 / 불채택 |
|---|---|---|
| `"inline metadata separator list" --domain ux` | Inline Validation · Error Placement · Maps(무관) | 해당 규칙 없음 — 구분 기호 판단은 맞춤법(D2)과 C3 로 |
| `"badge chip status label" --domain ux` | **Compact Label Overflow**(칩·pill 라벨은 한 줄로 온전히) · Contextual Live Badge Updates | 꼬리 표식 `거절 1`·`기권 1` 을 짧게(한 줄 보장) — 3·5 · 랭킹 `5패` 열 |
| `"visual hierarchy secondary information" --domain ux` | **Color Only**(색만으로 정보 전달 금지) · Hover States(무관) | 꼬리 표식은 의미 색 **+ 아이콘**(Block·Flag) — 3·5 · 연패 줄은 🐷 + 글자 |
| `"data density mobile list row" --domain ux` | Bulk Actions · Mobile Keyboards(무관) | 불채택 |
| `"icon with text label" --domain ux` | Compact Label Overflow · Input Labels | 14 `포인트 분배 규칙 보기` + Chevron — 아이콘만 두지 않고 글자 유지 |
| `"chip row text overflow" --stack jetpack-compose` | **Use Row/Column for linear layout** · No hardcoded text style | 두 줄(ⓒ)·라벨-값 쌍(ⓓ)은 `Column`/`Row(spacedBy)` 로, 글자는 `ChallengeTheme.typography` 기존 슬롯(`medium12`·`bold14`)만 |

- Pre-Delivery Checklist(문구·배치 관련): "Color is not the only indicator" ✅(3·5·7) · "Touch targets ≥ 44/48" ✅(14 버튼은 기존 높이 유지) · "Text truncation handled" — 꼬리 표식은 짧은 고정 글자라 줄임 없음, 주 요약만 기존 `maxLines = 1` 유지 ✅.

## 변경 이력
| 일시 | 변경 |
|------|------|
| 2026-12-14 | 최초 작성(draft) — 앱 한글 문자열 667개 전수 판정(지우기 19 · 줄이기 33 · 그대로 402 · 해당 없음 213), 서버 문구 191개(줄이기 35), 대표 사례 7, 판정 요청 6, 사실 오류·로직 4, 레이아웃 변경 12곳, 스킬 적용 기록 6쿼리 |
| 2026-12-14 | **확정**(사용자 spec K1~K3) — 범위 챌린지 화면만(§2-A·§2-B·core/ui 3건 = 39건 + BetText 호출부 2), §1-3 판정됨(① 새 문구 9 · ② 그대로 · ③ 에러 카드 부제 그대로 · ④⑤⑥ 백로그), §1-4 버그 3건 모바일(K3), §1-5·§2-C·§2-D 마이·보관함·§3 서버에 백로그 표시 |
| 2026-12-14 | 구현 후 확인(모바일 보류 1건) — `ResponseStatusPill` 신청자 칩 `신청 · 서명` → **`신청자`**(`서명 완료` 안 철회 — 그 자리엔 왕관이 없어 신청자가 구분되지 않음) |
| 2026-12-14 | §6 가운뎃점 나열 → 모바일 표현(사용자 요청 후속) — 45곳 확인, 바꾸기 19(+로그인 1 백로그) · 이름 나열 그대로 7 · 레이아웃 변경 9곳 · 판정 요청 3 · 스킬 기록 6쿼리 |
| 2026-12-14 | §6 구현 후 확인(모바일 K4) — 맹세 잔액 조회 실패 시 차감 줄만 표시 · 안내 3줄 허용 · `NormalButton.trailingIcon` 확인 |
