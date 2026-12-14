# Design — challenge-detail-ux 1단계 (상태별 진단 + A/B)

- **상태**: **확정** (2026-12-14 — §7 ①~⑧ 사용자 전부 추천안 = spec D1 · ⑨ 지금 노출 · ③ 서버 사실 반영, 기권 서버 수정 = spec D2) · 「스킬 적용 기록」 §10 · 모바일 작업 요약 §11
- **기획 정본**: [spec.md](./spec.md) — 배경 진단 4건 · pm 방향 5개(A 의 출발점) · 지킬 것(서버 값만 · 동작 규칙 불변 · 배치·위계만)
- **앱 기준**: `challenge-app` `feature/UX개선#6`(읽기만) `:feature:challenge:detail` 전체 + 도메인 모델. 확정 디자인 시스템(색 B "인장과 불꽃" · Pretendard · 0단계 공용 컴포넌트 · 터치 48 · 해요체)
- **경로 표기**: `detail:` = `feature/challenge/detail/src/commonMain/kotlin/com/lwg/challenge/feature/challenge/detail/` · `UI:` = `core/ui/.../ui/components/` · `DS:` = `core/designsystem/.../designsystem/components/` · `dm:` = `domain/model/.../domain/model/`
- **API 변경**: 0(두 안 모두). 서버 플래그가 필요해 보이는 1건은 §7-③ 판정으로

## 0. 프리뷰 보는 법 (Lovable — 모바일에 옮기지 않는다)

- `/challenge-detail` → 왼쪽 아래 점선 **"프리뷰"** → `상세 배치` = **A 상태별 히어로**(기본) / **B 지금 구조 다듬기** / **현행**. 함께 바꿀 것: `인원`(2·3·5) · `상세 단계`(시작 대기·진행 중·판정 완료) · `상세 시점`(신청자·수락한 사람) · **`내 인증 (진행 중)`**(인증 전·인증 완료·반려 = 사진 + 사유) · `판정 결과` · `내기 종류`(포인트·텍스트).
- 주소로도: `/challenge-detail?detailLayout=A&size=5&phase=in_progress&myVerify=verified&bet=POINT`.
- 라이트 = 마이페이지 "화면 테마".
- 🔴 Lovable "현행" 은 옛 그림이라 앱과 다른 곳이 있다(예: **"🔥 도발하기" 칸은 앱에 없다**, 다른 사람 미인증을 160 빈 칸이 아니라 한 줄로 그린다). 현행의 정본은 §1 표(앱 코드)다. A·B 엔 도발하기를 그리지 않았다.

---

## 1. 상태별 현재 화면 구성표 (앱 코드 기준)

공통 뼈대(`detail:screen/ChallengeDetailScreen.kt:115-192`, 위 → 아래, 블록 사이 16): ① `VsHeaderCard` ② [PENDING] `ParticipationCard` ③ [그룹 + COMPLETED + 내 outcome] `GroupResultCard` ④ `MissionCard` × parties(나 → 신청자 → 초대, `dm:challenge/ChallengeDetail.kt:18`) ⑤ `OathSummaryCard` ⑥ [canForfeit] 기권 ⑦ [canStartNow] `StartNowBar`(하단 고정, `Screen.kt:93-103`).

> 정정: spec 배경 3 "내기·판돈이 헤더 쪽과 계약서에 중복" — 코드상 **헤더(`VsHeaderCard.kt:47-55`)엔 내기·판돈이 없다.** 내기·1인당·판돈·정산·절대 마감은 맨 아래 `OathSummaryCard` 한 곳뿐(그룹 포인트 완료만 판돈이 `GroupResultCard` 띠에 한 번 더). 문제는 중복이 아니라 **"무엇이 걸렸나" 가 맨 아래에만 있다**는 것(§3-4).

| # | 상태 | 위 → 아래 | 주 행동 | 중복 |
|---|---|---|---|---|
| P1 | 대기 · 신청자 · 지금 시작 가능(서버 `canStartNow`) | 헤더(1:1 VS 64 / 그룹 아바타 48) + 헤드라인 **"남은 시간: …"**(대기인데도 마감 카운트다운, `HeadlineDisplay.kt:51-54`) → 참가 현황(거절자 포함 전원 행 + 응답 pill · "거절 시 · 남은 사람끼리 진행" · 시작 조건, `ParticipationCard.kt:52-96`) → 미션 카드 × parties(응답 pill · 미션 / "수락하면 정해져요") → 계약서(내기 · "지금 판돈 · 서명한 사람 몫" · 마감 · 거절 시 · 정산 · 서명 명단 + 미션 · 거절자 줄) → 하단 바 "n명 모임 · n명 응답 대기" + **지금 n명으로 시작** | 하단 고정 `StartNowBar`(`StartNowBar.kt:27-35`) | 사람이 **4번**(헤더 · 참가 현황 · 미션 카드 · 서명 행) · 응답 pill 2번(`ParticipationCard.kt:133` · `State.kt:223`) · 거절 규칙 2번(`State.kt:132` · `OathSummaryCard.kt:115-121`) · 거절자 2번 · 미션 2번(카드 · 서명 명단 `OathSummaryCard.kt:136`) · 인원수 2번(`State.kt:130` · `:145`) |
| P2 | 대기 · 신청자 · 시작 불가 / 대기 · 수락자 | P1 에서 바만 빠짐. 수락자는 시작 조건 "모두 응답하거나 {신청자}님이 시작하면 시작돼요."(`State.kt:138`) | **없음** | P1 과 같음 |
| I1 | 진행 중 · 내 인증 전 | 헤더 "남은 시간: X"(warning) → [그룹 내 기권] "내가 기권했어요" → **내 카드: `대기중` pill · 미션 · [인증하기] 52**(`Screen.kt:217-226`) → 다른 사람 카드: 미인증이면 **160 빈 칸 "아직 인증하지 않았어요"**(`VerificationPhoto.kt:58,64`) / 사진 / 반려 사유 · 기권자는 86 → 계약서(내기 · 판돈 · **마감 절대 시각** · 거절 시 · 정산 · 서명) → **기권하기** | **인증하기 = 내 카드 안**(스크롤하면 사라짐) · 기권 = 맨 아래 | 상대 미인증이 pill 과 빈 칸으로 2번 · 미션 2번 · 마감이 맨 위(상대 시간)와 맨 아래(절대 시각)로 갈림 |
| I2 | 진행 중 · 내 인증 완료 | I1 + 내 카드 `인증완료` pill · 사진 160 · **[다시 찍기] Outlined 52**(`Screen.kt:245-264`). 기권 사라짐(`State.kt:209`) | 다시 찍기 = 사진 아래(360 화면 아래 경계 y≈446–498) | 같음 |
| I3 | 진행 중 · 내 FAILED | 사진 있음 = 사진 + 반려 사유(`Screen.kt:229-243`) / 사진 없음 = pill 만(`State.kt:201-202`). 다시 찍기·기권 없음 | 없음 | — |
| I5 | 진행 중인데 마감 지남(판정 전) | 헤드라인 "판정 대기 중"(`HeadlineDisplay.kt:46-49`) — **그런데 인증하기·기권이 그대로**(`canVerify` 가 시간을 안 본다, `State.kt:158,204,209`) | 인증하기·기권 노출 | — |
| I6 | 그룹 진행 중 · 내가 기권 | 서버가 내 outcome 을 바로 `LOSE`(`ChallengeDetail.kt:45`) → 헤드라인 **"패배"** + "내가 기권했어요". 결과 카드 없음(`State.kt:99`) | 없음 | — |
| C1·C2 | 1:1 완료(승·패·무·양측 패배) · 텍스트 / 포인트 | 헤더 결과 배지(승리 = 불꽃 배지 bold20, `VsHeaderCard.kt:221-227`) + [포인트] **받은 포인트 bold30**(`:97-100,116-133`) → 내 카드(사진 + 사유) → 상대 카드(사진 / "인증하지 못했어요" 160 / 사유) → 계약서 | 없음 | 미션 2번 |
| C3 | 1:1 완료 · 기권(나 / 상대) | "패배 · 내가 기권했어요" / "승리 · {닉}님이 기권했어요" + 흐린 아바타 + `기권` pill | 없음 | 기권 사실 3번(문구 · pill · 흐린 아바타) |
| C4·C5 | 그룹 완료 · 승패 갈림 / 무승부·전원 패배 | 헤더 결과 + 내 받은 포인트 → **결과 카드**(이긴 사람 / 진 사람 2열 + 금액 · 띠 "판돈 X 를 나눠 가졌어요" 등, `State.kt:271-285`) → 미션 카드 × 전원(사진 160 / 실패 / 기권 86) → 계약서 | 없음 | 내 받은 포인트 2번(헤더 · 결과 카드 `State.kt:115,120`) · 결과 2번 · 판돈 2번 · 기권자 3번 |
| C6 | 완료인데 내 outcome null | "판정 대기 중" | 없음 | — |

텍스트 ↔ 포인트 차이는 4곳뿐: 계약서 판돈·정산 행 · 헤더 받은 포인트 · 그룹 결과 띠·이름 옆 금액 · 기권 다이얼로그 끝 문장(`State.kt:41,178`).

## 2. 첫 화면

### 2-1. 앱 코드 추정(dp — 줄높이·패딩·카드 높이 합산, 추정치)

보이는 높이: 360×640 ≈ **512**(상단바 아래) · 430×932 ≈ **804**. `StartNowBar`(109) 있으면 403 / 695.

