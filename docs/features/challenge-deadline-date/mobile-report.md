# Mobile Report — challenge-deadline-date

- 작성: 2026-11-16 by ddl-mobile
- 근거 계약: [api-contract.md](./api-contract.md) — `confirmed` (v3, 파일 실측 후 착수)

## 구현 요약
- 마감 선택을 `DeadlineType` 2지선다 → **`challengeDate: LocalDate`** 로 교체. 요청 바디는 `challengeDate: "yyyy-MM-dd"` 하나, `deadlineType` 삭제.
- 생성 화면 마감 카드 3개(`오늘 자정` / `내일 자정` / `날짜 선택`) + `날짜 선택` 탭 시 바텀시트 `ChallengeCalendar`(boundary = 오늘..오늘+3개월, 말일 clamp).
- 선택 강조는 **선택 날짜에서 파생**(== 오늘 → 오늘 카드, == 내일 → 내일 카드, 그 외 → 날짜 선택 카드 + 보조 문구에 그 날짜).
- **보여준 날짜 = 보낸 날짜** — `submit()` 은 State 의 `challengeDate` 를 그대로 전송, 전송 시점에 `now` 재계산 없음.
- 생성 실패(어떤 코드든) 시 스낵바 + 한 번의 `update {}` 안에서 "오늘" 재계산, 선택 날짜가 새 범위 밖이면 새 오늘로 복귀.
- 마감 카드 표기 `M/d(요일) 24:00` (예 `11/20(금) 24:00`).
- 미션 안내 문구 `사진으로 인증할 수 있는 미션을 적어줘` — 생성 `MissionInputScreen` + 수락 `OathFormScreen` 2곳.
- (pm 승인 추가, T-M7) 남은 시간 표기 `toRelativeKoreanString`: 24시간 이상 `N일 X시간`(분 생략, X=0 이면 `N일`). 24시간 미만·`곧 마감`·`마감`·임박 1시간 기준 무변경.

## 사용한 모바일 레포 스킬
- `modify-feature`: 레이어별 수정 절차(child 세션이 `Skill` 호출 오류로 SKILL.md 를 직접 읽고 따름).
- `design-system`: Compose UI 색/타이포(ChallengeTheme 만), `@ThemePreviews` 규칙.
- VM 테스트는 기존 `ChallengeCreateViewModelTest` 패턴 준수(`test-viewmodel` 스킬은 미호출).
- 편집은 challenge-app cwd child 세션(`claude -p`, exit 0)으로 위임, 빌드/테스트는 본체 background.

## 변경된 파일 (challenge-app, 21건)
- 삭제: `domain/model/.../challenge/DeadlineType.kt`
- 생성: `feature/challenge/create/.../component/DeadlineCalendarSheet.kt` (untracked)
- Domain/Remote: `ChallengeCreateInput.kt`, `ChallengeCreateBody.kt`, `ChallengeMappers.kt`, `ChallengeRemoteDataSourceImplTest.kt`
- `:core:utils`: `KstDeadline.kt`, `DeadlineAbsoluteText.kt`, `RelativeTimeFormat.kt`, `KstDeadlineTest.kt`, `RelativeTimeFormatTest.kt`
- `:core:designsystem`: `calendar/CalendarWeekDayRow.kt` (요일 라벨을 utils 공개 확장으로 이관, 중복 제거)
- `:feature:challenge:create`: `ChallengeCreateState.kt`, `ChallengeCreateEffect.kt`, `ChallengeCreateViewModel.kt`, `ChallengeCreateRoute.kt`, `component/DeadlineSelector.kt`, `screen/MissionInputScreen.kt`, `ChallengeCreateViewModelTest.kt`, `build.gradle.kts`(주석의 미사용 아이콘명만)
- `:feature:challenge:oath`: `screen/OathFormScreen.kt`

## 결정 사항
1. **바텀시트** — 디자인시스템에 바텀시트 컴포넌트가 없어 feature `component/` 에 Material3 `ModalBottomSheet`(pm 승인). 열림 상태는 레포 다이얼로그 선례대로 `ChallengeCreateModalEffect { Hidden, DeadlineCalendar }` StateFlow(VM `openDeadlineCalendar` / `dismissModal`, `selectChallengeDate` 가 시트도 닫음). 프리뷰는 시트 내용 `DeadlineCalendarSheetContent` 를 분리해 그린다.
2. **카드 3등분 폭** — `leadingIcon` 제거 + 좌우 contentPadding 12dp → 4dp. ⚠️ `12/31(목) 24:00` 한 줄 수용은 **프리뷰·실기 미확인**.
3. **맹세 단계 계약서 미리보기**(`Oath.deadlineText`) — 서버 ContractContent 와 맞춰 요일 없는 `M/d 24:00`(pm 승인). `DeadlineAbsoluteText.kt` 에서 `endOfDayText(date)` 를 뽑아 상세 표기와 공유(상세 표기 결과 무변경).
4. **계약서 머리말 날짜**(서버가 서명일로 변경) — 앱 `ContractCard` 엔 날짜 머리말이 없다(행: 대결 상대·미션·내기·마감). 앱 작업 없음.
5. **문구** — StepHeader 부제 `마감까지 반드시 해낼 것을 적어`(구 `오늘 반드시…`, pm 승인) / 날짜 선택 카드 비선택 보조문구 `최대 3개월` / 시트 제목 `마감 날짜 선택`, 부제 `오늘부터 3개월 뒤까지 고를 수 있어`.
6. **범위 계산 1곳** — `selectableDatesFrom(today) = today..today.plus(3, MONTH)`. `MissionInput.selectableDates` 는 생성자 val(get() 새 객체 금지 규칙).
7. **시계 주입** — VM 생성자 `now: () -> LocalDateTime = ::nowKst` (선례 `ArchiveViewModel`).
8. **와이어 테스트** — "`deadlineType` 키 없음"을 문자열로 assert 하면 grep 0건 기준을 깨므로, 앱 실사용 Json(`KtorfitModule().provideJson()`)으로 인코딩한 body 키 집합이 계약 5키(`opponentId, myMission, betContent, challengeDate, signature`)와 **정확히 같음**을 assert. Domain `LocalDate(2026,11,20)` → DataSource → Mapper 경로를 탄다.
9. **삭제된 테스트** — `KstDeadlineTest` 의 Instant→KST 환산 케이스 4건(UTC 15시 경계, 14:59:59, 1969, daysAhead 0 환산). 함수가 Instant 를 받지 않아 대상 소멸. 요일·월말·연말·윤년 2/29·평년 3/1 은 날짜 입력으로 유지.

