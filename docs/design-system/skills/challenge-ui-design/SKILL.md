---
name: challenge-ui-design
description: "맹세(challenge) 앱 화면을 설계·수정할 때 반드시 사용한다 — Lovable 프리뷰(src/routes) 작성, PM 허브 design.md 작성, 화면 개선 제안, UI 리뷰. 이 앱의 실제 토큰·글자 스타일·컴포넌트, 해요체 문구, 모바일 레이아웃 원칙, 출시 전 점검표, A/B 프리뷰 → 사용자 판정 절차를 담는다. 🔴 디자인을 그릴 때는 **항상 ui-ux-pro-max 를 함께 실행**하고 그 결과를 design.md 「스킬 적용 기록」에 남긴다(§6). 충돌하면 이 스킬이 이긴다."
---

# 맹세 앱 UI 디자인

이 레포(Lovable `oathbound-challenges`)는 **앱 화면을 미리 그려 사용자가 고르게 하는 프리뷰**다. 정본 화면은 모바일 앱(Compose Multiplatform, `challenge-app`)이고, 여기서 그린 것은 PM 허브 `design.md` 를 거쳐 앱으로 옮겨진다. 그러므로 **앱에 없는 것을 그리지 않는다.**

## 1. 정본은 앱 소스다 — 문서·Lovable 값을 믿지 말고 grep 한다

| 무엇 | 정본 파일 (`/Users/hwamulman/woogunProject/challenge/challenge-app/core/designsystem/src/commonMain/kotlin/com/lwg/challenge/designsystem/`) |
|---|---|
| 색 | `theme/ChallengeColorScheme.kt` + `theme/color/*.kt` — 그룹 구조 `background.*` · `text.*` · `icon.*` · `button.*` · `line.*` · `inputField.*` · `gradient.*` · `calendar.*` + `point` · `error` · `success` · `warning` |
| 글자 | `theme/Typography.kt` — **있는 슬롯만**: `bold12/14/16/18/20/22/24/30/48` · `medium10/12/14/16/18/20/22/24/30` · `light12/14/16/18/20/22/24/30`. 🔴 `semibold*`·`medium11`·`bold11`·`regular*` 은 **없다**(11px → `medium12`) |
| 범용 프리미티브 | `components/` — Button·IconTextButton·SelectedButton(`button/`)·Calendar·Divider·LabeledDivider·InputField·Label·Scaffold·Spacer·ToolTip·TopBar |
| 도메인 공용 | `/Users/hwamulman/woogunProject/challenge/challenge-app/core/ui/src/commonMain/kotlin/com/lwg/challenge/ui/components/` — ContractCard·LabeledInputField·LoadingIconButton·ConfirmDialog·EmptyStateCard·SignerList·각종 Pill 등 |

- **배치 규칙(2026-12-11 사용자)**: 버튼·상단바처럼 가장 작은 단위 → `:core:designsystem`, 카드·바·다이얼로그처럼 조합한 것 → `:core:ui`. 단 designsystem 은 도메인 모델을 못 받는다(그런 건 core:ui). 한 화면 전용은 그 feature 의 `component/`.
- ⚠️ PM 허브 `docs/design-system/colors.md` 는 평평한 슬롯(`primary`·`surface`…)으로 적혀 있어 **현재 코드와 다르다**. 색 이름은 위 소스에서 확인한다.
- Lovable `src/styles.css` 값을 px 그대로 앱 명세로 옮기지 않는다. 명세에는 **앱 토큰 이름**을 쓴다.
- 새 토큰이 필요하면 그리지 말고 design.md 에 "신규 토큰 제안" 으로 올린다.

## 2. 문구 — 해요체

- 앱 화면·서버 에러 문구가 해요체다(서버 message 는 앱이 그대로 띄운다). 안내·버튼·빈 상태·에러 전부 **해요체**.
- 예외: 사용자 본인의 선언(`맹세한다! 🔥`)과 계약서 본문(해라체, 서버 렌더)은 그대로.
- 제목의 이모지(`📜` `😈`)는 브랜드 말투로 허용. 🔴 버튼·내비·상태 같은 **구조 아이콘에는 이모지를 쓰지 않는다**(아이콘 세트 사용).
- 같은 대상은 화면이 달라도 같은 글자로 부른다(예: `내 포인트`, `진 사람이 할 일`). 새 화면 문구는 design.md 에 "기존 → 새" 표로 남긴다.

## 3. 모바일 레이아웃 원칙

1. **한 화면 = 한 결정.** 서로 다른 결정 두 개가 한 스크롤에 있으면 단계를 나눈다(진행 바가 있다).
2. **다음·완료 버튼은 하단 고정.** 키보드가 올라오면 그 위로 올라온다(앱 `ChallengeScaffold` 가 IME 를 반영 — `imePadding` 중복 금지). 고정 바 뒤로 스크롤 내용이 가려지지 않게 하단 여백을 둔다.
3. **입력칸엔 항상 보이는 라벨.** placeholder 만으로 뜻을 전하지 않는다(입력하면 사라진다). 라벨·카운터·안내 한 줄의 모양은 화면 간 하나로.
4. **작은 회색 글씨를 쌓지 않는다.** 보조 문구는 선택한 결과 한 줄로 요약한다.
5. **터치 영역 48dp 이상**, 간격은 4/8dp 리듬.
6. **에러는 그 칸 옆에, 색만으로 말하지 않는다**(문구 + 테두리).
7. **눌리지 않는 것은 눌릴 것처럼 그리지 않는다**(chevron·눌림 효과 금지). 준비 중 행을 만들지 않는다.
8. **숫자 표시는 서버 값**(잔액·판돈·지급액·승률). 화면에서 계산한 값을 그리는 자리를 만들지 않는다. 예외: **사용자 입력의 미리보기**(예: 남는 포인트 = 서버 잔액 − 입력 금액, challenge-create-steps S10) — 실제 값은 서버가 다시 검증한다.

