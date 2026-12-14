# Mobile Report — ui-copy-cleanup (UI 문구 정리, 챌린지 화면)

- 작성: mobile(challenge-app 레포 세션), 2026-12-14
- 기준 문서: [spec.md](./spec.md)(K1~K3) · [design.md](./design.md)(문자열 표, §1-3 확정 문구, §1-5 레이아웃)
- 브랜치: `feature/UX개선#6`(6ae1c5e 위). 커밋 2개(푸시·머지 안 함, `CLAUDE.md` 제외)
  - **`9d4976e`** `fix: 서버 HTTP 에러 시 영문 상태 문구 대신 한글 안내`(remote 3 files)
  - **`5017119`** `refactor: #6 챌린지 화면 문구 정리 — 불필요한 설명문 제거`(core/ui·feature/challenge 29 files)
- 구현은 서브에이전트 2개가 병렬로 했다. 하나는 문구·K3-②③, 하나는 K3-① 이다. 이 세션이 검토하고 최종 회귀를 돌렸다.

## K1·K2 문구 — 바꾼 행 수
| 모듈 | 지우기 | 줄이기 | 그중 §1-3 ① 확정 |
|---|---|---|---|
| create | 3 | 2 | 0 |
| oath | 2 | 2 | 0 |
| verify | 2 | 3 | 0 |
| detail | 7 | 15 | 9 |
| **합계** | **14** | **22** | **9** |

- 그대로 둔 문구
  - ② `내 포인트 n · 신청하면 n 포인트가 바로 빠져요`
  - ③ 공용 에러 카드 부제 `잠시 후 다시 시도해 주세요`(EmptyStateCard·ErrorStateCard 변경 없음)
- **포함한 core:ui 문구 2건** — grep 으로 확인했고 둘 다 챌린지 모듈에서만 쓴다.
  - `ContractCard` `(수락 시 기재)` → `수락하면 정해져요`(만들기 서명·수락)
  - `SignerList` `{이름} 거절 — 이 맹세에서 빠졌어요` → `{이름} 거절`(상세·수락)
- **레이아웃 변화(§1-5)**
  - 만들기 미션·마감 단계의 부제와 캘린더 시트 부제를 지웠고, 따라오던 Spacer 도 같이 지웠다.
  - 맹세 포인트 부족 카드의 보조 줄 2개를 지웠다.
  - 인증 확인 부제를 지웠다. 인증 완료의 부제는 교체 제출일 때만 남는다.
  - 상세
    - 파기·만료 히어로 아래 줄
    - 거절자 행의 둘째 줄(최소 높이 56 은 유지)
    - 하단 바 안내 줄(`n명 모임 · n명 응답 대기`)
- **정리한 코드**: 문구가 빠져 쓸 곳이 없어진 파생값·상수·파라미터를 지웠다.
  - 파생값: `potLabelText`·`cancelledBodyText`·`startNowSummaryText`·`missionLabelOf`
  - detail 상수 8개
  - 파라미터: `ContractFoldCard.potLabel`·`CancelledHero.bodyText`·`DetailPrimaryActionBar.startNowSummaryText`
  - verify: `FIRST_SUBMIT_MESSAGE`
- **🔸 손대지 않은 행**(판정이 지우기·줄이기가 아니거나 근거가 맞지 않는다)
  - ✅ (후속 반영) `ResponseStatusPill` 신청자 칩 `신청 · 서명` → **`신청자`**(디자인 결정, `서명 완료` 안 철회 — 상세 행·미션 카드엔 왕관이 없어 신청자 구분이 필요). core:ui 13 · detail 146 · oath 31(Android·iOS) 실패 0.
  - `BetText` 호출부(판정 "그대로 · 🔸 호출부"), `VerifyViewModel` `다시 촬영해주세요`(판정 "그대로, 띄어쓰기만"), `ChallengeDetailState` 행 카드 count 숨김(비고 "검토")
  - 표에 있는데 코드에서 못 찾은 행은 없다.

## K3 버그 3건
### ① HTTP 에러 때 영문 상태 문구 노출 (`:remote:network`)
- **원인**: `ApiResultConverterFactory` 가 비 2xx 응답에서 `HttpError.message = response.status.description`(Ktor 영문 `Internal Server Error`·`Not Found`)을 넣었다.
- **수정**: 비 2xx 응답의 message 를 고정 문구 `잠시 후 다시 시도해 주세요`(design §1-4 / S-5)로 바꿨다. 본문은 로그용으로 그대로 둔다.
- **메시지 우선순위**
  - HTTP 200 + 에러 code(700번대): 지금처럼 서버 message 를 쓴다(테스트로 고정).
  - 비 2xx: 항상 고정 문구를 쓴다. 본문의 message 는 쓰지 않는다.
  - 서버의 비 2xx 본문은 404·500 의 개발용 문구다. 서버 `GlobalExceptionHandler` 주석에도 "모바일은 이 message 를 쓰지 않는다"고 적혀 있다. 프록시 502/503 은 HTML 이다.
  - 그래서 본문을 쓰면 합쇼체·개발용 문구가 새로 노출된다. 서버가 사용자용 4xx message 를 내기 시작하면 다시 검토한다.
