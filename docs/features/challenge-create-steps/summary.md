# 챌린지 만들기 단계 재구성 — Summary

- **feature-id**: challenge-create-steps
- **완료일**: 2026-12-11
- **상태**: **completed** — 앱·디자인 구현, 테스트, **사용자 실기기 확인 통과**(2026-12-11). 커밋은 이 문서와 함께 진행
- **이슈**: [challenge-cmp #6](https://github.com/Leewoogun/challenge-cmp/issues/6) · 브랜치 `feature/UX개선#6`

## 구현 개요

챌린지 만들기에서 미션·내기·마감 세 결정이 한 화면에 몰려 있던 것을 **한 화면 = 한 결정**으로 나눴다(3단계 → 5단계: 친구 → 미션 → 내기 → 마감 → 계약서·서명). 모든 단계 버튼을 하단에 고정하고, 생성 흐름 문구를 해요체로 통일했다. 포인트 내기는 시스템 키보드 대신 **커스텀 키패드 + `+100`/`+1,000`/`+10,000` 버튼**으로 금액을 만들고, 기본값이 포인트가 됐다. 입력할 때마다 `남는 포인트` 가 줄어들고, 잔액을 넘는 입력은 받지 않고 스낵바로 알린다. **API·서버 변경 0.**

## 엔드포인트

변경 없음 — 생성 요청은 [point-bet 계약](../point-bet/api-contract.md) §2 그대로, 마지막 단계에서 한 번 보낸다.

## 화면 / UI 변경

- **단계**: 친구 → 미션 → 내기 → 마감 → 계약서·서명. 진행 바 5단계, 뒤로·앞으로 이동 시 입력값 유지. 친구 전적 "도전장 보내기"(친구 미리 선택) 진입 유지.
- **하단 고정 바**(`StepBottomBar`): 1~4단계 공용, 키보드 위로 올라온다. 아이콘 씨름 → 화살표.
- **미션**: 질문 하나 + 사진 인증 툴팁.
- **내기**: 제목 `진 사람은 뭘 할까요? 😈`. 토글 `포인트 걸기`(기본) / `직접 적기`. 포인트 = 큰 금액 + `내 포인트 n · 남는 포인트 m` + 더하기 버튼 3개 + 4×3 키패드(`초기화`·`0`·`⌫`). 텍스트 = 라벨 `진 사람이 할 일` + 카운터.
- **마감**: 3카드(오늘/내일/날짜 고르기) + 고른 마감 한 줄(`DeadlineSummaryRow`) — 카드별 보조 문구 삭제.
- **말투**: 생성 흐름 클라이언트 문구 전부 해요체(예외: `맹세한다! 🔥`, 서버 계약서 본문).

## 주요 변경 파일

**모바일** (`:feature:challenge:create` 한 모듈만 — 수정 12 · 신규 5 · 삭제 1):
- 신규: `component/StepBottomBar.kt` · `component/PointAmountPad.kt` · `component/DeadlineSummaryRow.kt` · `screen/BetInputScreen.kt` · `screen/DeadlineInputScreen.kt`
- 수정: `ChallengeCreateState`·`ChallengeCreateViewModel`·`ChallengeCreateRoute`, 기존 단계 화면·컴포넌트, `ChallengeCreateViewModelTest`
- 삭제: `component/BetPointInput.kt`(시스템 키보드 금액 입력 — 사용처 없음)

**디자인** (Lovable): `src/routes/challenge-new.tsx` 전면 재구성(마감을 앱 기준 3카드+캘린더로 바로잡음).

## 테스트 결과 (pm 이 XML 직접 집계)

- 모바일 `:feature:challenge:create`: **Android 64/64 · iOS 64/64**, 0 skipped(2026-12-11 13:47). 단계 순서·단계별 버튼 활성·뒤로/앞으로 입력 유지·미리 선택 진입·잔액 초과 거절(금액 불변 + 스낵바 1회, 잔액과 같은 금액은 허용) 고정.
- `:composeApp:compileDebugKotlinAndroid` BUILD SUCCESSFUL.
- 디자인: tsc 0 · eslint 0 · vite build 성공 · 헤드리스 실측(360×640 하단 바 여유 13px, 375×667 40px).
- **실기기**: 사용자 확인 통과 — 키보드 위 하단 버튼, 작은 화면 키패드, 잔액 줄, 초과 스낵바.

## 결정 사항 (spec S1~S12)

| 결정 | 근거 |
|---|---|
| 한 화면 = 한 결정, 5단계(S1) · 하단 고정 버튼(S2) | 결정마다 질문 하나 → 위계. 0·5단계와 같은 문법 |
| 해요체 통일(S3) | 앱 대부분 화면과 서버 에러 문구가 해요체. 처음 pm 의 "반말이 다수" 주장은 집계로 틀린 것을 확인하고 정정 |
| 포인트 커스텀 키패드 + 더하기 버튼(S7) · 초기화 있음 · 전액·`00` 없음(S8) | 한 탭 올인·100배 실수 방지 |
| 기본값 포인트(S9) | 금액이 0 에서 시작해 1 이상이어야 다음이 켜지므로 모르고 걸리지 않는다 — point-bet "기본 TEXT" 폐기 |
| 남는 포인트 표시(S10) | 입력 미리보기 한정 예외 — 실제 차감은 서버 검증. point-bet "남을 잔액 미리보기 금지" 를 이 화면에서 폐기 |
| `1인당` 은 내기 단계에서만 삭제(S11) | 맹세·상세·계약서 카드는 "모두 같은 금액" 을 전하므로 유지 |
| 잔액 초과 입력은 거절 + 스낵바(S12) | 잔액에 맞춰 채우지 않는다(숨은 전액 방지). 재진입 시 잔액이 줄었으면 금액 비움 + 같은 스낵바. 연타 시 4초 안 1회 |

## 미해결 이슈

- [ ] 🟢 디자인 시스템 재정비 — 다음 작업으로 사용자 예약. 함께 정리할 것: 앱 글꼴 `GmarketSans` ↔ 문서·Lovable `Pretendard` 불일치, ~~`nonScaledSp` 로 시스템 글자 크기 무시~~ 🔴 정정(2026-12-11 audit — 정의만, 호출 0. 실제 위험은 고정 높이 컴포넌트), `docs/design-system/colors.md` 가 실제 색 구조(`background.*`·`text.*`…)와 다름

## 참조
- [spec.md](./spec.md) · [api-contract.md](./api-contract.md) · [design.md](./design.md) · [mobile-report.md](./mobile-report.md)
- 프로젝트 디자인 스킬: [challenge-ui-design](../../design-system/skills/challenge-ui-design/SKILL.md)(디자인 레포 `.claude/skills/` 에 설치, + ui-ux-pro-max)
