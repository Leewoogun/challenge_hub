# Design — point-bet

- **상태**: **확정** (2026-12-10 — §5 판정 P15·P16·P17, §6 잔액 위치 P18, 그룹 거절 규칙 고정 P20/G29). 계약은 [api-contract.md](./api-contract.md) confirmed(최종 수정 2026-12-10 backend-dev — `settlementSentence`·정산 문장 확정·P19·G29) 대조
- **디자인 소스**: `/Users/hwamulman/woogunProject/challenge/challenge-design/oathbound-challenges`
- **참조 route**(전부 기존 route 확장, 신규 route 0): `challenge-new.tsx` · `oath.tsx` · `challenge-detail.tsx` · `mypage.tsx` · `archive.tsx` · `index.tsx`(카드 문구 예시 · 홈 결과 카드)
- **공용 파일(신규)**: `src/lib/point.ts`(내기 타입·표기 함수·서버 응답 흉내 목데이터) · `src/components/PointParts.tsx`(정산 문장 행·잔액 부족 카드). 프리뷰 스위치는 `src/lib/preview.ts` 에 `bet`·`balance` 2키 추가(디자인 아님)
- **스냅샷 일시**: 2026-12-10 (최초 2026-12-01 10:20 · 10:41 홈 결과 카드). Lovable 기준 커밋 `05f2de8` 위 **미커밋**(커밋은 사용자 판단). 앱 참조 기준 `challenge-app` `dccefc6`(읽기만)
- **검증**(2026-12-10 확정 반영 후): `npx tsc --noEmit` 0 errors · 수정·신규 12파일 `eslint` 0 errors/0 warnings · `npx vite build` 성공 · (12-01 기준) 로컬 dev 서버 헤드리스 Chrome 으로 생성(잔액 부족·충분)·맹세(충분·부족)·상세(1:1 승리 / 5명 승패 갈림 / 5명 전원 패배 / 3명 시작 대기)·마이페이지·보관함 육안 확인
- **토큰**: 새 토큰 0. 아래엔 의미 이름만 쓴다 — 값은 [tokens.md](../../design-system/tokens.md) · [colors.md](../../design-system/colors.md). 🔴 타이포는 앱 `Typography.kt` 실재분만(`bold12/14/16/18…`, `medium10/12/14…`) 대조 후 썼다 — `semibold*`·`medium11`·`bold11` 없음
- **기획 정본**: [spec.md](./spec.md) P1~P20 (사용자 확정 — 디자인이 바꾸지 않는다) · 그룹 거절 규칙은 [group-challenge spec](../group-challenge/spec.md) G29

---

## 0. 프리뷰 보는 법 (모바일에 옮기지 않는다)

맹세·상세·생성(step 1) 왼쪽 아래 점선 **"프리뷰"** 버튼 → 패널. 주소로도 줄 수 있다(값은 저장돼 다른 화면에 이어진다):

```
/challenge-new?friend=민수&balance=short      → 친구 선택 후 "포인트 걸기" · 10,000 입력
/oath?size=2&bet=POINT&balance=short
/challenge-detail?size=5&phase=completed&result=mixed&bet=POINT
/challenge-detail?size=5&phase=completed&result=all_lose&bet=POINT
/challenge-detail?size=3&phase=pending&bet=POINT
```

| 키 | 값 | 쓰는 화면 |
|---|---|---|
| `bet` | `POINT`(기본) / `TEXT` | 맹세 · 상세 |
| `balance` | `enough`(1,000,000) / `short`(5,000) | 생성 · 맹세 |
| 그 밖 | `size`·`phase`·`viewer`·`result` — [group-challenge design §0](../group-challenge/design.md) (`rule` 키는 G29 로 삭제) | |

- 목데이터 1인당 금액 = 10,000. 판돈·지급액은 `point.ts` 의 **손으로 적은 표**(`MOCK_POT`·`MOCK_PAYOUT`)다 — 화면 코드엔 분배 계산이 없다.
- 생성 화면은 내기 종류 토글이 화면 안 상태라 패널엔 `balance` 만 있다. 홈·보관함은 포인트 카드가 텍스트 카드와 함께 고정으로 들어 있다.

---

## 1. 원칙 (전 화면)

