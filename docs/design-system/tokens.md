# Design Tokens — 맹세(MAENGSE)

- **정본은 앱 소스다**: `challenge-app/core/designsystem/src/commonMain/kotlin/com/lwg/challenge/designsystem/theme/`(`Typography.kt` · `ChallengeColorScheme.kt` · `Color.kt`) + `components/`. 이 문서는 그 값을 읽어 정리한다(2026-12-11, design-system-refresh 3단계 적용 후). Lovable(`oathbound-challenges`)은 프리뷰 — 같은 값으로 맞춰 둔다.
- **테마**: 다크 기본 + 라이트 선택. **글꼴**: Pretendard 하나.
- 각 feature design.md 는 값을 복사하지 말고 이 문서·[colors.md](./colors.md)를 링크한다.

---

## 1. 색

→ **[colors.md](./colors.md)** (시멘틱 토큰 그룹 구조 · 다크/라이트 hex · raw 팔레트 · 브러시 · 사용 규칙).

---

## 2. 타이포그래피 (`ChallengeTheme.typography.<슬롯>`)

### 2.1 글꼴 — Pretendard

| 항목 | 값 |
|---|---|
| 패밀리 | **Pretendard** v1.3.9 — `pretendard()`(`Typography.kt`) |
| 굵기 자산 | Light(300) · Medium(500) · Bold(700) · ExtraBold(800) — `composeResources/font/pretendard_light.otf` · `pretendard_medium.otf` · `pretendard_bold.otf` · `pretendard_extrabold.otf`, 합계 ≈ 6.33MB |
| 라이선스 | SIL Open Font License 1.1 — https://github.com/orioncactus/pretendard · 원문 `core/designsystem/licenses/Pretendard-OFL.txt` |
| 공통 스타일 | `lineHeightStyle = Center + Trim.None` 전 슬롯 공통 |
| Lovable | `--font-family-display: 'Pretendard'`(jsDelivr `pretendard.min.css`) — 앱과 같은 글꼴 |

### 2.2 슬롯 (`Typography.kt` 에서 읽음 — 26개)

| 슬롯 | 크기 / 줄높이(sp) | 굵기 (Pretendard) |
|---|---|---|
| `bold48` | 48 / 48 | ExtraBold 800 |
| `light30` | 30 / 36 | Light 300 |
| `medium30` | 30 / 36 | Medium 500 |
| `bold30` | 30 / 36 | ExtraBold 800 |
| `light24` | 24 / 32 | Light 300 |
| `medium24` | 24 / 32 | Medium 500 |
| `bold24` | 24 / 32 | ExtraBold 800 |
| `light22` | 22 / 30 | Light 300 |
| `medium22` | 22 / 30 | Medium 500 |
| `bold22` | 22 / 30 | ExtraBold 800 |
| `light20` | 20 / 28 | Light 300 |
| `medium20` | 20 / 28 | Medium 500 |
| `bold20` | 20 / 28 | ExtraBold 800 |
| `light18` | 18 / 28 | Light 300 |
| `medium18` | 18 / 28 | Medium 500 |
| `bold18` | 18 / 28 | Bold 700 |
| `light16` | 16 / 24 | Light 300 |
| `medium16` | 16 / 24 | Medium 500 |
| `bold16` | 16 / 24 | Bold 700 |
| `light14` | 14 / 20 | Light 300 |
| `medium14` | 14 / 20 | Medium 500 |
| `bold14` | 14 / 20 | Bold 700 |
| `light12` | 12 / 16 | Light 300 |
| `medium12` | 12 / 16 | Medium 500 |
| `bold12` | 12 / 16 | Bold 700 |
| `medium10` | 10 / 14 | Medium 500 |

- **규칙: `bold20` 이상(20·22·24·30·48)은 ExtraBold**, `bold12~18` 은 Bold. 슬롯 이름은 `bold*` 그대로(굵기만 다르다).
- 미사용 슬롯이 있다(audit §2-3 — light 계열 대부분, `*22` 등). 정리는 별건.
- `medium10`(10sp)은 가독 최소선 — 새 화면에서 늘리지 않는다(audit 🟡). 10sp 라벨이 꼭 필요하면 inline `TextStyle` 을 만들지 말고 이 슬롯을 쓴다.
- **`nonScaledSp` 를 쓰지 않는다** — 글자는 시스템 글자 크기를 따라야 한다(접근성). 고정 높이 컴포넌트는 `heightIn(min = …)` 로(design-system-refresh 0단계 §0-2). `Typography.kt` 의 `nonScaledSp` 확장은 정의만 남아 있고 호출 0.

### 2.3 Lovable 클래스 → 앱 슬롯

| Lovable | px / lineHeight | 앱 슬롯 |
|---|---|---|
| `text-[10px]` | 10 / 14 | `medium10` |
| `text-[11px]` | 11 / — | **`medium12` 로 근사**(11sp 슬롯 만들지 않는다 — 10·11·12 가 눈으로 구분되지 않는다) |
| `text-xs` | 12 / 16 | `light12` · `medium12` · `bold12` |
| `text-sm` | 14 / 20 | `*14` |
| `text-base` | 16 / 24 | `*16` |
| `text-lg` | 18 / 28 | `*18` |
| `text-xl` | 20 / 28 | `*20` |
| `text-2xl` | 24 / 32 | `*24` |
| `text-3xl` · `text-[30px]` | 30 / 36 | `*30` |
| `text-5xl` | 48 / 48 | `bold48` |