| 상태 | 블록 위치(y) | 360 첫 화면 | 430 첫 화면 |
|---|---|---|---|
| (a) 1:1 진행 중 포인트 · 인증 전 | 헤더 8–176 · 내 카드 192–346(**인증하기 278–330**) · 상대 362–620 · 계약서 636–1116 · 기권 1132–1180 · 끝 1212 | 헤더 · 인증하기 · 상대 카드 위쪽 68dp. **내기·판돈·마감·기권 없음** | 상대 카드 · 내기·판돈. 마감 행이 경계에서 잘림. 기권까지 +376 |
| (b) 그룹 5명 진행 중 | 헤더 8–154 · 내 카드 170–324(CTA 256–308) · 다른 4명 각 258 · 계약서 1436–2201 · 기권 2217 · 끝 ≈2297 | 헤더 · 인증하기 · 1명 위쪽 | 1명 · 2명 일부. **내기·마감은 약 1.8화면 아래, 기권 2.7화면 아래** |
| (c) 1:1 완료 승리 포인트 | 헤더 8–256 · 내 카드 272–530 · 상대 546–804 · 계약서 820– · 끝 ≈1332 | 결과 · 받은 포인트 · 내 사진. 상대 결과 없음 | 상대 카드까지. 계약 없음 |
| (d) 그룹 5명 완료 | 헤더 8–234 · 결과 카드 250–462 · 카드 5장 · 계약서 1848– · 끝 ≈2645 | 결과 · 받은 포인트 · 결과 카드 | 내 카드 · 1명 위쪽 |
| (e) 대기 신청자 5명 지금 시작 | 헤더 8–154 · 참가 현황 170–511 · 미션 카드 5장 527–1013 · 계약서 1029–1794 · 끝 ≈1951 | 바가 403부터 가림 → **시작 조건 문구가 바 뒤** | 미션 카드 1장 반. 내기·판돈 없음 |

### 2-2. Lovable 실측 — 페이지 높이(px, 360×640, 포인트)

| 상태 | 현행(Lovable 옛 그림) | **A** | B |
|---|---|---|---|
| 1:1 진행 중 · 인증 전 | 1,429 | **720** | 1,279 |
| 5명 진행 중 · 인증 완료 | 2,254 | **1,066** | 2,108 |
| 5명 대기 · 신청자 | 1,830 | **834** | 1,768 |
| 1:1 완료 · 승리 | 1,143 | **781** | 1,363 |
| 5명 완료 · 승패 갈림 | 2,100 | **1,165** | 2,516 |

- A 는 모든 상태에서 **계약서 요약(무엇이 걸렸나)이 y≈283–295**(첫 화면 안), 주 버튼이 **하단 고정**. 현행·B 의 계약서는 y≈675–1,779.
- 🔴 Lovable 높이는 앱과 다르다(글꼴·간격). 비교용 — 앱 첫 화면은 §2-1 추정과 모바일 실측이 정본.

## 3. 문제 (코드로 확인)

1. **주 행동이 고정돼 있지 않다** — 인증하기는 내 카드 안(`Screen.kt:217-226`), 다시 찍기는 사진 아래(`:255-263`). 하단 바는 `canStartNow` 때만(`:93`). 만들기 흐름의 "주 버튼 하단 고정"(S2)과 다르다.
2. **기권이 계약서 아래 맨 끝**(y≈1,132 / 그룹 ≈2,217).
3. **5명이면 아주 길다** — 다른 사람 미인증도 160 빈 칸(`State.kt:229-230`, `VerificationPhoto.kt:58,64`) → 그룹 진행 중 ≈2,300dp(360 화면 약 4.5장).
4. **"무엇이 걸렸나" 가 맨 아래에만** — 내기·1인당·판돈·정산·절대 마감은 `OathSummaryCard` 한 곳(`Screen.kt:164-175`).
5. **마감 표시가 둘로 갈린다** — 상대 시간은 맨 위(마감 지나면 사라짐), 절대 시각은 맨 아래(`OathSummaryCard.kt:108-113`).
6. **중복** — §1 "중복" 열(대기 중 사람 4번 등).
7. **대기 중 헤드라인이 마감 카운트다운** — `HeadlineDisplay.kt:38-55` 가 status 를 안 본다. 시작 전인데 "남은 시간".
8. **마감 지난 진행 중에 "판정 대기 중" + 인증하기·기권** — `canVerify` 가 시간을 안 본다(`State.kt:158`).
9. **그룹 진행 중 내 기권 → "패배"** — 서버 outcome 이 즉시 LOSE(`ChallengeDetail.kt:45`). 결과 카드는 없다.
10. **내 미제출(사진 없는 FAILED)은 pill 만, 남의 같은 상태는 160 칸**(`State.kt:201-202` ↔ `VerificationPhoto.kt:66-67`).
11. **대기 중 할 수 있는 게 없는 화면**(수락자 · 바 없는 신청자) — 정보만 길다.
12. audit 상세 행 중 아직 열린 것: 기권 다이얼로그 합쇼체 섞임(`State.kt:38` "상대가 승리합니다.") · `pot ?: 0L`(`State.kt:279`) · 기권 진행 표시 없음(`Screen.kt:184`) · 자리 표시 alpha 0.7(`MissionCard.kt:95`) · 사진 contentDescription null(`VerificationPhoto.kt:93`) · `ForfeitedTag` 로컬(`NameStack.kt:82-`). — 이번 배치 변경과 같이 처리할 수 있는 것은 A·B 명세에 넣었다(§4-7, §5).

**바꾸지 않는 동작 규칙**(두 안 공통): `canVerify = IN_PROGRESS && !forfeited`(`State.kt:157-158`) · 슬롯 우선순위(`:196-206`) · 다시 찍기 진입 `isReplace`(`Route.kt:36-37,43`) · `canForfeit` = 인증 CTA 상태일 때만(`:208-209`) · 기권은 다이얼로그 경유 · 연타 방지 · 재조회(`VM:74-89`) · 지금 시작 = 서버 `canStartNow` + 시트(`VM:91-117`) · 거절자는 parties 에서 빠지고 서명 명단 아래 줄(`State.kt:246-247`, `OathSummaryCard.kt:138`) · 그룹 판단 = 거절자 뺀 3명+ · 결과 카드 조건·칸 나누기·지급 표시(서버 payout 만, `State.kt:98-121,259-285`) · 사진 표시 우선순위·다시 시도·캐시 키(`VerificationPhoto.kt:45,63-99`) · 헤드라인 1분 갱신(`VM:155-165`) · 절대 마감은 `challengeDate` 우선.

---

## 4. A — 상태별 히어로 · 하단 고정 주 버튼 (추천)

```
┌ TopBar "챌린지 상세" ────────────────────┐
│ ┌ 히어로(상태마다 메시지 하나) ─────────┐ │
│ │ 나 vs 민수                            │ │
│ │ 남은 시간                              │ │
│ │ 5시간 32분                (bold30)     │ │
│ │ (●아직 인증 전이에요)     ← 내 상태 칩 │ │
│ │ ⏰ 마감 11/18(수) 24:00               │ │
│ └───────────────────────────────────────┘ │
│ [그룹 완료] 결과 카드(이긴 사람/진 사람)  │
│ ┌ 📜 영혼의 맹세                     ⌄ ┐ │ ← 계약서 접기(요약 한 줄)
│ │ 1인당 10,000 포인트 · 판돈 20,000 …   │ │
│ └───────────────────────────────────────┘ │
│ ┌ 나의 미션              [인증완료]      ┐ │ ← 내 카드(크게)
│ │ 오늘 운동 1시간 하기 💪                │ │
│ │ [ 내 인증 사진 160 ]                   │ │
│ └───────────────────────────────────────┘ │
│ ┌ 함께하는 사람 ─────────────────────────┐ │ ← 다른 참가자 압축 행
│ │ 😏 민수  책 30페이지…   [인증완료] ⌄   │ │   (누르면 사진 펼침)
│ │ 😊 지연  물 2L…         [대기중]       │ │
│ └───────────────────────────────────────┘ │
│            기권하기                        │ ← 맨 아래 작게
├───────────────────────────────────────────┤
│ [ 📷 인증하기 ]  / [ ↻ 다시 찍기 ] / [ 지금 n명으로 시작 ] │ ← 하단 고정 주 버튼 하나
└───────────────────────────────────────────┘
```

### 4-1. 화면 구조

`ChallengeScaffold { Column { LazyColumn(weight 1f, contentPadding 좌우 20 · 위 8 · 아래 32, spacedBy 16){ item 히어로 · [그룹 완료] item GroupResultCard · item ContractFoldCard · item 규칙 진입점 · [대기 아님] item 내 MissionCard · item ParticipantRowsCard(행은 그 안 Column — 최대 5명) · [canForfeit] item 기권 } ; [주 행동 있을 때] ChallengeBottomCtaBar } }` — 🔸 `LazyColumn`·`key = 블록 이름`(§10 jetpack-compose 채택, 지금 `Column.verticalScroll` 에서 바꾼다) — 바 높이만큼의 하단 여백 처리는 지금 `onSizeChanged` 방식(`Screen.kt:83,101,190-192`) 그대로.

순서는 상태별로:
- **대기**: 히어로 → 계약서(접힘) → 참가 현황 행(나 포함 전원).
- **진행 중**: 히어로 → 계약서(접힘) → 내 카드 → 다른 사람 행.
- **완료**: 결과 헤더(지금 `VsHeaderCard` 그대로) → [그룹] 결과 카드 → 계약서(접힘) → 내 카드 → 다른 사람 행.

### 4-2. 히어로 — 상태마다 메시지 하나

| 상태 | 히어로 내용 (위 → 아래) | 컴포넌트 · 토큰 |
|---|---|---|
| 대기 | `시작 전 · 나 vs {닉}` / `{n}명이 함께해요`(medium12 `text.secondary`) · **`{서명}/{전체}`**(bold30) + ` 명 서명`(medium16 `text.secondary`) · 시작 조건 문구(medium14 `text.secondary`, 지금 `State.kt:133-139` 문구 그대로) · `⏰ 마감 {절대 시각}`(medium12, `Schedule` 14) | 카드 = 지금 `VsHeaderCard` 그릇(r16·패딩 20·가운데). 🔴 **카운트다운 하지 않는다**(§7-②) |
| 진행 중 | 위 라벨(`나 vs {닉}` / `{n}명이 함께해요`) · `남은 시간`(medium12) · **값**(bold30 `text.primary` — 지금 헤드라인의 상대 시간 문자열, 🔸 **`liveRegion` 을 걸지 않는다** — 1분마다 읽어 주지 않게, §10 Contextual Live Badge Updates) · **내 상태 칩**(칩은 바뀔 때만 읽힘) · `⏰ 마감 {절대 시각}` | 칩 = `ChallengePill` 크게(§4-6): 인증 전 `warning` "아직 인증 전이에요" / VERIFIED `success` "인증 완료" / FAILED+사진 `error` "인증이 반려됐어요" / FAILED 사진 없음 `error` "인증하지 못했어요" / 기권 `error` "기권했어요"(§7-④) |
| 진행 중 · 마감 지남 | 값 자리에 **`판정 대기 중`**(bold20 `text.secondary`) · 칩 그대로 · 마감 | 지금 NEUTRAL 헤드라인과 같은 판단(`HeadlineDisplay.kt:46`) |
| 완료 | 지금 `VsHeaderCard` 그대로 — 결과 배지(승리 = 불꽃 배지) · 받은 포인트(bold30) · 기권 문구 | 변경 없음(§T5-1 확정분) |