🔴 ⬇ 폐기 (2026-12-11, challenge-create-steps S10 — 이 화면 한정: 입력 미리보기, 실제 차감은 서버 검증)
1. 🔴 **포인트 숫자는 전부 서버 값을 그린다** — 잔액 `points`(GET /users/me), 1인당 `betPoint`, 판돈 `pot`, 참가자별 `payout`, 보관함 `myPayout`. 앱은 곱하기·나누기·나머지 수령자 추측을 하지 않는다(계약 §0.3). **"남을 잔액(잔액 − 금액)" 미리보기도 그리지 않는다** — 로컬 빼기가 되고, 다른 기기에서 잔액이 바뀌면 틀린다.
   - 허용되는 비교는 하나: **입력 검증용 `잔액 ≥ 금액`**(생성 다음 버튼·맹세 부족 상태, P7). 판정이 아니고 서버도 700/705 로 같은 검사를 한다.
2. 내기는 **둘 중 하나**(P4). 화면은 `Bet.Text(content)` / `Bet.Point(amount)` 하나로 받고, 문구 갈래를 한 곳(표기 함수)에 둔다 — 화면마다 `betType` 분기를 반복하지 않는다(계약 모바일 주의사항과 같다).
3. **텍스트 내기는 지금 화면과 같다.** 포인트일 때만 늘어나는 요소(잔액·판돈·정산 문장·받은 포인트)가 있다.
4. **인원으로 갈래를 만들지 않는다**(group-challenge §1-1) — 1:1 과 그룹이 같은 자리·같은 문구. 그룹 결과 카드(G21)만 원래 3명 이상 전용.
5. **표기**
   | 자리 | 형태 | 예 |
   |---|---|---|
   | 금액(계약서·안내) | 천 단위 쉼표 + ` 포인트` | `10,000 포인트` |
   | 내기 값(계약서 행) | `1인당 ` + 금액 | `1인당 10,000 포인트` — 그룹에서 "10,000 포인트" 만 쓰면 판돈 전체로 읽힌다. 1:1 도 같은 표기 |
   | 카드 내기 띠 | `내기: ` + 금액(1인당 생략 — 띠가 좁다) | `내기: 10,000 포인트` |
   | 받은 포인트 | `+` + 쉼표 숫자, 0 은 부호 없이 `0` | `+20,000` / `0` |
   | 잔액 | 쉼표 숫자(단위는 라벨 `내 포인트` 가 말한다) | `내 포인트 1,000,000` |
   - 조사: `포인트` 는 모음으로 끝난다 → `포인트가`·`포인트를`.
   - 숫자 포맷은 `:core:ui` 에 포맷 함수 1개(천 단위 쉼표)로 — 화면마다 만들지 않는다.
6. 아이콘: Lovable `Coins` ↔ 앱 **`Icons.Filled.Toll`**(icons-extended — 앱이 이미 `WorkspacePremium` 으로 쓰고 있다). 잔액 줄·부족 카드 두 곳에만 쓴다. 판돈·받은 포인트는 기존 내기 띠의 `LocalFireDepartment` 그릇을 그대로 쓴다.

---

## 2. 생성 (`challenge-new.tsx` step 1) — T-D1 — `MissionInputScreen`

> 🔴 **이 절의 생성 화면은 G29 반영 모양이다**(P20 — 같은 배포). step 1 에 `누가 거절하면` 선택 카드가 **없다**(삭제). 순서: 나의 미션 → 내기(토글 + 입력) → 마감 → 다음. step 2 계약서의 `거절 시` 행은 3명 이상이면 **고정 라벨 `남은 사람끼리 진행`** 으로 남는다 — 신청자는 이 화면에서 서명하고, 3명 이상이면 계약서에 규칙 문장이 항상 실린다(서명 = 규칙 동의, G3 근거 유지). 상세는 [group-challenge design](../group-challenge/design.md) §2.2·§2.3(2026-12-10 폐기 표시).