### 남은 시간 표기 호출부 3곳 실측 (접두·접미 조합)
| 호출부 | 조합 | 새 문구 결과 |
|---|---|---|
| 홈 카드 `HomeUiState.kt:56,59` → `ReceivedChallengeCard.kt:142` / `ChallengeCardHeader.kt:70` | 단독(시계 아이콘 옆), 접두·접미 없음 | `91일` |
| 상세 `HeadlineDisplay.kt:50` | 접두 `남은 시간: ` | `남은 시간: 3일 4시간` |
| 수락 계약서 `OathState.kt:31` | `ContractCard` 의 `마감` 행 값 | `마감 · 91일` |

어색한 결합 없음. 참고: `core/ui/.../card/ChallengeCard.kt:55` 프리뷰에 하드코딩 `"3시간 남음"` 이 있으나 런타임 생성 문자열이 아니다(무변경).

## 테스트 결과 (XML 직접 집계, 2026-11-16 00:32~00:35Z, 태스크 실행됨 — UP-TO-DATE 아님)
Android `testDebugUnitTest` — `BUILD SUCCESSFUL`
| 모듈 | 결과 |
|---|---|
| `:core:utils` | 67/67 passed (KstDeadlineTest 7, RelativeTimeFormatTest 15) |
| `:remote:datasource` | 39/39 passed (ChallengeRemoteDataSourceImplTest 23) |
| `:feature:challenge:create` | 26/26 passed (ChallengeCreateViewModelTest 26) |
| `:feature:challenge:oath` | 17/17 passed |
| `:feature:home` | 24/24 passed |
| `:feature:challenge:detail` | 59/59 passed |

컴파일: `:core:designsystem`, `:remote:mapper`, `:composeApp` `compileDebugKotlinAndroid` 성공(같은 빌드).

iOS `iosSimulatorArm64Test`
| 모듈 | 결과 |
|---|---|
| `:core:utils` | 67/67 passed (1차 실행에서 실행됨, 2차는 UP-TO-DATE) |
| `:feature:challenge:create` | 26/26 passed |
| `:feature:challenge:oath` | 17/17 passed |
| `:feature:home` | 24/24 passed |
| `:feature:challenge:detail` | 59/59 passed |
| `:remote:datasource` | ❌ **컴파일 실패 — 기존 결함, 이번 변경 무관.** Kotlin/Native 가 백틱 테스트명의 `,` `()` 를 거부(`Name contains illegal characters`). HEAD 시점에도 `ChallengeRemoteDataSourceImplTest` 에 해당 이름 8개, 미수정 파일 `LoginRemoteDataSourceImplTest` 에도 6개. 이번에 추가한 테스트명엔 해당 문자 없음 |

ViewModel 수용 기준 테스트(모두 `now` 를 가변 람다로 실제로 넘김):
- 기본값 오늘 / 빠른 선택 내일 / 캘린더 선택(CUSTOM + 표기) / 11/30 → 2/28 clamp / 자정 경과 후 submit 시 선택 날짜 그대로 전송 / 실패 후 재계산(내일 선택 → 오늘 카드 강조) / 범위 밖 복귀(오늘 선택 → 새 오늘) / submit 성공(12/31, 맹세 단계 `12/31 24:00`)

grep: `grep -rn "DeadlineType\|deadlineType\|daysAhead" --include='*.kt' . | grep -v /build/` → **0건** (테스트·Preview 포함).

## Working tree 상태
- 작업 브랜치: `feature/캘린더#2` (기존 브랜치, 새로 만들지 않음. `9ed6987` 포함 확인)
- 변경분 21건 unstaged/untracked 그대로 — 커밋·푸시·PR 없음 (사용자 처리 영역)

## 미해결 이슈
- **실기·프리뷰 미확인** — 3카드 폭에서 `12/31(목) 24:00` 한 줄 수용, 바텀시트 동작/높이, 캘린더 범위 밖 탭 차단은 단위 테스트가 아니라 눈으로 봐야 한다.
- **서버 연동 왕복 미확인** — 새 서버와의 실제 생성 요청은 돌려보지 않았다(와이어 shape 은 테스트로 고정).
- **`:remote:datasource` iOS 테스트 컴파일 불가(기존)** — 테스트명의 `,` `()` 제거 필요. 백로그 등재 제안.
- **기기 시계가 서버보다 늦은 기기** — 실패 후 재계산해도 같은 700 반복 가능. 수용(spec 리스크 등재됨).
- **배포 동시성** — 호환 계층이 없어 서버·앱을 같이 내야 한다(spec 의존 관계).

## API 계약 대비 구현 차이
- 없음.