- 대기·진행 중 히어로엔 **아바타를 두지 않는다** — 사람은 아래 행 목록이 보여 준다(사람이 4번 나오던 중복 해소). 1:1 의 "나 vs 민수" 는 위 라벨 한 줄이 맡는다.

### 4-3. 계약서 접기 — `ContractFoldCard`(신규, `detail:component/`)

| 부분 | 명세 |
|---|---|
| 접힌 행 | 최소 높이 56, 패딩 16·12. 왼쪽 `Description` 아이콘 18 `icon.point` · 가운데 두 줄: `영혼의 맹세`(medium12 `text.secondary`) / **요약**(bold14 `text.primary`, 1줄 말줄임) · 오른쪽 `ExpandMore` 18(펼치면 180° 회전). 행 전체가 클릭 영역, `stateDescription` 펼침/접힘 |
🔴 ⬇ 폐기 (2026-12-14 사용자 직접 지시 — 접힌 요약은 1인당 금액만, 판돈은 펼친 계약서 `판돈` 행에만)
| 요약 문구 | 텍스트 `진 사람이 {content}` / 포인트 `1인당 {n} 포인트 · 판돈 {pot} 포인트`(대기면 `지금 판돈 {pot} 포인트`). 값은 지금 `BetText`·`potText` 그대로 — 새 계산 없음. 마감은 히어로가 말해서 요약에서 뺀다 |
| 요약 문구 (현행) | 텍스트 `진 사람이 {content}` / 포인트 **`1인당 {n} 포인트`**(모든 단계 — 대기·진행·결과·파기·만료 같음). 판돈은 펼친 본문 `판돈` 행에만 |
| 펼친 본문 | 지금 `OathSummaryCard` 의 본문 전체(내기 · 판돈 · 마감 · 거절 시 · 정산 · 서명 명단 · 거절자 줄) — 제목 줄만 접힌 행이 대신한다. 진지한 표현(먹색 면 · 넓은 여백 · 주홍은 서명 자리만, design-system-refresh §T5)은 여기서 |
| 기본값 | **모든 상태에서 접힘**. 펼침 상태는 화면 안에서만 기억(재진입 시 접힘) |
| 움직임 | 펼침 = `AnimatedVisibility`(UI 에서, VM 아님) · chevron 회전. 🔸 시스템 "애니메이션 줄이기" 면 즉시 펼침(§10 Reduced Motion). 펼친 뒤 위 행 위치는 그대로(아래로만 늘어남 — Stable Interaction States) |

### 4-4. 내 카드 · 다른 참가자 행

- **내 카드** = 지금 `MissionCard`(나) — 슬롯 중 `VERIFY_CTA`·`RETAKE` 의 **버튼만 하단 바로 옮긴다**. 사진(160)·반려 사유(`RejectionReasonText`)·pill 은 그대로. 🔴 지금 다시 찍기 상태에서 안 보이던 내 `aiReason` 도 사진 아래 그린다(§3-12 문제 해소, 서버 값 그대로).
- **`ParticipantRowsCard`**(신규, `detail:component/`): 제목 줄(`참가 현황` + `{n}/{m}명 서명`(대기) · `함께하는 사람`(그룹) · `상대`(1:1)) + 행 목록(사이 구분선 `line.divider`).
  - 행: 최소 높이 56 · `ProfileImage` 32(거절자·기권자는 `DimmedAvatar`) · 이름 bold14(거절자 취소선 + `text.secondary`) · 아래 미션 medium12 `text.secondary` 1줄(미수락 "수락하면 정해져요", 거절자 "참여하지 않아요") · 오른쪽 상태 pill(대기 = `ResponseStatusPill` / 그 뒤 = 기권 `ChallengePill` → `VerificationStatusPill` — 지금 순서 `State.kt:219-226`) · 사진이 있으면 `ExpandMore` 16.
  - **누르면 펼침**: 그 사람의 `VerificationPhoto`(160, 다시 시도·삭제됨 규칙 그대로) + 반려 사유. 사진이 없는 행(미인증·기권·대기)은 눌리지 않는다(눌림 효과·chevron 없음 — 스킬 §3-7). 펼침은 한 번에 한 행.
  - 🔴 다른 사람 **미인증 160 빈 칸을 그리지 않는다** — pill 이 말한다(§3-3·10 해소).
  - 대기 단계는 나 포함 전원(거절자 포함) — 지금 `ParticipationCard` + 미션 카드 × n 을 이 목록 하나로. "거절 시 · 남은 사람끼리 진행" 은 계약서에만(중복 제거). 시작 조건은 히어로로.

### 4-5. 하단 고정 주 버튼 — `ChallengeBottomCtaBar`

| 상태 | 버튼 | 조건(지금 규칙 그대로) |
|---|---|---|
| 대기 | 안내 `{n}명 모임 · {n}명 응답 대기` + `LoadingIconButton("지금 {n}명으로 시작", loading = isStarting)` | 서버 `canStartNow` |
| 진행 중 · 인증 전 | `LoadingIconButton("인증하기", icon = CameraAlt)` | 슬롯 `VERIFY_CTA` |
| 진행 중 · 인증 완료 | **`IconTextButton(style = Outlined, "다시 찍기", icon = Refresh, minHeight = 52)`** — 이미 인증했으니 필수 행동이 아니다(보조 모양) | 슬롯 `RETAKE` |
| 그 밖(대기 수락자 · 반려 · 기권 · 완료) | **바 없음** | — |
| 🔴 진행 중이지만 **마감 지남**(헤드라인 "판정 대기 중") | **바 없음 · 기권도 숨김** | §7-③ 판정 — `now ≥ deadline`(헤드라인 NEUTRAL 과 같은 판단) |

- 기권은 바에 넣지 않는다 — 맨 아래 `ChallengeTextButton("기권하기", color = error)` 그대로(조건 `canForfeit`, 0단계 §1-5). 진행 표시 없음(audit 열림)은 `enabled = !isForfeiting` + 글자 α0.4 로 충분 — 다이얼로그가 먼저 뜨므로.

### 4-6. 공용 컴포넌트 영향

- `ChallengePill` 에 크기 옵션 하나: `size = Small(지금: 패딩 8·4 · 아이콘 12 · medium10) | Large(패딩 12·6 · 아이콘 14 · medium12)` — 히어로 칩만 Large. (새 컴포넌트를 만들지 않는다)
- 나머지는 feature `component/`: `ContractFoldCard` · `ParticipantRowsCard` · 히어로(`VsHeaderCard` 를 상태별로 나누거나 `DetailHero` 로 — 모바일 판단). `ParticipationCard` 는 A 에서 쓰지 않게 된다(다른 사용처 없으면 삭제).

### 4-7. 같이 고칠 문구·접근성(audit 열린 행)

- 기권 다이얼로그 본문 `상대가 승리합니다. 되돌릴 수 없어요.` → **`상대가 이겨요. 되돌릴 수 없어요.`**(`State.kt:38`).
- 사진 `contentDescription` = `{닉네임}의 인증 사진` / `내 인증 사진`(`VerificationPhoto.kt:93`).
- `pot ?: 0L`(`State.kt:279`)은 서버 값 규칙 위반 — 결과 띠에서 `pot` 이 null 이면 판돈 문구를 빼는 쪽으로(모바일 확인).

---

🔴 ⬇ 폐기 (2026-12-14, §7-① 판정 — A 채택. B 는 이력)

## 5. B — 지금 구조 다듬기

순서는 지금 그대로(헤더 → [대기] 참가 현황 → [그룹 완료] 결과 카드 → 미션 카드 × n → 계약서 → 기권). 고치는 것:

1. 헤더 아래 **"무엇이 걸렸나" 한 줄**(medium12 `text.secondary` 가운데): `1인당 n 포인트 · 판돈 m 포인트 · 마감 {절대 시각}` / 텍스트 `진 사람이 {content} · 마감 …`.
2. 대기 중 헤드라인 = `시작 전 · 마감 {절대 시각}`(카운트다운 안 함, §7-②).
3. 다른 사람 **미인증 160 빈 칸 → 없음**(pill 만) — A 와 같음.
4. 내 반려 사유를 다시 찍기 상태에서도.
5. 인증하기·다시 찍기는 **지금처럼 내 카드 안**. 하단 바는 지금 시작만.
6. §4-7 문구·접근성 같이.

---

## 6. 장단점 · 추천

| | 장점 | 단점 |
|---|---|---|
| **A** | spec 진단 4건을 모두 푼다 — 주 버튼 고정(만들기와 같은 문법) · 5명이어도 ≈절반 길이(Lovable 2,254 → 1,066) · 계약 요약이 첫 화면에 · 하단 바가 대기만이 아니라 상태마다. 중복(사람 4번 · 응답 pill 2번 · 미인증 2번)을 구조로 없앤다. 상태마다 "지금 뭘 봐야 하나" 가 히어로 한 곳 | 바뀌는 양이 크다 — 새 feature 컴포넌트 2개(`ContractFoldCard`·`ParticipantRowsCard`) + 히어로 분기, `ParticipationCard` 퇴장. 다른 사람 사진을 보려면 한 번 눌러야 한다. 1:1 대기·진행 중에 큰 VS 아바타가 없어진다 |
| B | 변경이 작다 — 헤더 한 줄 · 빈 칸 제거 · 문구. 지금 화면에 익숙한 사용자에게 그대로 | spec 문제 1(주 행동 묻힘)·4(하단 바는 대기에만)를 못 푼다. 5명 화면이 여전히 길다(Lovable 2,108~2,516). 중복 대부분이 남는다 |

> **추천: A.** 사용자가 정리를 원한 핵심은 "상태마다 중요한 게 다른데 같은 순서로 길게 나온다" 이다. B 는 한 줄을 더하고 빈 칸을 빼는 데서 멈춰 이 구조 문제를 그대로 둔다. A 는 상태마다 히어로 한 곳 · 버튼 한 자리 · 사람 목록 한 곳으로 위계를 세우고, 진지한 계약서는 펼쳐서 볼 때만 전문을 보인다(§T5 톤과도 맞다).