### 2.1 내기 종류 토글
- 위치: `나의 미션` 아래, 지금 `내기 (진 사람이 해야 할 것)` 입력 자리. 라벨 `내기`(medium12 `text.secondary`) + **가로 2칸 선택**(1:1 폭, 간격 8dp):
  | 값 | 라벨 (bold14) |
  |---|---|
  | 🔴 ⬇ 폐기 (2026-12-11, challenge-create-steps S9) — 다음 행의 "(기본)" 은 `POINT` 로 옮겨 가고 순서도 `POINT` → `TEXT`. 금액이 0 에서 시작해 1 이상 입력해야 다음이 켜지므로 모르고 포인트가 걸리는 경로는 없다 | |
  | `TEXT` **(기본)** | `직접 적기` |
  | `POINT` | `포인트 걸기` |
- 컴포넌트: 디자인시스템 `SelectedButton`(가운데 정렬 한 줄 — 이 용도에 딱 맞다) 2개, 선택/비선택 색은 `DeadlineSelector` 와 같다. 아이콘 없음.
- 🔴 ⬇ 폐기 (2026-12-11, challenge-create-steps S9) — 다음 줄의 근거는 뒤집혔다: 기본 = `포인트 걸기`. 금액이 0 에서 시작해 1 이상 입력해야 다음이 켜지므로 모르고 포인트가 걸리는 경로는 없다([challenge-create-steps design §4](../challenge-create-steps/design.md)). 아래는 이력
- 기본 `TEXT` 근거: 텍스트 내기는 지금 동작 그대로여야 한다(spec 시나리오 5). 들어오자마자 포인트가 선택돼 있으면 모르고 포인트를 걸 수 있다.
- 토글을 바꿔도 다른 쪽 입력값은 기억한다(다시 돌아오면 복원). 보낼 때는 고른 쪽만 보낸다(계약 §2 — 반대쪽 필드는 null).

### 2.2 `TEXT` — 지금 그대로
- 토글 아래 8dp 에 기존 `LabeledInputField`(placeholder `예) 커피 사기`, 마이크, `n/100` 카운터). **라벨 줄은 없다** — 위 `내기` 라벨과 토글이 대신한다. 문구 "진 사람이 해야 할 것" 은 placeholder 와 계약서 행(`진 사람이 …`)이 이미 말한다.

### 2.3 `POINT` — 금액 입력 + 잔액
- 토글 아래 8dp:
  - **라벨 줄**: 왼쪽 `1인당 걸 포인트`(medium12 `text.secondary`) · 오른쪽 `내 포인트 {잔액}`(medium12 `text.secondary`, 숫자만 bold12 `text.primary`). → `LabeledInputField.labelEndContent` 자리.
  - **입력칸**: 기존 입력칸 모양, 값 bold14, 오른쪽 안쪽에 단위 `포인트`(medium14 `text.secondary`, 고정 suffix). 마이크·글자 수 카운터 없음.
    - 숫자 키패드, **정수만**(P3). 붙여넣기의 쉼표·공백·글자는 버리고 앞자리 0 은 지운다. 표시는 천 단위 쉼표(입력 중에도). 9자리 상한(표시 폭 보호 — 잔액 1,000,000 시작이라 실사용 영향 없음).
    - placeholder `예) 10,000`.
  - **아래 한 줄**(medium12):
    | 상태 | 문구 | 색 |
    |---|---|---|
    | 기본 | `모두 같은 포인트를 걸어요 · 신청하면 내 포인트에서 바로 빠져요` | `text.secondary` |
    | 금액 > 잔액 | `포인트가 부족해요. 내 포인트까지만 걸 수 있어요` + 입력칸 테두리 `error` 2dp | `error` |
- **다음 버튼 활성**: 미션 유효 + (`TEXT`: 1~100자 / `POINT`: 1 ≤ 금액 ≤ 잔액). 빈칸·0 은 안내 없이 비활성(입력 전 에러를 띄우지 않는다).
- 🔴 **판돈 미리보기(× 인원)는 그리지 않는다** — 판돈은 서버 `pot` 이고, 시작 전엔 서명한 사람만큼만 쌓인다(누가 수락할지 모른다). "이긴 사람이 나눠 가진다" 는 규칙 설명은 계약서 정산 문장(P15, 맹세·상세)이 맡는다.
- 잔액 조회: 생성 화면 진입 시 `GET /users/me`(계약 §1). 조회 실패면 잔액 줄에 `—` 를 두고 상한 검사를 서버(700)에 맡긴다 — 다음 버튼은 금액 ≥ 1 만으로 활성.
- 잔액 0 이어도 `포인트 걸기` 는 고를 수 있다(고르면 무엇이 부족한지 바로 보인다). 비활성 토글은 이유를 말하지 못한다.
- 모바일 메모: `LabeledInputField` 에 `keyboardOptions` 인자가 없다(`keyboardActions` 만) — 숫자 키패드를 쓰려면 인자를 하나 넓히거나 `ChallengeInputField` 를 직접 쓴다. 쉼표 표시는 `VisualTransformation` 으로(상태는 숫자 문자열).

