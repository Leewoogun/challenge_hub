# Color Tokens — 맹세(MAENGSE)

- **정본은 앱 소스다**: `challenge-app/core/designsystem/src/commonMain/kotlin/com/lwg/challenge/designsystem/theme/`
  - 시멘틱 토큰 → `ChallengeColorScheme.kt`(그룹 구조, `Dark`/`Light` 두 벌) + `color/*.kt`(그룹 타입)
  - raw 팔레트 → `Color.kt` · 외부 브랜드 → `BrandColors.kt` · 그라데이션 브러시 → `ChallengeBrushes.kt`
  - 이 문서는 위 파일을 **읽어서 만든 표**다(2026-12-11, `feature/UX개선#6` 3단계 적용 후 — 앱 값과 [design-system-refresh design.md §T8-2](../features/design-system-refresh/design.md) 확정 hex **38/38 일치** 확인). 값이 갈리면 앱 소스가 맞다.
- **팔레트**: "인장과 불꽃" — 인주 주홍(`vermilion`) · 먹(`ink`) · 한지(`hanji`) · 돌(`stone`). 결정 근거·대비 계산은 [design-system-refresh design.md §T2~T8](../features/design-system-refresh/design.md).
- **테마**: **다크 기본** + 라이트 선택(마이페이지 "화면 테마", `ThemeMode`). 두 테마 모두 audit 대비표 30행 통과(본문 4.5:1 · 비텍스트 3:1).
- 타이포·간격·라디우스는 [tokens.md](./tokens.md).

---

## 1. 사용 규칙

- 화면 코드는 **`ChallengeTheme.colorScheme.<그룹>.<이름>`** 으로만 색을 쓴다. `Color(0x…)` 직접 사용 0 · `MaterialTheme.colorScheme` 직접 사용 금지(`ChallengeColorScheme.kt` KDoc).
- **`point` 는 채움 전용**(진행 바·강조 배경·인장) — 글자는 `text.point`, 아이콘은 `icon.point`. 주홍 위 글자·아이콘은 `text.onPoint` / `icon.onPoint`.
- 경계선 두 종류: **`line.border`**(카드·입력 경계 — 바탕 대비 3:1 이상, 진하다) / **`line.divider`·`line.dividerSub`**(목록 안 구분선 — 옅다).
- `error` 는 주색과 떨어진 **장미색** — 주 버튼(주홍)과 위험 표시가 같은 빨강으로 보이지 않게.
- 새 색이 필요하면 화면에서 만들지 말고 feature design.md 에 "신규 토큰 제안" 으로 올린다 → 이 문서와 `ChallengeColorScheme` 을 함께 고친다.
- 진지/장난 톤: 계약서·서명 = 먹색 바탕 + 주홍은 서명·확정 자리에만, 그라데이션 없음 / 결과·랭킹·도발 = `brushes.fire` + 큰 숫자(design-system-refresh §T5·§T5-1).

---

## 2. 시멘틱 토큰 (`ChallengeColorScheme`) — 다크 · 라이트

표기: `raw 이름` `hex` (α = 투명도).

### `background`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `background.screen` | `ink1` `#181413` | `hanji4` `#F7F2EC` |
| `background.card` | `ink4` `#221D1B` | `hanji7` `#FFFDFA` |
| `background.cardSub` | `ink7` `#2C2623` | `hanji2` `#EFE7DE` |
| `background.field` | `ink7` `#2C2623` | `hanji2` `#EFE7DE` |

### `text`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `text.primary` | `hanji3` `#F6EFE8` | `ink3` `#1D1714` |
| `text.secondary` | `stone6` `#B5A99F` | `stone2` `#665A51` |
| `text.point` | `vermilion5` `#FF7B66` | `vermilion2` `#A92E23` |
| `text.onPoint` | `hanji6` `#FFF8F2` | `hanji6` `#FFF8F2` |

### `icon`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `icon.primary` | `hanji3` `#F6EFE8` | `ink3` `#1D1714` |
| `icon.secondary` | `stone6` `#B5A99F` | `stone2` `#665A51` |
| `icon.point` | `vermilion4` `#CC3E30` | `vermilion3` `#C73B2E` |
| `icon.onPoint` | `hanji6` `#FFF8F2` | `hanji6` `#FFF8F2` |

### `button`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `button.background` | `vermilion3` `#C73B2E` | `vermilion3` `#C73B2E` |
| `button.text` | `hanji6` `#FFF8F2` | `hanji6` `#FFF8F2` |
| `button.subBackground` | `ink7` `#2C2623` | `hanji2` `#EFE7DE` |
| `button.subText` | `hanji3` `#F6EFE8` | `ink3` `#1D1714` |
| `button.border` | `stone3` `#77695F` | `stone5` `#988A7F` |

### `line`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `line.border` | `stone3` `#77695F` | `stone4` `#958779` |
| `line.divider` | `ink8` `#2E2724` | `hanji1` `#E6DDD3` |
| `line.dividerSub` | `ink6` `#26211E` | `hanji2` `#EFE7DE` |

### `inputField`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `inputField.background` | `ink7` `#2C2623` | `hanji2` `#EFE7DE` |
| `inputField.text` | `hanji3` `#F6EFE8` | `ink3` `#1D1714` |
| `inputField.hint` | `stone6` `#B5A99F` | `stone2` `#665A51` |
| `inputField.cursor` | `vermilion4` `#CC3E30` | `vermilion3` `#C73B2E` |
| `inputField.focusedBorder` | `vermilion4` `#CC3E30` | `vermilion3` `#C73B2E` |