## 7. 판정됨 (2026-12-14 사용자 — ①~⑧ 전부 추천안, spec D1 · ⑨ 지금 노출)

| # | 항목 | **판정(= 추천안)** | 기각 | 근거 |
|---|---|---|---|---|
| ① | 배치 | ✅ **A 상태별 히어로 · 하단 고정 주 버튼** | B 지금 구조 다듬기 | §6 |
| ② | 대기 중 헤드라인 | ✅ **카운트다운 대신 `시작 전` + 마감 절대 시각** | 지금처럼 "남은 시간" | 시작하지 않은 챌린지에 마감 카운트다운은 "이미 진행 중" 으로 읽힌다(§3-7). 표시만 바뀐다 — 값은 지금 `deadlineAbsoluteText` |
| ③ | 마감 지난 진행 중(판정 대기)의 인증하기·기권 | ✅ **앱이 헤드라인과 같은 판단(`now ≥ deadline`)으로 하단 바(인증하기·다시 찍기)와 기권을 숨긴다**(API 변경 0). 서버 사실(pm 실측 2026-12-14): 마감 뒤 **인증은 서버가 막는다**(`VerificationService` `!now.isBefore(deadline)` → "인증 마감 시간이 지났어요") · **기권은 서버가 막지 않아 서버를 고친다**(spec D2, 서버 세션) | 지금처럼 노출 · 서버 플래그 API | "판정 대기 중" 과 버튼이 함께 보이는 모순(§3-8) 제거. 앱 판단은 기기 시계라 서버와 몇 초 어긋날 수 있다 — 그 틈의 요청은 서버가 거절하고 앱은 서버 메시지 스낵바(지금 그대로) |
| ④ | 그룹 진행 중 내 기권 | ✅ **진행 중 히어로에선 결과("패배") 대신 칩 `기권했어요`, "패배" 배지는 판정 완료 때** | 지금처럼 즉시 "패배" | 서버 outcome(LOSE)은 그대로 받되 **보여 주는 시점만** 바꾼다 — 진행 중 화면에서 혼자 "패배" 결과가 뜨고 결과 카드는 없는 어긋남(§3-9). 표시 규칙 변경이라 판정 |
| ⑤ | R1 후 서명 화면에서 규칙을 어디서 보나 | ✅ **계약서 카드 바로 아래 `이기고 지는 규칙 보기` 진입점 + 규칙 창(§9)** — 만들기 서명·수락(맹세) 모두. 거절·정산 규칙이 창 안에 있다 | 서명 화면만 R1 예외(카드에 `거절 시`·`정산` 행 유지) | R1 로 카드에서 규칙 문장이 빠지면, 서명이 규칙까지 동의한다는 근거(G3·P15)를 화면이 받쳐 줄 자리가 창뿐이다. 서버 본문엔 문장이 그대로라 법적 근거(서명된 본문)는 유지된다. 진입점을 서명란 바로 위에 두면 서명 전에 볼 기회가 있다 |
| ⑥ | 규칙 창 그릇 · 진입점 · 넘기기 | ✅ **바텀시트**(DS `ChallengeBottomSheet` 신규) · 진입점은 계약서 카드 바로 아래 왼쪽 글자 버튼 `이기고 지는 규칙 보기`(아이콘 `HelpOutline`) · 🔸 2페이지는 **글자 탭 주 수단 + 스와이프 보조, 점 표시 없음**(§9-2, §10) | 다이얼로그(`ConfirmDialog` 류) · 진입점을 계약서 제목 줄 오른쪽 `?` 아이콘 | 내용이 예시 위주로 길어(1:1 ≈10줄, 그룹 포인트 ≈18줄) 스크롤이 필요하다 — 다이얼로그는 짧은 확인용. 앱이 이미 시트를 쓴다(지금 시작·마감 캘린더). 제목 줄 `?` 는 16dp 아이콘이라 찾기 어렵고, A 의 접힌 계약서 행(누르면 펼침) 안에 두면 클릭이 겹친다 |
| ⑦ | 예시 숫자 | ✅ **고정 예시**(1인당 10,000 · 1:1 판돈 20,000 · 4명 판돈 40,000)를 앱 상수로 | 지금 챌린지의 실제 금액·인원으로 계산한 예시 | 실제 금액으로 "이렇게 받아요" 를 계산해 보이면 화면이 정산 규칙의 사본이 된다(스킬 §3-8 · spec R2 "판정은 서버 값만"). 고정 예시는 설명일 뿐이라 서버 판정과 어긋날 일이 없다. 1:1/그룹 · 텍스트/포인트 구분만 지금 챌린지를 따른다 |
| ⑧ | 텍스트 내기의 규칙 창 2페이지 | ✅ **1페이지만(탭 없음)** — 텍스트 내기의 `내기는` 절이 1페이지 끝에 붙는다. 시트 제목 `이기고 지는 규칙` | 2페이지를 두고 `포인트 내기일 때만 쓰는 규칙이에요` 안내 + 분배 규칙 | 이 챌린지에 없는 규칙을 한 페이지 통째로 보여 주면 "내 판에도 포인트가 걸렸나?" 로 읽힌다. 탭이 하나뿐이면 탭 자체가 불필요한 장치다(§10 Gesture/Dragging — 넘길 게 없는데 넘기는 장치). 포인트를 배우고 싶은 사람은 포인트 내기를 만들 때 보게 된다 |
| ⑨ | 규칙 창의 AI 판별 안내 노출 시점 | ✅ **판정됨(2026-12-14 사용자): 지금 보여 준다** — 숨김 플래그 없이 규칙 창 1페이지에 항상 | — | 사용자 결정. (참고였던 우려: 운영에서 AI 판별이 꺼져 있으면 안내와 동작이 어긋날 수 있다 — 운영 켜짐 여부는 사용자 확인 사항) |

- 판정 후 처리: Lovable 은 A 만 남겼다(`detailLayout` 스위치·B·현행 그림 삭제, `myVerify` 는 상태 확인용으로 유지). B(§5)는 기각 — 이력으로 둔다.

---

## 8. R1 — 계약서 카드에서 `거절 시`·`정산` 행 빼기 (spec 추가 요구, 2026-12-14 사용자)

| 화면 | 컴포넌트 | 지금 | 바꾼 뒤 |
|---|---|---|---|
| 만들기 서명(5단계) | `UI:ContractCard` ← `create:screen/OathScreen.kt:78-85`(`rejectRuleLabel`) | 그룹이면 `거절 시 · 남은 사람끼리 진행` 행(`ContractCard.kt:107-109`) | **행 없음**. 카드 아래 규칙 진입점(§9) |
| 수락(맹세) | `UI:ContractCard` ← `oath:screen/OathFormScreen.kt:93`(`ruleSentence`·`settlementSentence`) | `거절 시` 문장 블록 · `정산` 문장 블록(`ContractCard.kt:110-115`) | **블록 없음**. 카드 아래 규칙 진입점 |
| 상세 | `detail:component/OathSummaryCard.kt:115-129` | `거절 시` · `정산` 블록 | **블록 없음** — A 는 `ContractFoldCard` 펼친 본문에서도 없다. 요약 줄은 원래 내기·판돈만(§4-3) |

- `ContractCard` 의 `rejectRuleLabel`·`ruleSentence`·`settlementSentence` 인자와 `REJECT_RULE_ROW_LABEL`·`SETTLEMENT_ROW_LABEL` 상수를 지운다(호출부 3곳). `OathSummaryCard` 도 같은 두 인자를 지운다.
- 🔴 **서버 계약서 본문(`contract.content`)의 규칙·정산 문장은 그대로** — 서명 = 규칙 동의(G3·P15)의 근거 문서. 앱은 지금도 본문 전문을 그리지 않는다(`contract` 필드 미사용). 화면에서 규칙을 읽는 자리는 §9 규칙 창.
- 남는 사용처: `REJECT_RULE_TEXT`(`UI:RejectRuleLabel.kt`)는 현행 상세 참가 현황(`State.kt:132`)이 쓰지만 A 에선 그 줄이 없어진다 — 규칙 창 문구(§9-3)로 옮기고 다른 사용처가 없으면 지운다(모바일 확인).
- 수락 화면은 spec 비범위였지만 R1 이 "ContractCard 쓰는 곳 전부" 라 포함한다.

## 9. R2 — 승패 규칙 창 (spec 추가 요구, 2026-12-14 사용자)

### 9-1. 진입점

- 자리: **계약서 카드 바로 아래, 왼쪽**(카드 밖). 만들기 서명 = `ContractCard` 아래·서명란 위(스크롤 영역 끝) · 수락 = `ContractCard` 아래 · 상세 A = `ContractFoldCard` 아래 · 상세 B = `OathSummaryCard` 아래.
- 모양: `ChallengeTextButton("이기고 지는 규칙 보기", color = text.point, textStyle = medium14, contentPadding = PaddingValues(start = 0.dp, end = 16.dp), leadingIcon = Icons.AutoMirrored.Outlined.HelpOutline)` — 터치 48(0단계 §1-5). 🔸 `ChallengeTextButton` 에 `leadingIcon: ImageVector? = null`(16dp, 간격 6) 인자를 하나 연다(DS).

### 9-2. 그릇 — 바텀시트

- 신규 DS **`ChallengeBottomSheet`**(배치 규칙: 시트 그릇 = 가장 작은 단위 → `:core:designsystem`): `ChallengeBottomSheet(onDismiss, title: String, subtitle: String? = null, content: @Composable ColumnScope.() -> Unit)` — M3 `ModalBottomSheet` 감쌈. 배경 `background.card` · 위 모서리 20 · 손잡이 `line.border` 36×4 · 제목 bold20(ExtraBold) · 부제 medium14 `text.secondary` · 본문 좌우 20 · 아래 24 + 내비게이션 바 · 최대 높이 화면 90%, 넘치면 본문 스크롤. (지금 feature 안의 `StartNowSheet`·`DeadlineCalendarSheet` 가 같은 그릇을 각자 그린다 — 옮기는 건 별건)
- 신규 core:ui **`ChallengeRulesSheet(isGroup: Boolean, isPointBet: Boolean, onDismiss)`**(배치 규칙: 조합 + 도메인 문구 → `:core:ui`, 만들기·수락·상세 3곳 공용). 문구 상수는 같은 폴더 `ChallengeRulesText.kt` 한 곳.
  - `isGroup` = 만들기 `uiState.isGroup` · 수락 = 거절자 뺀 참가자 3명+ · 상세 = `isGroupLayout`(`State.kt:33`). `isPointBet` = `bet is Bet.Point`.