### 2.4 계약서 (step 2) — `ContractCard`
- `내기` 행 값: `TEXT` = 지금 그대로 / `POINT` = `1인당 10,000 포인트`(값 색 `text.point` 그대로).
- 정산 문장은 생성 화면 계약서에 **넣지 않는다** — G24 와 같은 이유: 정식 문장은 서버 한 곳이고, 생성 시점엔 아직 서버 문장(`settlementSentence`)이 없다. 맹세·상세에서만(P15).
- `거절 시` 행(3명 이상): 고정 라벨 `남은 사람끼리 진행`(G29 — 위 머리 상자). 행 순서: 상대/함께하는 사람 → 나의 미션 → 내기 → 마감 → 거절 시.
- 서버 700 `걸 포인트는 정수로 입력해주세요`(P19)는 앱 입력이 정수만 받으므로 정상 경로에선 나오지 않는다 — 기존 700 처리로 충분.
- 서버 700 `포인트가 부족해요`(다른 기기에서 잔액이 줄었을 때): 기존 700 처리(스낵바 + 그 자리 유지)에 맡기고, `/users/me` 를 다시 불러 step 1 로 돌아가면 잔액 줄이 최신값이 되게 한다.
- 신청 성공 후 홈 이동 시 잔액은 다시 조회한 값을 쓴다(계약 §1).

---

## 3. 수락·맹세 (`oath.tsx`) — T-D2 — `OathFormScreen`

### 3.1 계약서 카드
- `내기` 행: `1인당 10,000 포인트`(§1-5).
- **정산 문장 행(P15 확정)**: `거절 시` 문장 행(G3/G29) 바로 아래, **같은 모양** — 라벨 `정산`(medium12 `text.secondary`) 위 / 문장 아래(bold14). 값은 상세 응답 **`settlementSentence`**(계약 §3) 그대로 — **non-null 일 때만** 그린다(`POINT` ⟺ non-null). 본문 파싱·앱 문장 상수 금지. 2명 POINT 는 `거절 시` 행이 없으니 마감 행 아래. → `ContractCard` 에 `settlementSentence: String?` 슬롯(§8).
  - 확정 문장(계약 §3.3, 참고용 — 앱은 받은 값을 그린다): `판돈은 이기거나 비긴 사람이 나눠 갖고, 그런 사람이 없으면 사라진다. 기권하면 건 포인트를 돌려받지 못한다.`

### 3.2 잔액 충분 — CTA 위 한 줄
- `맹세한다` 버튼 바로 위(그룹이면 "아직 n명이 응답하지 않았어…" 안내 아래), 가운데, medium12 `text.secondary`:
  `내 포인트 1,000,000 · 서명하면 10,000 포인트가 바로 빠져요` (P6)
- 남을 잔액은 쓰지 않는다(§1-1).

### 3.3 🔴 잔액 부족 (P7) — 미션·서명·CTA 를 안내 카드로 바꾼다
- 조건: `POINT` 이고 `잔액 < betPoint`. 계약서 카드는 그대로 보인다(무엇에 초대받았는지는 봐야 한다).
- 계약서 카드 아래의 **미션 입력 · 서명 패드 · 안내 · CTA 를 통째로 빼고** 카드 1장:
  - 가운데 정렬. 48dp 둥근 사각(radius 16) `error` 10% 배경 + `Toll` 아이콘 24dp `error`
  - `포인트가 부족해요`(bold16) / `이 맹세엔 10,000 포인트가 필요해요`(medium12 `text.secondary`)
  - 안쪽 `background.cardSub` 박스 2행: `필요한 포인트 ⟷ 10,000`(bold14) · `내 포인트 ⟷ 5,000`(bold14 **`error`**)
  - 맨 아래 `포인트는 챌린지에서 이겨야 늘어나요`(medium12 `text.secondary`) — 획득 경로가 정산뿐(P2)이고 충전이 없다(P14)는 사실. **충전·구매 버튼 없음.**