### `gradient`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `gradient.fireStart` | `vermilion3` `#C73B2E` | `vermilion3` `#C73B2E` |
| `gradient.fireEnd` | `vermilion1` `#9F2A20` | `vermilion1` `#9F2A20` |
| `gradient.cardStart` | `ink5` `#241E1C` | `hanji7` `#FFFDFA` |
| `gradient.cardEnd` | `ink2` `#1C1716` | `hanji5` `#F9F4EE` |
| `gradient.glow` | `vermilion4` `#CC3E30` α0.15 | `vermilion3` `#C73B2E` α0.12 |

### `calendar`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `calendar.rangeBackground` | `vermilion4` `#CC3E30` α0.18 | `vermilion3` `#C73B2E` α0.16 |
| `calendar.sundayText` | `rose3` `#FF7E8F` | `rose1` `#B0204F` |
| `calendar.saturdayText` | `blue2` `#93B6FF` | `blue1` `#2D5CC0` |
| `calendar.disabledText` | `stone1` `#5E534C` | `stone7` `#C2B6AB` |

### 단독 슬롯 — `point` · `error` · `success` · `warning`

| 토큰 | 다크 | 라이트 |
|---|---|---|
| `point` | `vermilion4` `#CC3E30` | `vermilion3` `#C73B2E` |
| `error` | `rose2` `#FF6F9A` | `rose1` `#B0204F` |
| `success` | `green2` `#4CC98E` | `green1` `#1C7A50` |
| `warning` | `yellow2` `#EDC65A` | `yellow1` `#8A6300` |

---

## 3. raw 팔레트 (`Color.kt`) — `internal`, 화면 코드에서 직접 쓰지 않는다

| 계열 | 값(어두운 → 밝은) |
|---|---|
| `vermilion` | `vermilion1` `#9F2A20` · `vermilion2` `#A92E23` · `vermilion3` `#C73B2E` · `vermilion4` `#CC3E30` · `vermilion5` `#FF7B66` |
| `rose` | `rose1` `#B0204F` · `rose2` `#FF6F9A` · `rose3` `#FF7E8F` |
| `yellow` | `yellow1` `#8A6300` · `yellow2` `#EDC65A` |
| `green` | `green1` `#1C7A50` · `green2` `#4CC98E` |
| `blue` | `blue1` `#2D5CC0` · `blue2` `#93B6FF` |
| `ink` | `ink1` `#181413` · `ink2` `#1C1716` · `ink3` `#1D1714` · `ink4` `#221D1B` · `ink5` `#241E1C` · `ink6` `#26211E` · `ink7` `#2C2623` · `ink8` `#2E2724` |
| `stone` | `stone1` `#5E534C` · `stone2` `#665A51` · `stone3` `#77695F` · `stone4` `#958779` · `stone5` `#988A7F` · `stone6` `#B5A99F` · `stone7` `#C2B6AB` |
| `hanji` | `hanji1` `#E6DDD3` · `hanji2` `#EFE7DE` · `hanji3` `#F6EFE8` · `hanji4` `#F7F2EC` · `hanji5` `#F9F4EE` · `hanji6` `#FFF8F2` · `hanji7` `#FFFDFA` |

- 계열 안 번호는 **어두운 값 → 밝은 값** 순(`Color.kt` KDoc).

---

## 4. 그라데이션 브러시 (`ChallengeBrushes`) — `ChallengeTheme.brushes.*`

| 브러시 | 정의 | 용도 |
|---|---|---|
| `fire` | `gradient.fireStart → fireEnd`, 135° 선형 | 히어로·승리 배지·랭킹 불꽃. 🔴 **글자 색으로 쓰지 않는다**(다크 `card` 위 `fireEnd` 대비 2.24) — 배경으로 쓰고 위 글자는 `text.onPoint` |
| `card` | `gradient.cardStart → cardEnd`, 135° 선형 | 카드 표면의 옅은 깊이 |
| `glow` | `gradient.glow` → 투명, 원형 | 화면 위쪽 후광 |

## 5. 외부 브랜드 (`BrandColors`)

| 토큰 | hex | 용도 |
|---|---|---|
| `KakaoYellow` | `#FEE500` | 카카오 로그인 버튼 배경 |
| `KakaoYellowPressed` | `#FDD835` | 눌림 |
| `KakaoLabel` | `#191919` | 버튼 글자(노랑 위 13.75:1) |

---

## 6. 이력 (요약)

- 🔴 ⬇ 폐기 — 코드 구조로 대체(2026-12-11). 이 문서의 옛 판(2026-04-30 ~ 2026-05-04)은 Lovable CSS 변수 기준의 **평평한 슬롯**(`primary`·`surface`·`onSurfaceVariant`·`chart1~5` …)과 오렌지·청회 팔레트(`orange1`·`black1~5`·`gray1~7`·`light1~6`)를 적었다. 앱은 그 뒤 그룹 구조(`background.*`·`text.*`…)로 옮겼고, 2026-12-11 팔레트를 "인장과 불꽃" 으로 바꿨다. 옛 표 전문은 허브 git 이력에 있다.

| 일시 | 변경 |
|---|---|
| 2026-04-30 | Lovable 기준 통합 1차(평평한 슬롯) |
| 2026-05-04 | `ChallengeColorScheme` 단일 진입점(`ChallengeExtendedColors` 폐지) |
| 2026-08-26 | 차트 5색 미사용 확정(지금 코드엔 `chart*` 슬롯 없음) |
| 2026-12-11 | **전면 재작성** — 앱 코드 그룹 구조 · "인장과 불꽃" 다크/라이트 확정 hex(design-system-refresh 3단계, audit 대비 30/30) · 사용 규칙(`point` 채움 전용, 경계선 2종, `fire` 글자 금지) |