- 🔸 **2페이지(사용자 지시 2026-12-14)** — 포인트 내기면 ① `이기고 지는 규칙` ② `포인트 분배 규칙`. 텍스트 내기는 §7-⑧(추천: 1페이지만, 탭 없음).
  - 넘기는 방식(§10 근거): **글자 탭이 주 수단** — 시트 제목 아래 2칸 탭(각 최소 48, 선택 = 아래 2dp `point` 선 + `text.point` bold14 / 미선택 `text.secondary`), `Role.Tab` + `selected`. **가로 스와이프는 보조**(`HorizontalPager`, 가로 이동이 세로보다 클 때만 — 시트의 세로 끌어내리기와 겹치지 않게). **점 표시는 두지 않는다**(탭 글자가 지금 위치를 말한다 — 점만으로는 무엇이 다음인지 모른다). 1페이지 맨 아래 `다음 · 포인트 분배 규칙` 버튼(`NormalButton`, 최소 48) — 끝까지 읽은 사람이 자연스럽게 넘어가게.
  - 구현: M3 `SecondaryTabRow` + foundation `HorizontalPager`(2쪽) — `ChallengeRulesSheet` 안에서(첫 사용처라 DS 승격은 두 번째 사용처에서, 0단계 규칙). 시트를 닫았다 열면 1페이지부터.
  - 시트 제목: 포인트 = `이 챌린지의 규칙` + 부제가 페이지에 따라 바뀐다 / 텍스트 = `이기고 지는 규칙`(§9-3).
  - 높이(앱 93d3a3a, 사용자 직접 지시 버그 수정): 시트 높이는 **두 페이지 중 큰 쪽으로 고정**(두 페이지를 늘 함께 잰다 — `beyondViewportPageCount`) · 부제 자리도 두 부제 중 긴 쪽만큼 미리 잡는다. 스와이프해도 시트 높이가 튀지 않고, 아래 빈 공간이 생기지 않는다. 디자인 변경 없음(명세 보강)
  - 접근성: 시트가 열리면 포커스가 시트 안으로, 닫으면 진입점으로 돌아간다(M3 `ModalBottomSheet` 기본 — §10 Modal Dialog Focus). 시트 바깥 어둡게(scrim)는 M3 기본값 그대로, 라이트·다크에서 실기기 확인.
- 본문 모양: 절 제목 bold14 · 규칙 줄 = 아이콘 16 + medium14(아이콘: 이김 `CheckCircle` `success` · 짐 `Cancel` `error` · 무승부 `HorizontalRule` `text.primary` — 지금 `ChallengeOutcomePill` 과 같은 아이콘) · **예시 칸** = 배경 `background.cardSub` r12 패딩 12·10, 왼쪽 상황 medium12 `text.secondary` / 오른쪽 결과 bold12 `text.primary` · 절 사이 24 · 맨 아래 구분선 + 각주.

### 9-3. 문구 전문 (앱 상수 — 해요체)

규칙 정본: group-challenge G1·G4·G16·G22·G29 · point-bet P8·P9·P10·P11(현행). point-ledger L4·L5 는 구현 전 — 바뀌면 이 표를 함께 고친다.

| 절 | 보이는 조건 | 문구 | 근거 |
|---|---|---|---|
| 시트 제목 · 부제 | 텍스트 내기 | `이기고 지는 규칙` / `마감까지 미션을 인증했는지로 정해져요.` | G1 |
| 시트 제목 · 부제 | 포인트 내기 | `이 챌린지의 규칙` / 1페이지 `마감까지 미션을 인증했는지로 정해져요.` · 2페이지 `포인트 내기는 이기거나 비긴 사람이 판돈을 나눠 가져요.` | G1·P8 |
| 탭 · 다음 버튼 | 포인트 내기 | `이기고 지는 규칙` · `포인트 분배 규칙` / 1페이지 끝 `다음 · 포인트 분배 규칙` | — |
| **1페이지** | | | |
| 누가 이기나요 | 항상 | `인증한 사람은 이겨요.` · `인증하지 못한 사람은 져요.` · `모두 인증하면 무승부예요.` · `아무도 인증하지 못하면 모두 져요.` | G1 |
| ↳ 예시 | 1:1 | `나 인증 · 상대 못 함` → `내가 이겨요` · `둘 다 인증` → `무승부예요` | G1·G2 |
| ↳ 예시 | 그룹 | `5명 중 3명 인증` → `3명이 이기고 2명이 져요` + `꼴찌 한 명만 지는 게 아니에요. 인증한 사람은 모두 이기고, 못 한 사람은 모두 져요.` | G1 |
| 인증 사진은 AI가 확인해요 | 항상(🔸 사용자 2026-12-14) | `마감 뒤 AI가 인증 사진이 미션과 맞는지 확인해요.` · `미션과 맞지 않는 사진은 인증으로 인정되지 않아요.` · `인정되지 않으면 챌린지 상세에서 이유를 볼 수 있어요.` — 아이콘 `ImageSearch` `icon.point` / `Cancel` `error` / `Info` `icon.secondary`. 항상 노출(§7-⑨ 판정됨) | ai-verification(자정 배치 VLM 판별 · 반려 = `FAILED` + 사진 + `aiReason`) |
| 🔴 | ⬇ 폐기 (2026-12-14 사용자 — 기권은 한 줄만, 예시 삭제 · `누가 거절하면` 절 삭제) | | |
| 기권하면 | 1:1 | `한 명이 기권` → `기권한 사람이 지고 상대가 바로 이겨요` | G4(N=2) |
| 기권하면 | 그룹 | `기권한 사람만 바로 져요. 나머지는 계속해요.` · `남은 사람이 1명` → `그 사람이 바로 이겨요` · `남은 사람이 2명 이상` → `남은 사람끼리 위 규칙대로 (기권한 사람은 져요)` | G4·G16 |
| 누가 거절하면 | 그룹 | `시작 전에 누가 거절해도 남은 사람끼리 진행해요(최소 2명).` | G29 |
| 🔴 | ⬇ 폐기 (2026-12-14 사용자 — 1:1 에선 사실과 다름: 1:1 기권 = 상대 즉시 승·종료) | | |
| **기권하면(현행)** | 항상(1:1·그룹 같음) | **`기권한 사람만 바로 져요. 나머지는 계속해요.`** — 예시 없음 | G4·G16 |
| **기권하면(확정)** | 항상(1:1·그룹 공통 한 줄) | **`기권한 사람은 바로 져요. 1:1이면 상대가 바로 이겨요.`** — 예시 없음 | G4·G16 |
| 내기는(1페이지 끝) | 텍스트 | `진 사람이 이긴 사람에게 내기를 해요.` · `무승부 · 모두 짐` → `주고받지 않아요` | G1·G22 |
| **2페이지**(포인트만) | | | |
| 판돈은 | 포인트 | `모두 같은 포인트를 걸고, 서명하면 바로 빠져요. 모인 포인트가 판돈이에요.` | P5·P6 |
| 누가 받나요 | 포인트 | `이기거나 비긴 사람이 판돈을 똑같이 나눠 가져요.` · `받을 사람이 없으면(모두 졌으면) 판돈은 사라져요.` · `기권하면 건 포인트를 돌려받지 못해요.` | P8·P10 |
| 예시 제목 | 포인트 | `예시 · 1인당 10,000 포인트` | §7-⑦ |
| ↳ 예시 | 포인트 1:1 | `내가 이김` → `판돈 20,000을 내가 받아요` · `무승부` → `각자 10,000씩 돌려받아요` · `상대가 기권` → `판돈 20,000을 내가 받아요` · `둘 다 못 함` → `판돈 20,000이 사라져요` | P8·P10·P11 |
| ↳ 예시 | 포인트 그룹 | `4명 · 3명 이기고 1명 짐` → `판돈 40,000 → 3명이 13,333씩` · `1명 기권 · 남은 3명 모두 인증(무승부)` → `판돈 40,000 → 3명이 나눠요` · `4명 모두 못 함` → `판돈 40,000이 사라져요` | P8·P11 |
| 🔴 | ⬇ 폐기 (2026-12-14 사용자 지시 — 앱 `RULES_POINT_GROUP_EXAMPLE_NOTE` 삭제. P9 는 서버 규칙으로 그대로, 화면 설명에서만 뺀다) | | |
| ↳ 나머지 안내(삭제됨) | 포인트 그룹 | `나누고 남는 포인트(예: 1)는 받는 사람 중 맨 앞 사람(신청자부터 초대한 순서)이 받아요.` | P9 |
| 각주 | 각 페이지 끝 | `실제 결과와 받는 포인트는 마감 뒤 판정에서 정해져요.` | 판정은 서버 값만 |

- 🔴 이 창은 **설명**이다 — 앱이 이 문장으로 승패·지급을 다시 계산하지 않는다(상세의 결과·받은 포인트는 지금처럼 서버 `outcome`·`payout`).
- 텍스트 + 그룹 + 무승부·기권자(G22)는 `무승부 · 모두 짐 → 주고받지 않아요` 한 줄이 덮는다. 포인트의 P11(기권자 몫을 남은 무승부자가 나눔)은 그룹 예시 2번째 줄.

### 9-4. Lovable 프리뷰

- 만들기 `/challenge-new` → 친구 → 미션 → 내기 → 마감 → **계약서 단계** — 카드 안 서명란 위 `이기고 지는 규칙 보기`(친구 2명 이상 고르면 그룹 문구). **포인트 내기면 탭 2개(① 이기고 지는 규칙 ② 포인트 분배 규칙) — 탭을 누르거나 가로로 밀어 넘긴다**, 텍스트 내기면 탭 없이 1페이지.
- 상세 `/challenge-detail`(A·B) — 계약서 아래 같은 진입점. 인원·내기 스위치로 4가지 조합을 본다. (현행은 옛 그림 그대로 — R1 미적용)
- 수락 `/oath` — 계약서 카드 아래(R1 적용).

---