- 근거: 보낼 수 없는 입력(미션·서명)을 먼저 받으면 서명까지 하고 나서 거부당한다. spec 시나리오 2 "서명 버튼 대신 안내".
- 이 화면에 `거절` 버튼을 **두지 않는다**(P17 확정) — 거절은 지금처럼 홈 받은 도전장 카드에서. (G29 로 그룹 거절 확인 다이얼로그도 없어져 홈 거절은 1:1·그룹 모두 바로 처리된다)
- 서버 705(`포인트가 부족해요` — 생성 700 과 같은 문구, 계약 §4. 다른 기기에서 잔액이 줄었을 때. 앱은 서버 message 를 그대로 띄운다): `/users/me` 를 다시 불러 이 부족 상태로 전환. 입력한 미션·서명은 버린다(어차피 보낼 수 없다).

---

## 4. 상세 (`challenge-detail.tsx`) — T-D2 · T-D3 — `:feature:challenge:detail`

### 4.1 계약서 카드 — `OathSummaryCard`
| 행 | `TEXT` | `POINT` |
|---|---|---|
| 내기 | `진 사람이 치킨 사기`(그대로) | `1인당 10,000 포인트` |
| 판돈 (신규) | 없음 | 시작 대기: 라벨 `지금 판돈 · 서명한 사람 몫` / 진행 중·판정 후: 라벨 `판돈`. 값 `{pot} 포인트`(bold14 `text.point`) |
| 마감 · 거절 시 | 그대로 (`거절 시` = 서버 `ruleSentence`, G29 로 항상 남은 사람끼리 문장) | 그대로 |
| 정산 (신규, P15) | 없음 | 라벨 `정산` + `settlementSentence`(non-null 일 때만, §3.1) |
- 판돈은 서버 `pot` 그대로. 시작 대기에선 서명이 늘면 커지는 값이라 라벨이 그 뜻을 말한다(참가 현황의 `{서명}/{전체}명 서명` 과 같은 구간).
- 행 순서: 내기 → 판돈 → 마감 → 거절 시 → 정산 → 서명자 명단.

### 4.2 헤더 — 받은 포인트 (판정 후, 1:1·그룹 공통)
- 헤드라인(내 결과, `challengeOutcomeVisualOf`) **바로 아래 한 줄**, 가운데: `받은 포인트 ` (medium12 `text.secondary`) + 값 bold12 — `payout > 0` 이면 `+20,000`(`point`), 0 이면 `0`(`text.secondary`).
- 조건: `POINT` 이고 내 `payout != null`(정산 후). 진행 중·시작 대기엔 없다.
- 1:1 과 그룹이 **같은 자리**(§1-4). 1:1 은 G21 결과 카드가 없어 이 한 줄이 유일한 지급 표시다.
- 진 사람에게 "−10,000 잃었어요" 를 쓰지 않는다 — 걸었던 포인트는 서명 때 이미 빠졌고(P6), 이 줄은 *이번에 받은 것* 만 말한다. 지금 "받은 포인트 0" + 헤드라인 "패배" 로 충분하다.
- 기권 안내 줄(`내가 기권했어요` 등)은 이 줄 아래.

