# 디자인 시스템 재정비 (1단계: 앱 전체 UI/UX 진단)

- **feature-id**: design-system-refresh
- **owner**: pm-lead
- **상태**: in-progress — 1단계 진단 완료([audit.md](./audit.md)) · **0단계 기반 정비 완료**(2026-12-11 — [design.md](./design.md) · [mobile-report.md](./mobile-report.md), 영향 16모듈 Android·iOS 각 496/496, 사용자 실기기 통과) · 다음 = 2단계 톤 결정
- **생성**: 2026-12-11

## 배경 / 문제

앱이 초기라 색·글꼴을 다시 잡아도 된다(사용자 2026-12-11). 다만 무엇을 왜 바꿀지는 **현재 화면 전체를 먼저 진단한 뒤** 정한다(사용자 선택: "진단 → 재정비"). 지금까지 알려진 것:

- 앱 글꼴은 `GmarketSans`(Light/Medium/Bold)인데, 문서(tokens.md·repos.json)와 Lovable 프리뷰는 `Pretendard` — 프리뷰와 실제 앱의 인상이 다르다.
- ~~`Typography` 가 `nonScaledSp` 라 시스템 글자 크기 설정을 무시한다.~~ 🔴 **정정(2026-12-11, audit §2-6)**: 정의만 있고 호출 0 — 글자는 시스템 크기를 따른다. pm 이 정의만 보고 단정한 오류. 실제 위험은 고정 높이 컴포넌트가 큰 글자에서 잘리는 것.
- PM 허브 `colors.md` 는 평평한 슬롯(`primary`·`surface`…)인데 앱은 그룹 구조(`background.*`·`text.*`·`line.*`…).
- 백로그에 쌓인 UI 항목: EmptyState 사본 3개(값이 갈림) · 탭 헤더 `bold18`/`bold20` 불일치 · `IconTextButton` 높이 52dp 고정(폰트 확대 시 잘림 직전) · `ConfirmDialog`↔`PermissionSettingsDialog` 버튼 색 배치 반대 등.
- 바꾸는 비용은 작다: 색 hex 31개가 전부 `Color.kt`·`BrandColors.kt`, 화면은 시멘틱 토큰 778곳(2026-12-11 pm 실측).

## 1단계 — 진단 (이번)

### 범위
앱 전 화면(15개 feature 모듈): 로그인 · 스플래시 · 메인(탭) · 홈 · 친구 목록/검색/전적 · 챌린지 만들기/맹세(수락)/상세/인증 · 알림 · 랭킹 · 마이페이지 · 보관함. + 공용 `:core:designsystem` · `:core:ui`.

### 방법
- 디자인 세션이 `challenge-ui-design` + `ui-ux-pro-max`(`--domain ux`, `pro-rules.md` 점검표)로 **앱 코드(Compose) 기준** 진단. Lovable 은 보조(낡은 화면이 있다).
- 수치로 확인 가능한 것은 수치로: 색 대비(`Color.kt` hex → 본문 4.5:1 · 큰 글자/비텍스트 3:1, 라이트·다크 각각), 터치 영역(48dp), 글자 슬롯 사용 분포, 간격 값 분포(4/8dp 리듬 이탈), 같은 역할 컴포넌트의 사본 수.
- 눈으로 봐야 하는 것은 "실기기 확인 필요" 로 표시(추측으로 판정하지 않는다).

### 산출물
`docs/features/design-system-refresh/audit.md`:
1. 화면별 문제 표 — 화면 · 문제 · 근거(규칙/수치/파일:줄) · 심각도(🔴/🟡/🟢) · 분류(디자인 시스템 / 화면 UX / 문구)
2. 디자인 시스템 공통 진단 — 색(대비표), 글꼴, 글자 슬롯, 간격, 컴포넌트 중복
3. **재정비 범위 제안** — (a) 시스템 값 교체로 풀리는 것 (b) 화면별 수정이 필요한 것 (c) 그대로 둘 것. 2단계(톤 → 후보 A/B/C) 진행 여부와 순서 추천

### 1단계에서 하지 않는 것
- 코드·Lovable 수정 0(진단만)
- 새 팔레트·글꼴 제안(`--design-system`)은 2단계

## 진행 순서 (2026-12-11 사용자 확정 — audit §3 추천 채택)

1. **0단계 — 기반 정비**(톤과 무관): audit (a)3 공용 터치 48dp · (a)4 고정 높이 → `heightIn(min)` · (a)6 공용화(전체 로딩 1개, 상태 pill 1개, 빈 상태 변형, 확인 다이얼로그 사본 삭제, 하단 CTA 바 승격, 주 CTA 한 갈래) · (a)8 탭 헤더 규칙 + (b)1 에러 상태(홈·친구 탭·친구 검색) · (b)2 36dp 행 버튼 → 48 · (b)3 텍스트 버튼 터치 · (b)4 수락 화면 문구 해요체. 디자인이 design.md 로 명세 → 모바일 구현.
2. **2단계 — 톤 결정**: 앱 톤 → `--design-system` 후보 A/B/C(핵심 화면 3개). 통과 조건 = audit §2-1 대비표 전 행 ✅(라이트 포함). 글꼴·슬롯 축소(a7) 포함.
3. **3단계 — 값 교체 + 문서**: `Color.kt`·`Typography.kt`, audit (b) 나머지, `tokens.md`·`colors.md` 코드 구조로 재작성, Lovable 글꼴 맞춤.

- audit (b)5 "되돌릴 수 없는 거절에 확인 단계" 는 정책 판정 — 0단계 범위 밖, 사용자 판정 대기.

## 2단계 — 재정비 (진단 후 사용자 결정)
앱 톤 결정 → `--design-system`(이 feature 한정 허용) 후보 2~3개를 핵심 화면 3개에 A/B/C → 선택 → `Color.kt`·`Typography.kt` 값 교체 + 화면별 수정 → 문서(tokens.md·colors.md) 코드 기준 재작성. 상세는 1단계 결과로 채운다.

## API
변경 없음(예상). 2단계에서 생기면 계약 추가.