## 10. 스킬 적용 기록 (ui-ux-pro-max — 2026-12-14, 사용자 지시 "디자인을 그릴 때 항상 ui-ux-pro-max 사용")

대상: 이 문서의 A·B(§4·§5)·R1(§8)·R2 규칙 창(§9). 실행 위치 `.claude/skills/ui-ux-pro-max/scripts/search.py`.

### 10-1. 실행한 쿼리 (원문 그대로)

| # | 쿼리 | 결과 |
|---|---|---|
| 1 | `"sticky bottom cta safe area" --domain ux` | 3건 — Sticky Navigation(Web) · Focus Appearance · Safe Map Popup Content |
| 2 | `"collapsible card accordion expand" --domain ux` | **0건** |
| 3 | `"bottom sheet dismiss" --domain ux` | **0건** |
| 4 | `"pager tabs swipe indicator" --domain ux` | 1건 — Focus States |
| 5 | `"countdown timer status" --domain ux` | 3건 — Submit Feedback · Persistent Error Messages · **Contextual Live Badge Updates** |
| 6 | `"list row expand inline" --domain ux` | 3건 — Inline Validation · Error Placement · Map Text Alternative(모두 폼·지도 — 관련 없음) |
| 7 | `"primary action single" --domain ux` | 1건 — **Dragging Movements** |
| 8 | `"accordion disclosure" --domain ux`(2번 다시) | **0건** |
| 9 | `"modal dialog" --domain ux`(3번 다시) | 3건 — **Modal Dialog Focus** · Focus States · Unsaved Changes Warning |
| 10 | `"carousel" --domain ux` | **0건** |
| 11 | `"tabs navigation" --domain ux` | 3건 — Sticky Navigation · Keyboard Navigation · Breadcrumbs(Web) |
| 12 | `"swipe gesture" --domain ux` | 2건 — **Gesture Conflicts**(Mobile) · Map Keyboard and Non-Drag Navigation |
| 13 | `"progressive disclosure" --domain ux` | 1건 — Heading Line Balance(관련 없음) |
| 14 | `"touch target size" --domain ux` | 3건 — **Touch Target Size** · Target Size (Minimum)(Web) · **Touch Spacing** |
| 15 | `"loading button" --domain ux` | 3건 — Submit Button Not Pre-Disabled · Back Button · **Loading Indicators** |
| 16 | `"content hierarchy" --domain ux` | 3건 — Breadcrumbs · Heading Hierarchy · **Font Size Scale** |
| 17 | `"reduced motion animation" --domain ux` | 3건 — **Reduced Motion** · **Excessive Motion** · Duration Timing |
| 18 | `"bottom sheet pager tabs" --stack react` | **0건** |
| 19 | `"sticky bottom bar lazy list" --stack react` | 3건 — Lazy load components · Generics for reusable components · **Use keys properly** |
| 20 | `"expand collapse animation" --stack react` | **0건** |
| 21 | `"bottom sheet pager tabs" --stack jetpack-compose` | **0건** |
| 22 | `"sticky bottom bar lazy list" --stack jetpack-compose` | 3건 — **Prefer LazyColumn over Column scroll** · **Use key in Lazy** · Avoid mutable collections |
| 23 | `"expand collapse animation" --stack jetpack-compose` | 3건 — **Avoid animation logic in VM** · **Compose animation APIs (AnimatedVisibility)** · remember only UI state |

- 시트·접기·캐러셀에 대한 직접 규칙은 이 데이터에 없다(0건) — 지어내지 않고, 가까운 규칙(모달 포커스·제스처 충돌·드래그 대안)으로 판단했다.

### 10-2. 채택한 규칙 → 반영 위치