### 4.3 그룹 결과 카드 (G21, 3명 이상 · 판정 후) — `GroupResultCard`
- 칸 나누기·아이콘·색은 group-challenge §4.6 그대로(서버 `outcome`). 바뀌는 것 2가지:
  1. **이름 옆 `+금액`**: `payout > 0` 인 사람만 이름(그리고 `기권` 표시) 뒤에 bold12 `point` `+25,000`. 0 인 사람(진 사람·기권자·전원 패배)은 숫자를 붙이지 않는다 — 진 사람 칸이 `0` 으로 도배된다.
     - 🔴 **사람마다 서버 값을 그린다.** 이긴 사람끼리 금액이 다를 수 있다(P9 나머지는 첫 사람 한 명 — 예 5명·3승 `1,668 · 1,666 · 1,666`). "각 15,000" 처럼 한 숫자로 묶지 않는다.
  2. **하단 띠 문구**(`ChallengePenaltyArea` 그릇 그대로):
     | 내기 | 조건 | 문구 |
     |---|---|---|
     | `TEXT` | — | group-challenge §4.6 그대로(`{진 사람들} → {이긴 사람들} · {내기}` / `이긴 사람이 없어 내기를 주고받지 않아요`) |
     | `POINT` | `payout > 0` 인 사람이 있음 | `판돈 50,000 포인트를 나눠 가졌어요` |
     | `POINT` | 아무도 없음(전원 `BOTH_LOSE` ± 기권자) | `받을 사람이 없어 판돈 50,000 포인트가 사라졌어요` |
     - 🔴 포인트 띠는 **"받은 사람이 있나"(payout 값)로만** 고른다 — `outcome` 을 보고 정산 규칙(WIN 또는 DRAW 가 받는다)을 다시 세우지 않는다.
     - G22("무승부+기권자면 주고받지 않는다")는 **텍스트 전용**(P11) — 포인트에선 남은 사람이 기권자 몫까지 받는다. 띠가 payout 만 보므로 자연히 맞는다.
     - "누구 → 누구" 를 포인트 띠에 쓰지 않는다 — 누가 얼마를 받았는지는 바로 위 이름 옆 숫자가 말한다.

### 4.4 그 밖
- 미션 카드·참가 현황·지금 시작: 포인트로 인한 변경 없음(참가 현황 안내·지금 시작 조건의 파기 분기 삭제는 G29 — group-challenge design §4.2·§4.3).
- **기권 다이얼로그(P16 확정)**: `POINT` 면 기존 문구(남은 사람 1명 / 2명+ 두 갈래, group-challenge §4.7) **뒤에 한 문장** `걸었던 포인트는 돌려받지 못해요.` — 예 `기권하면 이 챌린지는 바로 끝나고, 상대가 승리합니다. 되돌릴 수 없어요. 걸었던 포인트는 돌려받지 못해요.` `TEXT` 면 지금 그대로. 문구 선택(`betType`)이지 판정이 아니다.

---

## 5. 판정됨 (2026-12-10 사용자 확정 — 전부 디자인 추천안)

| # | 항목 | 판정 | 반영 |
|---|---|---|---|
| ① | 계약서 본문에 정산 문장 | **넣는다** — P15. 서버 한 곳 렌더(G24 방식), 상세 `settlementSentence`. 최종 문장은 backend 가 계약 §3.3 에 확정(초안 대비 `기권하면 건 포인트를 돌려받지 못한다` — 목적어 보강) | §3.1 · §4.1 |
| ② | 기권 다이얼로그 문구 추가(POINT) | **추가** — P16. `걸었던 포인트는 돌려받지 못해요.` | §4.4 |
| ③ | 잔액 부족 맹세 화면에 거절 버튼 | **두지 않는다** — P17 | §3.3 |
| — | 잔액 노출 위치 | **마이페이지 1곳 상시 + 생성·맹세(거는 순간), 홈 없음** — P18 | §6 |
| — | 그룹 거절 규칙 동시 변경 | **G29 함께 싣는다** — P20. 생성 선택 카드·파기 거절 확인 삭제 | §2 머리 상자 · group-challenge design(폐기 표시) |

---

## 6. 잔액 노출 위치 (T-D3) — 마이페이지 한 곳 + 거는 순간 (P18 확정)

| 자리 | 노출 | 근거 |
|---|---|---|
| **마이페이지** `mypage.tsx` | **늘 보임** — 프로필 카드 바로 아래 별도 줄 | 아래 |
| 생성 step 1 (`POINT`) | 라벨 줄 오른쪽 `내 포인트 n` | 거는 순간 상한을 알아야 한다(§2.3) |
| 맹세 (`POINT`) | CTA 위 한 줄 / 부족 카드 | 서명 = 차감(§3.2·§3.3) |
| 홈 | **두지 않는다** | 상단 StatsBar 는 승패 요약 자리 — 단위가 다른 숫자를 섞지 않는다. 포인트의 용도는 거는 것 하나뿐이고(spec 배경), 거는 화면이 이미 잔액을 보여 준다 |