- **401**: Auth refresh 경로와 `ApiResult` 의 401 제외 처리는 바꾸지 않았다.
- **영향(공통 코드라 앱 전체)**: HTTP 404·500 때 아래 스낵바가 영문에서 `잠시 후 다시 시도해 주세요` 로 바뀐다.
  - 챌린지 만들기(친구 목록·생성), 상세 액션(수락·거절·시작·기권·취소), 맹세(서명·재조회), 인증 제출 실패 문구
  - 홈, 친구(목록·검색 액션·기록), 마이(탈퇴·보관함), 알림, 랭킹, 로그인(카카오·테스트 500)
  - 첫 조회 실패 Error 화면들은 원래 message 를 그리지 않아서 변화가 없다.
- **로그인 특례**(`LoginRemoteDataSourceImpl`, 404·401 → 테스트 로그인 미지원 UI)는 문구와 무관한 분기라 유지했다. 다만 이유 주석("HttpError.message 는 Ktor 영문…")이 이번 수정으로 사실이 아니게 돼 주석만 고쳤다.
- **테스트**: `ApiResultConverterFactoryTest` 3 → 7개(+4)
  - 500·본문 없음 → 고정 문구
  - 404·envelope 본문 → 고정 문구(본문 보존)
  - 200·code 700 → 서버 message
  - 200·code 200 → Success
- 🔸 NetworkError 문구(S-5 `인터넷 연결을 확인해 주세요`)는 K1 범위(챌린지 화면)와 K3 밖이라 바꾸지 않았다. 바꿀지 결정이 필요하다.

### ② 인증 확인 `제출을 확정하면 사진을 바꿀 수 없어요.` 사실 오류
- 마감 전에는 재촬영할 수 있다. design 처리(지우기)대로 그 줄과 Spacer 8 을 지웠고, 같은 오류가 있던 KDoc 도 고쳤다.
- **테스트**: 지운 Composable 리터럴이라 상태로 옮길 대상이 없고, 프로젝트에 Compose UI 테스트 기반도 없다. 그래서 새 테스트는 없다. 대신 "마감 전 재촬영 가능" 사실은 기존 detail 테스트(`마감 전이면 내가 이미 인증했어도 재촬영 진입점이 열린다`)가 고정한다.

### ③ 상세 신청자 시작 조건 문구의 "지금 시작" 문장
- **증상**: `기다리지 않고 지금 시작할 수도 있어요.` 가 `canStartNow` 와 무관하게 나왔다.
- **수정**: PM 지시(canStartNow 일 때만 붙이기) 대신 **design 정본(문장 삭제)** 을 따랐다. design 버그 표(🔴 3)의 처리가 "지움(§2-B)" 이고, §2-B :59 확정 문구도 `모두 응답하면 시작돼요.` 다. 하단의 `지금 n명으로 시작` 버튼이 같은 말을 한다.
- **테스트**: canStartNow 가 true·false 일 때 모두 `모두 응답하면 시작돼요.` 이고 "지금 시작" 문장이 없는지 확인한다.

## 테스트 (XML 기준, 18개 모듈 = 0단계 16개 + remote:network·remote:datasource)
| 타깃 | tests | failures+errors | skipped |
|---|---|---|---|
| Android (`testDebugUnitTest`) | **631** | 0 | 0 |
| iOS (`iosSimulatorArm64Test`) | **631** | 0 | 0 |

- 모듈별 테스트 수 변화
  - remote:network 28 → 32
  - detail 147 → 146(`missionLabelOf` 를 지우면서 그 테스트도 지웠다)
  - 그대로: create 71 · oath 31 · verify 21 · core:ui 13 · remote:datasource 46
- `:composeApp:compileDebugKotlinAndroid` BUILD SUCCESSFUL

## Working tree
- 이번 feature 변경: 수정 30개(문구 27 = core/ui 2 · create 7 · detail 10 · oath 4 · verify 4, remote 3 = Factory·테스트·LoginRemoteDataSourceImpl 주석). 커밋하지 않았다.
- 무관한 미커밋: ` M CLAUDE.md`(배치 규칙 줄, 사용자 확인 대기)

## 실기기 확인 항목
- 서버 500·404 를 일부러 낸 상태(서버 중지 → 프록시 502 포함)에서 스낵바가 한글 고정 문구로 나오는지
- 줄이 빠진 화면의 여백
  - 만들기 미션·마감·캘린더 시트
  - 맹세 포인트 부족 카드
  - 인증 확인·완료
  - 상세: 파기·만료 히어로, 거절자 행, 하단 바
- 바뀐 문구 줄바꿈(360dp, 큰 글자 1.3배)

## API 계약 대비 구현 차이
없음 — API 변경 0