| 규칙(출처) | 반영 |
|---|---|
| **Dragging Movements**(ux #7) — 드래그만으로 하게 하지 말고 버튼을 둔다 · pro-rules "Dragging and swipe-only interactions have button alternatives" | 규칙 창 2페이지를 **글자 탭이 주 수단**, 스와이프는 보조 + 1페이지 끝 `다음` 버튼(§9-2) |
| **Gesture Conflicts**(ux #12, Mobile) — 본문 가로 스와이프 피하기 · pro-rules "Gesture conflict prevention — one primary gesture per region" | 스와이프는 가로 이동이 세로보다 클 때만(시트 세로 끌어내리기와 분리) · 점 표시 대신 탭(§9-2). 상세 압축 행은 **탭만**(스와이프 동작 없음, §4-4) |
| **Modal Dialog Focus**(ux #9) | 시트 열면 포커스 안으로, 닫으면 진입점으로(M3 기본, §9-2) |
| **Contextual Live Badge Updates**(ux #5) — 숫자를 매번 읽게 하지 말 것 | 진행 중 히어로 `남은 시간` 에 `liveRegion` 없음, 상태 칩만 바뀔 때 읽힘(§4-2) |
| **Reduced Motion · Excessive Motion**(ux #17) | 계약서 접기·탭 전환은 "애니메이션 줄이기" 면 즉시(§4-3·§9-2). 한 화면 움직임은 펼침 하나 |
| **Touch Target Size · Touch Spacing**(ux #14) · pro-rules Touch target minimum | 탭 48 · 행 최소 56 · 진입점 글자 버튼 48 · 하단 바 버튼 52 · 이웃 간격 8 이상(§4·§9) — 0단계 규칙과 같음 |
| **Loading Indicators**(ux #15) | 지금 시작·인증하기 = `LoadingIconButton`(진행 중 스피너), 기권은 다이얼로그 뒤 `enabled=false`(§4-5) |
| **Prefer LazyColumn over Column scroll · Use key in Lazy**(compose #22) | A 화면 본문을 `LazyColumn` + 블록 key 로(§4-1 — 지금 `verticalScroll`) |
| **Avoid animation logic in VM · AnimatedVisibility**(compose #23) | 접기·행 펼침은 UI 의 `AnimatedVisibility`, 펼침 상태는 `remember`(화면 상태 — VM 아님)(§4-3·§4-4) |
| **Use keys properly**(react #19) | Lovable 목록은 `userId` key(이미 적용) |
| pro-rules **Contextual Semantics** — 펼침 상태 전달 | 접힌 계약서·사진 행에 펼침/접힘 상태(`stateDescription` / `aria-expanded`)(§4-3·§4-4) |
| pro-rules **Disabled state clarity** · 스킬 §3-7 | 사진 없는 행은 눌리지 않고 chevron·눌림 효과 없음(§4-4) |

### 10-3. 채택하지 않은 규칙 (이유)

| 규칙 | 이유 |
|---|---|
| Sticky Navigation "body padding-top = nav 높이"(ux #1·#11, Web) | 웹 문서용. 앱은 하단 바 높이만큼 아래 여백(`onSizeChanged`)으로 같은 목적을 이미 지킨다 |
| Breadcrumbs · Keyboard Navigation · Focus Appearance(AAA)(Web) | 모바일 앱 2단 깊이 화면 — 해당 없음 |
| Submit Button Not Pre-Disabled(ux #15) | 폼 제출 규칙. 상세의 주 버튼 활성 조건은 서버·앱 규칙(지금 시작 = `canStartNow` 등)이 정한다 — 이 스킬·PM 결정이 이긴다 |
| Persistent Error Messages · Inline Validation · Error Placement | 이 화면에 입력 폼이 없다 |
| Lazy load components · Generics(react #19) | Lovable 프리뷰 구현 세부 — 디자인 명세와 무관 |
| Avoid mutable collections(compose #22) | 모바일 구현 세부 — 지금 코드 규칙(stable 도메인 모델)을 따른다 |
| Font Size Scale(ux #16) | 앱 글자 슬롯이 이미 정해져 있다(디자인 시스템 확정) — 새 크기를 만들지 않았다 |

### 10-4. Pre-Delivery Checklist (`references/pro-rules.md`) — A·규칙 창 기준

| 영역 | 항목 | 결과 |
|---|---|---|
| Process | 관련 검색만 실행 · Quick Reference 최종 확인 | ✅(§10-1) |
| | 375px · 가로 화면 | ✅ 360·375·430 세로 확인(§2-2) · ⚠️ 가로 화면은 앱이 세로 고정 — 해당 없음(모바일 확인) |
| | 애니메이션 줄이기 · 큰 글자 | ⚠️ 명세 반영(§4-3·§9-2) — 큰 글자 1.3·2배는 **실기기 확인**(히어로 bold30, 탭 2칸 글자) |
| | 다크 대비 따로 | ✅ 확정 팔레트 B(design-system-refresh §T8, 30/30) — 새 색 없음 |
| | 터치 48 · 안전 영역 | ✅ 탭 48 · 행 56 · 하단 바 `navigationBarsPadding`(공용 바) |
| Visual | 이모지를 아이콘으로 쓰지 않음 | ✅ 규칙 창 목록 = 아이콘(이모지 → 아이콘 교체). 제목·결과 문구의 이모지는 스킬 §2 허용 |
| | 아이콘 한 가족 · 눌림이 레이아웃을 흔들지 않음 · 시멘틱 토큰 | ✅ Material Icons · 펼침은 아래로만 늘어남 · 토큰만 |
| Interaction | 눌림 피드백 · 비활성 명확 · 읽기 순서 = 보이는 순서 | ✅ 리플 · 사진 없는 행은 비활성(눌림 없음) · 히어로 → 계약서 → 나 → 남 순 |
| | 제스처 충돌 없음 | ✅ 시트 세로 끌기 / 페이저 가로(조건부) / 행은 탭만 |
| Light/Dark | 본문 4.5:1 · 경계선 보임 · 시트 scrim | ✅ 팔레트 기준 · ⚠️ scrim 은 M3 기본값 — 라이트·다크 실기기 확인 |
| Layout | 안전 영역 · 고정 바에 내용 안 가림 · 4/8 리듬 | ✅ 하단 바 높이 여백 · 간격 16/12/8 |
| | 태블릿 | 해당 없음(앱 폰 전용 — 모바일 확인) |
| Accessibility | 장식 아이콘 숨김 · 의미 아이콘 대체 글 · 펼침 상태 전달 · 색만으로 말하지 않음 | ✅ 칩은 글자+색 · chevron 은 장식(행 버튼이 상태 전달) · 탭 `selected` |
| | 스와이프 전용 금지 | ✅ 탭·다음 버튼 |
| | 고정 바가 포커스를 가리지 않음 | ✅ 본문 아래 여백 = 바 높이 |
| | 자동 회전 콘텐츠 | 해당 없음(페이저 자동 넘김 없음) |

### 10-4b. 추가 실행 (2026-12-14, 구현 후 확인 §12)

| 쿼리 | 결과 | 반영 |
|---|---|---|
| `"heading screen reader navigation" --domain ux` | Heading Hierarchy(Web, Medium) · Screen Reader(All, Medium) · Focusable Error Summary(Web) | Screen Reader → §12-6 섹션 제목에 `heading()`. Heading Hierarchy(h1~h6 순서)는 웹 규칙이라 단계 구분 없이 heading 하나만 |
| `"reduced motion animation" --domain ux`(재실행) | Reduced Motion(All, **High**) · Excessive Motion(All, High) · Duration Timing | §12-4 — 이번 화면은 정보 손실 0 이라 허용, 출시 전 공용 처리 백로그 |

### 10-5. 이 기록으로 바뀐 명세

§4-1 `LazyColumn` · §4-2 남은 시간 `liveRegion` 없음 · §4-3 움직임 행(줄이기 설정) · §9-2 2페이지 넘기기(탭 주 · 스와이프 보조 · 점 없음 · 다음 버튼) · §7-⑥ 보강 · §7-⑧ 신설.

---

## 11. 모바일 작업 요약 (확정본 — 구현 순서 제안)

| 묶음 | 내용 | 근거 절 | 회귀 확인 |
|---|---|---|---|
| **M1 공용 부품** | DS `ChallengeBottomSheet`(신규) · DS `ChallengePill` 크기 옵션 `Large` · DS `ChallengeTextButton` `leadingIcon` 인자 · core:ui `ChallengeRulesSheet`(+ `ChallengeRulesText.kt` 문구 상수, 2페이지 `SecondaryTabRow`+`HorizontalPager` / 텍스트 1페이지) | §4-6 · §9 | 각 `@ThemePreviews`(다크·라이트) · 시트 포커스·닫기 |
| **M2 R1 계약서 행 제거 + 규칙 진입점** | `ContractCard` 의 `rejectRuleLabel`·`ruleSentence`·`settlementSentence` 와 상수 삭제 → 호출 3곳(만들기 `OathScreen` · 수락 `OathFormScreen` · 상세 `OathSummaryCard`) 정리 · 각 계약서 바로 아래 `이기고 지는 규칙 보기` → `ChallengeRulesSheet(isGroup, isPointBet)` | §8 · §9-1 | 만들기 5단계 · 수락 서명 흐름(서명란 위치·높이 360×640) |
| **M3 상세 A 구조** | 본문 `LazyColumn` + 블록 key · 히어로(대기·진행 중 신규, 완료는 `VsHeaderCard` 그대로) · `ContractFoldCard`(신규) · 내 `MissionCard`(CTA 슬롯 → 바) · `ParticipantRowsCard`(신규 — 대기에선 `ParticipationCard` 대체) · `ChallengeBottomCtaBar` 주 버튼(지금 시작 / 인증하기 / 다시 찍기 Outlined) · 기권 맨 아래 | §4-1~§4-5 | 상태 13행(§1) 각각 Preview — 🔸 포인트 내기 Preview 추가(지금 `Bet.Text` 고정, §1 문제 14) |
| **M4 표시 규칙** | 대기 헤드라인 = `시작 전` + 절대 마감(§7-②) · 마감 지남이면 바·기권 숨김(§7-③) · 그룹 진행 중 내 기권 = 칩 `기권했어요`, 결과는 판정 완료 때(§7-④) · 남은 시간 `liveRegion` 없음 · 접기·펼침 줄이기 설정 | §7 · §10 | ViewModel/State 테스트: 대기 헤드라인, `now ≥ deadline` 에서 바·기권 없음, 그룹 기권 진행 중 표시 |
| **M5 문구·접근성** | 기권 다이얼로그 `상대가 이겨요. 되돌릴 수 없어요.` · 사진 `contentDescription` · `pot ?: 0L` 제거 · 다시 찍기 상태의 내 `aiReason` 표시 | §4-7 · §4-4 | grep(해요체) · TalkBack 1회 |

- 순서: M1 → M2(만들기·수락까지 영향 — 먼저 넣고 실기기) → M3 → M4 → M5. 서버 D2(마감 뒤 기권 차단)는 서버 세션 — 앱 M4 와 독립.
- 바뀌지 않는 동작 규칙은 §3 끝 목록 그대로(인증·다시 찍기·기권·지금 시작 조건, 그룹 규칙, 결과·정산 서버 값).

---

## 12. 구현 후 디자인 확인 (mobile-report 🔸, 2026-12-14)

| # | 모바일 판단 | 디자인 | 근거 |
|---|---|---|---|
| 1 | 그룹 대기 라벨 `시작 전 · {n}명이 함께해요`(1:1 은 `시작 전 · 나 vs {닉}`) — `시작 전` 을 둘 다에 | ✅ **확인됨** | §4-2 의 뜻(시작 전임을 먼저 말한다)과 같다. Lovable `HeroA` 도 같은 모양 |
| 2 | 마감 지남·판정 대기 히어로에 `남은 시간` 캡션 없이 `판정 대기 중` 만 | ✅ **확인됨** | 남은 시간이 0 인데 "남은 시간" 캡션을 두면 모순. §4-2 "값 자리에 판정 대기 중" 의 의도 그대로 |
| 3 | 규칙 진입점이 별도 item 이라 계약서와 간격 16(만들기·수락은 4) | 🔸 **바꾼다 → 4** | 진입점은 계약서에 딸린 링크다 — 16 이면 다음 블록처럼 떨어져 보인다. **`ContractFoldCard` 와 진입점을 한 item(`Column { 카드; 4dp; 진입점 }`)으로 묶어** 만들기·수락과 같은 4 로. (§4-1 의 "item 규칙 진입점" 을 이것으로 정정) |
| 4 | "애니메이션 줄이기" 를 따로 구현하지 않음 — Android 는 시스템 배율을 따르고 iOS Reduce Motion 은 미반영 | ✅ **이번 feature 는 허용** + 🔸 **백로그 등재** | 이 화면의 움직임은 작은 펼침·chevron 회전·탭 전환뿐이고 정보는 글자·색으로도 전달된다(움직임이 꺼져도 잃는 정보 0). 다만 ux "Reduced Motion" 은 Severity High(Platform All) — **출시 전** 공용 `rememberReduceMotion()`(iOS `UIAccessibility.isReduceMotionEnabled` / Android 애니메이션 배율 0)을 만들어 상세 펼침·규칙 창 페이저·**포인트 걸기 흔들림(challenge-create-steps S14)** 에 함께 적용(별건) |
| 5 | 칩 아이콘(Schedule / CheckCircle / Cancel / Flag)·히어로 마감 줄 색 `text.secondary` 를 기존 pill 규칙대로 · 규칙 창 2페이지 아이콘(EmojiEvents / Block / Flag)은 Lovable 따름 · 무승부 아이콘 tint `icon.primary` | ✅ **확인됨** | 새 토큰 0, 기존 `VerificationStatusPill`·`ResponseStatusPill` 와 같은 아이콘. Icon 에 `icon.*` 를 쓰는 규칙이 맞다(§9-2 의 `text.primary` 표기를 `icon.primary` 로 정정) |
| 6 | heading semantics 없음 | 🔸 **넣는다(범위 작게)** | 화면낭독기 제목 건너뛰기용. `semantics { heading() }` 를 **섹션 제목에만**: `ParticipantRowsCard` 제목(`참가 현황`·`함께하는 사람`·`상대`) · `GroupResultCard` 제목 · 규칙 창 시트 제목과 절 제목(`누가 이기나요` 등). 히어로 값(남은 시간·서명 n/m)은 제목이 아니라 넣지 않는다. 접힌 계약서 행은 버튼이라 넣지 않는다 |

- 모바일 리포트 8(화면에서 안 쓰는 상태 값 2개)은 pm 판단 대상. 리포트 7 은 아래 §12-1 로 정의했다(pm 확인 2026-12-14: 파기·만료 챌린지도 상세에 온다 — group-challenge api-contract §2 열람 권한 "참가자 행이 있는 사람(거절자 포함)", 거절 알림 탭도 상세로).


### 12-1. 파기(`REJECTED`)·만료(`EXPIRED`) 챌린지 상세 (2026-12-14)

**언제 오나**(서버 사실): 파기 = 1:1 상대 거절 / 그룹은 모두 응답했는데 서명 2명 미만(G29 — 한 명 거절로는 깨지지 않는다, api-contract §0.5). 만료 = 시작 전(`PENDING`) 그대로 마감이 지남(challenge-result). 둘 다 **시작되지 않은 챌린지** — 인증·판정·결과 없음. 포인트 내기면 **서명해서 묶인 사람 전원 환불**(point-bet P13), 거절·무응답한 사람은 애초에 빠진 포인트가 없다.

**히어로**(`heroPhase` 에 `CANCELLED`·`EXPIRED` 를 추가 — 지금은 마지막 분기 "판정 대기" 로 떨어진다):

| 상태 | 보는 사람 | 위 라벨 | 큰 줄(bold20 `text.primary`) | 아래 줄(medium14 `text.secondary`) |
|---|---|---|---|---|
| 파기 · 1:1 | 신청자 | `시작되지 않은 도전장 · 나 vs {닉}` | `{닉}님이 도전장을 거절했어요` | `챌린지가 시작되지 않았어요.` |
| 파기 · 1:1 | 거절한 나 | 같음 | `도전장을 거절했어요` | 같음 |
| 파기 · 그룹 | 누구든 | `시작되지 않은 도전장 · {전체}명` | `함께할 사람이 모이지 않았어요` | `서명한 사람이 2명보다 적어 시작되지 않았어요.` |
| 만료 | 누구든 | 같은 라벨(1:1 `나 vs {닉}` / 그룹 `{전체}명`) | `시작되지 못하고 마감됐어요` | `마감까지 모두 응답하지 않았어요.` |
| 그 밖의 알 수 없는 status | — | `끝난 도전장` | `진행되지 않은 챌린지예요` | (없음) — 아이콘 `Info` |

- **톤: 중립.** 아무도 지지 않았다 — `error` 색·불꽃 그라데이션·결과 배지를 쓰지 않는다. 히어로 위 아이콘 `Block`(파기) / `EventBusy`(만료) 24 `icon.secondary`. 탓하는 말투 없이 사실만(누가 거절했는지는 1:1 에서만 이름으로 — 그룹은 아래 참가자 행이 말한다).
- **환불 줄**(포인트 내기 + **내가 서명했을 때만**): 아래 줄 다음 8 · medium14 `text.secondary` + 숫자 bold14 `text.primary` — **`건 {n} 포인트는 돌려받았어요`**. `n` = 서버 `Bet.Point.amount`(1인당, 서버 값). 거절·무응답한 나는 이 줄 없음(빠진 포인트가 없다). 앱은 환불 금액을 계산하지 않는다 — 규칙(P13)이 "1인당 건 금액 전부" 라 서버의 1인당 금액을 그대로 쓴다.
- 마감 줄: `⏰ 마감 {절대 시각}`(만료는 "언제 끝났나" 라 특히 필요, 파기도 같은 모양으로).
- 1분 갱신·`liveRegion` 없음.

**나머지 블록**

| 블록 | 표시 | 이유 |
|---|---|---|
| 하단 바 | **없음** | 할 수 있는 행동이 없다(인증·기권·지금 시작 모두 시작된 챌린지 전용). §12-1 기록의 Empty States 참고 |
| 기권 | **없음** | 시작 전 |
| 계약서 접기 | **표시**(접힘) — 요약은 포인트면 **`1인당 {n} 포인트`만**(판돈 생략 — 환불돼 의미가 없다), 텍스트면 `진 사람이 {content}` | 무엇을 걸려다 말았는지는 보여 준다. 서명 명단은 펼친 본문에 그대로(서버가 파기 시 본문을 건드리지 않는다, api-contract §2.3) |
| 규칙 보기 진입점 | **숨김** | 판정이 없는 챌린지라 이기고 지는 규칙이 쓸모없다 |
| 내 카드 | **없음** | 시작 전 — 대기 화면과 같다 |
| 참가자 행 | **표시** — 대기 화면과 같은 `참가 현황` + `{서명}/{전체}명 서명` · 응답 칩(서명·대기·거절) · 사진 없음(눌리지 않음) | 그룹 파기는 "누가 서명했고 누가 거절했나" 가 곧 이유다. 만료는 누가 응답하지 않았는지가 이유다 |

**구현 후 확인(mobile 🔸, 2026-12-14)**

| # | 모바일 판단 | 디자인 | 근거 |
|---|---|---|---|
| 1 | 파기·만료에서 그룹 여부를 **전체 참가자 수**(거절자 포함)로 판단 | ✅ **확인됨** | 파기·만료는 거절자를 빼면 2명 미만이 될 수 있다(그룹 파기 = 서명 2명 미만). 이 두 상태의 히어로는 "몇 명짜리 도전장이었나" 를 말하므로 초대 기준 인원이 맞다. 진행·완료 화면의 `isGroupLayout`(거절자 제외)은 그대로 |
| 2 | 알 수 없는 상태 아이콘 = `Block` | 🔸 **`Info` 로** | `Block` 은 파기("막혔다")를 뜻해 알 수 없는 상태에 쓰면 사실보다 많이 말한다. 중립 `Info` 24 `icon.secondary`(문구 `진행되지 않은 챌린지예요` 와 맞춤) — 새 토큰 0 |

### 12-1 스킬 적용 기록 (ui-ux-pro-max)

| 쿼리 | 결과 | 반영 / 불채택 |
|---|---|---|
| `"cancelled status explanation" --domain ux` | Submit Feedback · Contextual Live Badge Updates · Map Symbology(관련 낮음) | 직접 규칙 없음. Live Badge → 히어로에 liveRegion 없음 |
| `"empty state next action" --domain ux` | **Empty States(All, Medium) — "helpful message and action"** · Active State · Deep Linking | 메시지는 채택(무엇이 왜 끝났는지 한 줄 + 이유 한 줄). **행동은 보류** — 후보는 1:1 `다시 걸기`(만들기로, 친구 미리 선택 — 친구 전적의 도전장 보내기와 같은 진입)지만 상세에 없던 새 진입이라 이번 범위 밖. pm 판단 대상으로 남긴다 |
| `"error message tone blame" --domain ux` | Persistent Error Messages · **Actionable Error Messages**(무엇이 일어났고 왜인지) · Clear Errors | 에러가 아니라 상태 안내 — "무엇이(시작되지 않았어요) + 왜(거절·인원 부족·무응답)" 구조만 채택. 탓하는 말투 금지는 스킬 §2 해요체 원칙으로 |

## 변경 이력
| 일시 | 변경 |
|------|------|
| 2026-12-14 | 최초 작성(draft) — 상태별 현재 화면 구성표 13행(코드 파일:줄), 첫 화면 추정(5상태 × 360·430) + Lovable 실측 페이지 높이, 문제 12건 + 불변 규칙, A(상태별 히어로 · 계약서 접기 · 참가자 압축 행 · 하단 고정 주 버튼 · 기권 맨 아래) / B(지금 구조 다듬기) 명세, 장단점, 추천 A, 판정 요청 4건. Lovable `challenge-detail.tsx` A/B/현행 + `내 인증` 스위치 |
| 2026-12-14 | **추가 요구 R1·R2 반영**(spec) — §8 R1(만들기 서명·수락·상세 계약서 카드에서 `거절 시`·`정산` 행 제거, 서버 본문 유지, 인자 정리) · §9 R2 승패 규칙 창(진입점 · DS `ChallengeBottomSheet` · core:ui `ChallengeRulesSheet` · 문구 전문 표 · 규칙 근거 G/P 매핑). §7 판정 ⑤ 서명 화면 규칙 확인 자리 ⑥ 그릇·진입점 ⑦ 고정 예시 추가(1단계 ①~④ 는 그대로). Lovable `RulesSheet.tsx` + 만들기·상세(A/B)·수락에 진입점, R1 행 제거 |
| 2026-12-14 | **ui-ux-pro-max 적용(사용자 지시 — 이후 모든 디자인 필수) + 규칙 창 2페이지** — §10 스킬 적용 기록 신설(쿼리 23개 원문·0건 표기, 채택 12 → 반영 위치, 불채택 7, Pre-Delivery Checklist). 결과 반영: §4-1 `LazyColumn` · §4-2 남은 시간 liveRegion 없음 · §4-3 줄이기 설정 · §9-2 2페이지(글자 탭 주 · 스와이프 보조 · 점 없음 · `다음` 버튼) · §9-3 페이지별 문구 표 재구성(새 문구: 시트 제목 `이 챌린지의 규칙`, 2페이지 부제, 탭 2개, `다음 · 포인트 분배 규칙`, `판돈은`·`누가 받나요`) · §7-⑥ 보강 · **§7-⑧ 텍스트 내기 2페이지(추천 1페이지만)** 신설. Lovable `RulesSheet.tsx` 페이저 |
| 2026-12-14 | **사용자 직접 지시** — 규칙 창 1페이지: `기권하면` 을 `기권한 사람만 바로 져요. 나머지는 계속해요.` 한 줄로(1:1·그룹 같음, 예시 삭제) · `누가 거절하면` 절 삭제 · **`인증 사진은 AI가 확인해요` 절 추가**(누가 이기나요 바로 아래, 3줄 — ai-verification 근거). 옛 행은 폐기 표시. §7-⑨ AI 안내 노출 시점(기능 미점화) 신설 → 판정 9건. Lovable `RulesSheet.tsx` |
| 2026-12-14 | 규칙 창 `기권하면` 문구 정정(사용자 확정, pm 제안) — `기권한 사람은 바로 져요. 1:1이면 상대가 바로 이겨요.`(1:1·그룹 공통, 예시 없음, G4·G16). 직전 문구는 1:1 에서 사실과 달라 폐기 표시. Lovable `RulesSheet.tsx` |
| 2026-12-14 | §7-⑨ 판정됨(사용자) — AI 판별 안내는 **지금 보여 준다**(플래그 없이 항상). §9-3 해당 행 갱신 |
| 2026-12-14 | **확정본** — §7 ①~⑧ 판정됨(사용자 전부 추천안, spec D1) · ③ 서버 사실 반영(인증은 서버가 마감 뒤 차단, 기권은 서버 수정 D2) + §4-5 마감 지남 행 · §5 B 폐기 표시 · §11 모바일 작업 요약(M1 공용 부품 → M2 R1+진입점 → M3 상세 A → M4 표시 규칙 → M5 문구·접근성). Lovable 상세 A 만 남김 |
| 2026-12-14 | §12 구현 후 디자인 확인 — 1·2·5 확인됨, **3 규칙 진입점 간격 16 → 4(계약서와 한 item)**, 4 iOS Reduce Motion 은 이번 허용 + 출시 전 공용 처리 백로그, **6 섹션 제목에 heading() 추가**. §10-4b 스킬 추가 실행 2건 |
| 2026-12-14 | **§12-1 파기·만료 챌린지 상세 정의**(pm 확인 — 상세에 온다) — 히어로 상태 `CANCELLED`·`EXPIRED`(1:1 신청자/거절자 · 그룹 · 만료 · 알 수 없는 값 문구), 중립 톤, 환불 줄 `건 n 포인트는 돌려받았어요`(포인트 + 내가 서명한 경우만, P13), 하단 바·기권·규칙 진입점·내 카드 없음, 계약서 접기(판돈 생략)·참가 현황 행 표시. 스킬 기록 3쿼리(Empty States 행동은 보류 — pm 판단) |
| 2026-12-14 | §12-1 구현 후 확인 — 1 그룹 판단 = 전체 참가자 수 확인됨 · 2 알 수 없는 상태 아이콘 `Block` → `Info` |
| 2026-12-14 | 규칙 창 2페이지 그룹 예시 아래 나머지 포인트 문구 삭제(사용자 직접 지시 — 앱 `RULES_POINT_GROUP_EXAMPLE_NOTE` 삭제에 맞춤). §9-3 폐기 표시, Lovable `RulesSheet.tsx` |
| 2026-12-14 | 접힌 계약서 요약 `1인당 n 포인트 · 판돈 m 포인트` 폐기 → `1인당 n 포인트`만(사용자 직접 지시, 앱 반영·Lovable 동기화) · §9-2 시트 높이 고정 명세 보강(앱 93d3a3a) |