### 마이페이지 줄 — `:feature:mypage`
- 위치: 프로필 카드(전적) 아래, `계약서 보관함` 메뉴 위. 카드 1장(메뉴 줄과 같은 그릇: `background.card`, radius·패딩 메뉴와 같음).
- 내용: 36dp 아이콘 박스(`background.cardSub` + `Toll` 18dp `point`) · `내 포인트`(bold14) · 오른쪽 숫자 `1,000,000`(bold16 `point`).
- 🔴 **눌리지 않는다, chevron 없음** — 거래 내역 화면은 이번 범위 밖(spec 비범위). 눌리는 척하는 줄을 만들지 않는다(마이페이지 design 의 "준비 중 행 금지" 와 같은 기준).
- 프로필 카드 **안** 에 넣지 않는 이유: 프로필 카드는 전적(승률 분모 규약이 걸린 숫자)만 말한다 — 승·패·무 옆에 포인트를 두면 같은 줄의 숫자가 다른 단위가 된다.
- 데이터: `GET /users/me` `points`. 화면 진입마다 조회(정산은 자정 배치라 앱이 모르는 사이 바뀐다).

| 대안 — **기각**(P18, 2026-12-10) | 장점 | 단점 |
|---|---|---|
| 홈 상단(헤더 오른쪽 칩) | 가장 자주 보는 화면 | 홈 헤더엔 이미 알림 벨 · StatsBar 와 단위 충돌 |
| 마이페이지 프로필 카드 안 | 카드 수 0 증가 | 전적 숫자와 섞임 |

---

## 7. 목록 카드 — 홈 · 보관함 (계약 §7)

- **내기 띠**(`ChallengePenaltyArea` — 홈 진행 중·받은 도전장·시작 대기·보관함 공용): 문구만 바뀐다. `TEXT` = `내기: 커피 사기 ☕`(그대로) / `POINT` = `내기: 10,000 포인트`. 띠 문구 생성은 한 함수(§1-2) — 카드마다 만들지 않는다.
- **보관함** 카드(`:feature:mypage:archive`): `POINT` 면 띠 **오른쪽 끝**에 `받은 포인트 +20,000`(bold12 `point`) / `받은 포인트 0`(bold12 `text.secondary`). 값은 `/history` 의 `myPayout`. 띠 왼쪽 문구는 말줄임(1줄).
  - Lovable: 8월 첫 카드(1:1 승, +20,000) · 둘째 카드(4명 전원 패배, 0).
- **홈 결과 카드**(`status=COMPLETED`, 보관함으로 넘어가기 전): **보관함과 같은 띠 trailing** `받은 포인트 +20,000` / `받은 포인트 0` — 값은 `/active` 의 `myPayout`(계약 §7, mobile 제안 C). 같은 판이 홈에서 보관함으로 옮겨 가도 같은 정보가 같은 자리에 있게 한다.
  - 조건은 **`myPayout != null`** 하나 — 진행 중(정산 전)·텍스트 내기면 null 이라 아무것도 붙지 않는다. 앱이 status·betType 으로 조건을 다시 세우지 않는다.
  - 헤더(`완료`)·인증 pill 등 카드 나머지는 그대로.
- **홈**: 진행 중 1:1 둘째 카드를 포인트 내기로(`내기: 10,000 포인트`), 완료 카드(현우, 1:1 승)를 포인트 내기 + `받은 포인트 +20,000` 으로. 받은 도전장 카드에 잔액 부족 표시는 **하지 않는다** — 카드 목록 응답에 내 잔액이 없고, 판단은 맹세 화면(§3.3)이 한다.
- **친구 전적**(friend-record): 포인트 환산 없음(spec 비범위). 지난·진행 중 카드의 내기 표기만 `betContent` nullable 대응 — `POINT` 면 같은 표기 함수(`10,000 포인트`). Lovable 은 그리지 않았다.

---

## 8. Compose 매핑 요약