| Lovable 굵기 | 앱 굵기 |
|---|---|
| `font-light` · `font-normal` | Light(Regular 자산 없음) |
| `font-medium` · `font-semibold` | Medium |
| `font-bold` | Bold(12~18) / ExtraBold(20 이상 — 슬롯 규칙) |
| `font-extrabold` · `font-black` | ExtraBold |

---

## 3. 간격 · 터치 (design-system-refresh 0단계 §0)

| 규칙 | 값 |
|---|---|
| 간격 리듬 | **4dp 배수**(4·8·12·16·20·24·32). 예외: 라벨 ↔ 입력칸 **6** |
| 화면 좌우 여백 | 20 |
| 터치 영역 | **최소 48dp**. 이웃 터치 요소 사이 8 이상. 보이는 크기를 못 늘리는 작은 아이콘은 레이아웃은 그대로 두고 클릭 영역만 48(T2) |
| 고정 높이 | 글자를 담는 컴포넌트는 `heightIn(min)` — 버튼 하한 48 |
| 비활성 | 배경 원래 색 α0.6 · 글자·아이콘·테두리 α0.4 |

- 간격·라디우스 토큰 객체(`ChallengeSpacing`·`ChallengeShapes`)는 **없다** — 컴포넌트 안에 값으로 둔다. 도입은 별건.

## 4. 라디우스 (지금 컴포넌트가 쓰는 값)

| 값 | 쓰는 곳 |
|---|---|
| 8 | 텍스트 버튼(`ChallengeTextButton`) |
| 10 | 상태 pill(`ChallengePill`) |
| 12 | 버튼(`IconTextButton`·`LoadingIconButton`·`SelectedButton`), 승리 배지 |
| 14 | `NormalButton` |
| 16 | 카드(`ChallengeCardContainer`·`EmptyStateCard`·`ContractCard` 등) |
| 원 | 아바타 일부·캘린더 날짜·화살표 |

## 5. 애니메이션 (Lovable 참고 — 앱은 선택 구현)

| 이름 | duration / timing | 용도 |
|---|---|---|
| `slide-up` | 0.4s ease-out | 화면 진입 시 20px 위로 + opacity |
| `pulse-fire` | 2s ease-in-out ∞ | 불꽃 발광(색 = `point`) |
| `spin-slow` | 20s linear ∞ | 로고 외곽 링 |
| `wiggle` | 1.5s ease-in-out ∞ | 🔥·🐷 흔들림(장난 화면만) |
| `float-*` | 3~6s ∞ | 배경 불꽃 입자 — 저사양 생략 권장 |

- 진지 화면(계약서·서명)엔 움직임을 넣지 않는다(design-system-refresh §T5).

---

## 6. 확인 필요

1. 🔴 ⬇ 폐기 (2026-12-11, 해결) **라이트 테마 여부** → 다크 기본 + 라이트 선택으로 확정(앱 `ThemeMode`, colors.md).
2. **Kakao 눌림 `#FDD835`**: 카카오 가이드에 눌림 스펙이 없다 — 그대로 둔다(브랜드 토큰).
3. 🔴 ⬇ 폐기 (2026-12-11, 해결) **글꼴 불일치(Pretendard ↔ GmarketSans)** → Pretendard 로 통일(design-system-refresh spec T3). GmarketSans 자산 삭제.
4. **Glow 그림자**: Lovable `--shadow-glow` 를 앱에서 그릴지 — 미결(성능).
5. 🔴 ⬇ 폐기 (2026-12-11, 해결) **굵기 매핑(semibold/extrabold/black)** — GmarketSans 3종 한계 → Pretendard ExtraBold 추가로 extrabold·black = ExtraBold.
6. **`*22` 슬롯**: 디자인에 없다 — 호출부 정리 후 제거 검토(audit §2-3 미사용 슬롯과 함께).

---

## 변경 이력

- 🔴 ⬇ 폐기 — 코드 구조로 대체(2026-12-11). 옛 판(2026-04-24 ~ 2026-08-26)은 Lovable `styles.css` 스냅샷(oklch 값)·GmarketSans 기준이었다. 전문은 허브 git 이력.

| 일시 | 변경 |
|------|------|
| 2026-04-24 | 최초 — Lovable styles.css 스냅샷 토큰 카탈로그 |
| 2026-05-04 | 타이포 슬롯 매핑 표, 굵기 매핑(GmarketSans 3종) |
| 2026-05-12 | `medium10` 슬롯 · 10sp 정책 |
| 2026-08-26 | 차트 5색 미사용 확정 · `text-[11px]` → `medium12` 근사 |
| 2026-12-11 | **전면 재작성(design-system-refresh 3단계)** — 앱 코드 기준. 글꼴 Pretendard(4굵기·OFL·`bold20+` ExtraBold), 슬롯 26개 표(코드에서 읽음), `nonScaledSp` 금지·`heightIn` 규칙, 간격·터치 48·비활성 규칙(0단계), 라디우스 실사용 값, 확인 필요 3건 해결 표시 |