## 4. 작업 절차

0. 🔴 **ui-ux-pro-max 를 반드시 실행한다**(2026-12-11 사용자 지시 — 예외 없음, 작은 수정도). §6 의 필수 실행 목록을 돌리고 결과를 design.md 「스킬 적용 기록」 절에 남긴다. 기록이 없는 design.md 는 확정하지 않는다.
1. **진단**: 요청 화면의 앱 코드(`challenge-app/feature/...`)를 먼저 읽고 문제를 번호로 적는다(위 원칙 + ui-ux-pro-max 결과 기준).
2. **선택지가 갈리면 A/B 프리뷰**: 프리뷰 스위치로 두 안을 그리고, 각 안의 장단을 표로. 결정은 사용자가 한다(pm 경유). 추천안은 하나만, 근거와 함께.
3. **design.md**(PM 허브 `docs/features/{id}/design.md`): 화면별 명세(앱 컴포넌트·토큰 이름), 문구 표, Compose 매핑, 판정 요청(§ 확인 필요), 변경 이력.
4. **프리뷰를 고치면 design.md 를 그 자리에서 맞춘다**(문서가 코드보다 낡는 사고가 반복됐다).
5. 결정이 이전 결정을 뒤집으면 옛 문서의 해당 줄 **바로 앞줄**에 `🔴 ⬇ 폐기 (날짜, 근거)` 를 단다.

## 5. 출시 전 점검표 (design.md 확정 전)

- [ ] 360×640 · 375×667 에서 하단 버튼까지 스크롤 없이 보이는가(단계형 화면) / 스크롤 화면은 고정 바에 내용이 안 가리는가
- [ ] 키보드가 올라온 상태에서 버튼·에러 문구가 보이는가
- [ ] 빈 상태·로딩·에러·잔액 부족 같은 예외 상태를 그렸는가
- [ ] 모든 입력칸에 보이는 라벨이 있는가
- [ ] 쓴 글자 스타일·색 이름이 §1 정본에 **실재**하는가(grep)
- [ ] 문구가 해요체인가(선언·계약서 예외 제외)
- [ ] 같은 역할 요소가 기존 화면과 같은 모양인가(나란히 비교)
- [ ] 터치 영역 48dp · 대비(본문 4.5:1)
- [ ] 화면이 계산한 숫자가 없는가
- [ ] Lovable: `tsc` 0 · `eslint`(바꾼 파일) 0 · `vite build` 성공 · 헤드리스 육안
- [ ] 🔴 ui-ux-pro-max `references/pro-rules.md` Pre-Delivery Checklist 를 돌렸고, 결과(통과·해당 없음·위반과 처리)를 design.md 「스킬 적용 기록」에 남겼는가

## 6. ui-ux-pro-max 와 함께 쓸 때 — 🔴 필수

**필수 실행 목록**(디자인 작업마다):
1. `python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<이번 화면의 관심사 2~5단어>" --domain ux` — 관심사마다 1회 이상(예: 폼이면 `"form label error inline"`, 하단 버튼이면 `"sticky bottom cta safe area"`, 시트면 `"bottom sheet dismiss"`).
2. `--stack react`(Lovable) 와 `--stack jetpack-compose`(앱 매핑) 각 1회 — 이번 화면의 구현 관심사로.
3. `references/pro-rules.md` 의 Pre-Delivery Checklist 를 항목별로 판정.

**design.md 「스킬 적용 기록」 절 형식**: 실행한 쿼리(그대로) · 채택한 규칙(규칙 이름 → 어디에 반영했나) · 채택하지 않은 규칙(이유 — 예: 이 스킬·PM 결정과 충돌) · Pre-Delivery Checklist 결과. 0 건 검색은 0 건이라고 적는다(지어내지 않는다).

- 쓰는 것: `python3 scripts/search.py "<관심사>" --domain ux` (폼·내비·터치 등 UX 규칙), `--stack jetpack-compose` / `--stack react`, `references/pro-rules.md` 점검표.
- 🔴 쓰지 않는 것: `--design-system`(업종별 새 스타일·팔레트·폰트 제안) · `--persist` · `--tokens`. 이 앱은 디자인 시스템이 이미 있다 — 새 팔레트·폰트를 들이지 않는다. 글꼴은 **Pretendard 하나**(Light·Medium·Bold·ExtraBold — `theme/Typography.kt`, 2026-12-11 design-system-refresh 3단계 · 이전 GmarketSans 는 제거됨), 색은 확정안 B "인장과 불꽃"(인주 주홍·먹색·한지 톤 — `theme/Color.kt`). Lovable 도 같은 글꼴·색이다.
- ui-ux-pro-max 의 "이모지를 아이콘으로 쓰지 말라" 는 구조 아이콘에만 적용(§2).
- 충돌하면 이 스킬과 PM 허브 결정(spec·design.md)이 이긴다.