| Lovable | 모바일 제안 | 비고 |
|---|---|---|
| `lib/point.ts` `Bet` | `:domain` `sealed interface Bet { Text(content) ; Point(amount: Long) }` | 계약 모바일 주의사항 |
| `formatPoint` · `betValueText` · `betStripText` · `payoutText` | `:core:ui` 표기 함수 묶음 1파일 | 천 단위 쉼표는 여기 한 곳. 🔴 나눗셈·`floor` 없음 |
| `challenge-new` `BetTypeToggle` | `SelectedButton` × 2 (가로 1:1) | `:feature:challenge:create/component/BetTypeToggle` |
| `challenge-new` `BetPointInput` | `LabeledInputField`(+`labelEndContent` 잔액) — 숫자 키패드 위해 `keyboardOptions` 인자 추가 또는 `ChallengeInputField` | suffix `포인트`, 쉼표 `VisualTransformation`, 에러 테두리 `error` |
| `PointParts.SettlementSentenceRow` | `:core:ui ContractCard` 에 `settlementSentence: String?` 슬롯 | `ruleSentence`(G3/G29)와 같은 모양 — P15, 상세 응답 `settlementSentence` 그대로 |
| `challenge-detail` `ForfeitConfirm` 문구 | `:core:ui ConfirmDialog` 메시지만 | P16 — `POINT` 면 끝에 한 문장 |
| `PointParts.InsufficientPointsCard` | `:feature:challenge:oath/component/InsufficientPointsCard` | 아이콘 `Icons.Filled.Toll` |
| 상세 계약서 `판돈` 행 | `OathSummaryCard` 행 추가 | 서버 `pot` |
| 헤더 `받은 포인트` 줄 | `VsHeaderCard`(N명) 헤드라인 아래 슬롯 | 서버 내 `payout` |
| `ResultSplitCard` `+금액` · 포인트 띠 | `GroupResultCard` | 서버 `participants[].payout` |
| 마이페이지 `내 포인트` 줄 | `:feature:mypage` 메뉴 줄 그릇(클릭 없음) | `GET /users/me points` |
| 보관함·홈 결과 카드 띠 `받은 포인트` | `ChallengePenaltyArea` 에 `trailing: String?` 슬롯 | `/history` · `/active` `myPayout` — 두 카드 같은 슬롯 |
| `PreviewPanel` `bet`·`balance` | **옮기지 않는다** | 프리뷰 도구 |

---

## 변경 이력
| 일시 | 변경 |
|------|------|
| 2026-12-01 10:20 | 최초 작성(draft) — T-D1 생성 토글·금액·잔액 / T-D2 맹세 판돈·잔액 부족 카드, 상세 판돈 / T-D3 헤더 받은 포인트·G21 카드 +금액·포인트 띠, 잔액 노출 = 마이페이지 + 거는 순간(홈 없음). 확인 필요 3건(§5). Lovable 6 route 확장 + 신규 `lib/point.ts`·`components/PointParts.tsx` + 프리뷰 키 `bet`·`balance` |
| 2026-12-01 10:41 | challenge-app-18 질의 2건 — confirmed 계약 대조 후 반영. ① §7 홈 결과 카드(COMPLETED)에도 보관함과 같은 띠 trailing `받은 포인트 +n / 0`(`/active myPayout`, 계약 §7 mobile 제안 C) · ② §3.3 705 문구 정정 `포인트가 부족해서 맹세할 수 없어요` → **`포인트가 부족해요`**(계약 §4, 생성 700 과 동일). Lovable: `ChallengeCard.tsx` `myPayout` 슬롯 · `index.tsx` 완료 카드 |
| 2026-12-10 | **확정본** — 사용자 판정 반영: §5 → "판정됨"(① 정산 문장 P15 · ② 기권 문구 P16 · ③ 거절 버튼 없음 P17), §6 잔액 위치 P18 확정(대안 기각 표기). §3.1·§4.1 정산 행 = 상세 `settlementSentence`(non-null 일 때만, 계약 §3 확정 문장) · §4.4 기권 다이얼로그 POINT 한 문장 · §2 머리 상자: 생성 화면은 **G29 반영 모양**(거절 규칙 선택 카드 없음, step 2 `거절 시` 행은 3명 이상 고정 라벨 `남은 사람끼리 진행` 유지) · §2.4 P19 700 메모. Lovable: `challenge-detail.tsx` 기권 문구 · `point.ts` 확정 문장 · G29 반영 7파일(group-challenge design 변경 이력 2026-12-10) |
| 2026-12-11 | §2.1 기본값 `TEXT` 행·근거 줄에 폐기 표시 — challenge-create-steps S9(기본 `포인트 걸기`, 순서 포인트 → 텍스트). 본문은 이력 |
