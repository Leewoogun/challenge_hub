# Mobile Report — notification-landing (N1~N8)

- 작성: mobile(challenge-app 레포 세션), 2026-12-14
- 기준 문서
  - [spec.md](./spec.md) N1~N8 — N6(토큰 갱신이 굳는 문제)은 고치지 않기로 함
  - [api-contract.md](./api-contract.md)(confirmed)
  - [design.md](./design.md)(확정, §8 판정 전부 추천안)
- 브랜치: `feature/UX개선#6`. 커밋 3개(푸시·머지 안 함, working tree 깨끗)
  - `38f5579` feat: 만들기 — 친구가 걸 수 있는지 확인(bet-eligibility) — 27 files(데이터 레이어 + 만들기 + 테스트 Fake 스텁)
  - `cc5aa41` feat: 알림 목적지 정리 — 9 files
  - `f581ba8` feat: 맹세 화면 거절·포인트 부족 출구, 홈 카드 거절 확인 — 15 files
- 진행 순서
  1. 데이터 레이어 — 계약 confirmed 이후, design 확정 전
  2. 알림·맹세·홈 — design 확정 이후 1과 병렬
  3. 만들기 — 1 완료 후
  4. 최종 회귀 — 이 세션이 묶음마다 검토하고 돌렸다
- 서버(challenge-server-02)가 같은 계약을 구현 중이라 **실서버 연동은 아직 안 했다**. 테스트는 계약 기준 fake 로 했다.

## 1. 알림 목적지 (N1·판정 ①)
| 알림 | 푸시 (전 → 후) | 목록 (전 → 후) |
|---|---|---|
| 도전장 Request | Home → **Oath(id)** | Home(대기 중일 때만) → **Oath(id), 늘 탭 가능** |
| 수락 Accepted | Detail | 이동 없음 → **Detail** |
| 거절 Rejected | Home → **Detail** | 이동 없음 → **Detail** |
| 상대 인증 | Detail | Detail |
| 시작 Started | Detail | 이동 없음 → **Detail** |
| 기권 Forfeited | Detail | 이동 없음(그대로) |

- 목록에서 탭할 수 있는지(`isTappableInList`)는 기권만 false 다. 타입만 보고 정하므로 `referencePending` 인자를 없앴다.
- 옛 주석("거절된 챌린지는 상세에 볼 것이 없다", 처리된 신청에 chevron 없음)을 사실에 맞게 고쳤다.
- `MainScreen` 의 푸시 착지는 늘 `navigateTo` 다. 탭 루트로 가는 알림이 없어서 쓰이지 않게 된 `switchTab` 분기를 지웠다.

## 2. 맹세 (N2~N5·판정 ②⑤)
- **하단 바**: `[✕ 거절 Outlined, weight 1][맹세한다 LoadingIconButton, weight 2]`
- **포인트 부족**
  - 바를 숨기던 `return@Column` 을 없앴다.
  - 대신 `[돌아가기 Outlined][거절하기 Filled]` 바를 둔다. 글자는 bold14 다(디자인 확인).
  - 카드 제목은 `포인트가 부족해 맹세할 수 없어요` 다.
- **거절**
  - 확인은 `RejectChallengeConfirmDialog`(:core:ui, `ConfirmDialog` destructive)로 받는다. 맹세와 홈이 같이 쓴다.
  - 요청 중에는 **다이얼로그를 연 채** `거절하기` 에 진행 표시를 한다. 이를 위해 `ConfirmDialog` 에 `confirmLoading` 인자를 추가했다(기본 false, 디자인 요청).
  - 진행 중에는 두 버튼, 바깥 탭, 뒤로 닫기를 모두 잠근다.
  - 성공하면 닫고 들어온 화면으로 pop 한 뒤 `도전장을 거절했어요` 스낵바를 띄운다. 스낵바는 앱 전역 SnackbarHost 라 pop 뒤에도 남는다.
  - 실패하면 닫고 서버 문구를 스낵바로 띄우며, 입력(미션·서명)은 그대로 둔다.
- **이중 제출 방지**: `isBusy`(서명 중 또는 거절 중)일 때 버튼, 입력, 서명란, 이탈을 모두 잠근다.
- **N5 이미 처리된 도전장**: 로딩 → 스낵바 → 상세로 **replace** 한다.
  - 문구
    - 내가 서명함: `이미 서명한 도전장이에요`
    - 내가 거절함: `이미 거절한 도전장이에요`
    - PENDING 아님: `더 이상 응답할 수 없는 도전장이에요`
  - `NavigateAction.replace(route)` 를 새로 만들었다. 바로 아래 화면이 같은 상세면 pop 만 해서 상세가 두 겹으로 쌓이지 않는다.
  - 판정 결과를 Effect 가 아닌 `OathUiState.Unanswerable` 상태로 둔다. 조회가 구독보다 먼저 끝나도 놓치지 않기 위해서다.
  - 서명·거절이 서버에서 거부되면 상세를 다시 조회한다. 이미 처리된 도전장이면 replace 하고, 아직 대기 중이면 서버 문구를 띄운다. 이때 잔액도 다시 받는다.
- 🔸 같은 화면이 맨 위일 때 재조회하는 것은 **범위에서 뺐다**(디자인 결정 — 쌓지 않는 것만으로 충분하고, 앱 복귀 때 재조회가 이미 있다).

## 3. 홈 받은 도전장 카드 거절 (판정 ③)
- `requestReject` → 같은 확인 다이얼로그 → `confirmReject` 순서다. 진행 중 표시는 맹세와 같다.
- 성공하면 `도전장을 거절했어요` 스낵바를 띄우고 목록을 다시 받는다. 실패하면 서버 문구를 띄운다.
- 기존 테스트 `그룹 거절도 확인 없이 바로 요청한다` 는 판정 ③과 반대라 `…확인을 거친 뒤 요청한다` 로 바꿨다.

## 4. 만들기 — bet-eligibility (N7·판정 ④)
- **데이터 레이어**
  - `ChallengeApi.getBetEligibility` 의 `userIds` 는 `encoded = true` 다. 빼면 `userIds=12%2C15` 로 나간다(실요청 테스트로 고정).
  - Mapper 와 Repository(`ChallengeRepository` 에 추가)를 거쳐 `CheckBetEligibilityUseCase` 가 `Flow` 를 돌려준다. 실패하면 `onError` 를 부르고 아무것도 emit 하지 않는다.
- **조회 시점**: 금액 단계의 `다음`, 그리고 제출 직전이다.
  - 제출 직전 조회는 지금 (금액, 친구) 조합이 이미 "전원 가능"으로 확인됐으면 건너뛴다(design §5-2-6).
  - TEXT 내기는 조회하지 않는다.
- **시트**(`BetIneligibleSheet`, DS `ChallengeBottomSheet` 위)
  - 1:1
    - 제목 `{이름}님은 이 금액을 걸 수 없어요`, 부제 `금액을 낮추면 보낼 수 있어요`
    - 버튼은 `금액 바꾸기` 하나(판정 ④)
  - 그룹
    - 제목 `이 금액을 걸 수 없는 친구가 있어요`. 부족한 친구를 먼저 보여 주고, 행 상태는 `포인트가 부족해요` / `걸 수 있어요` 다.
    - 버튼은 `금액 바꾸기`, `{n}명 빼고 계속` 이다. 전원이 부족하면 `금액 바꾸기` 만 남는다.
  - `n명 빼고 계속` 은 선택에서 빼고 **다시 조회**한다. 금액 단계에서는 바로 진행한다. 계약서 단계에서는 재조회만 하고 계약서에 머무른다(상대가 바뀐 계약서를 다시 보고 서명하게 — 🔸 모바일 판단).
- **늦은 응답 버리기**: 다음 중 하나면 응답을 버린다(로딩만 풀고 진행하지 않으며 시트도 없다). 뒤로가기는 조회를 취소한다.
  - 요청 때의 (betPoint, userIds 순서)가 지금 입력과 다르다.
  - 단계가 바뀌었다.
  - 응답의 `betPoint` 가 요청과 다르다.
- **조회 실패**(700·비 2xx·네트워크·404): 스낵바 없이 **진행한다**(계약 합의).
- **생성 실패**(POINT): 기존 처리(서버 문구 스낵바, 내 잔액 재조회)는 그대로다. 여기에 §1 을 다시 조회해 시트로 표시를 갱신한다. 700 과 다른 실패를 구분할 수 없어서 POINT 생성 실패면 모두 재조회한다.
- **조회 중**: `다음` 은 로딩이고, 계약서 단계는 기존 오버레이에 제출 버튼 비활성이다. 키패드는 잠그지 않는다(바뀐 금액의 응답은 버려진다).

## 테스트 (XML, 23모듈)
| 타깃 | tests | failures+errors | skipped |
|---|---|---|---|
| Android (`testDebugUnitTest` · domain `jvmTest`) | **925** | 0 | 0 |
| iOS (`iosSimulatorArm64Test`) | **925** | 0 | 0 |

- 모듈별 변화
  - 늘어난 모듈: create 71 → **93**, oath 31 → **44**, home 46 → **50**, core/push 32 → **33**, remote:mapper 168 → **171**, remote:datasource 46 → **51**, domain:usecase 15 → **19**
  - 줄어든 모듈: notification 46 → **43**(게이트 테스트 5개를 전수 표 1개와 처리된 도전장 1개로 합침)
  - 그대로: main 18(기대값 2개만 수정), core:ui 13, data:repositoryImpl 17
- PM 이 지정한 테스트
  - ① 목적지 표 전수: push 6종, 목록 6종 × referencePending
  - ② 포인트 부족 상태에도 거절 가능(`isPointShort` 와 `canReject`)
  - ③ N5 replace: SIGNED, REJECTED, PENDING 아님, 서명·거절 거부 후 재조회
  - ④ 조회 실패 시 진행: 700, 네트워크
  - ⑤ 그룹 `n명 빼고 계속` → 선택 갱신 → 재조회
  - 이 밖에 늦은 응답 버리기(gate), 생성 700 뒤 재조회, 거절 다이얼로그 로딩, 홈 거절 흐름을 테스트했다.
- 백틱 테스트명에 쉼표가 들어간 테스트 1개가 iOS 컴파일을 막아 이름을 고쳤다(`ChallengeRemoteDataSourceImplTest`).
- `:composeApp:compileDebugKotlinAndroid` BUILD SUCCESSFUL

## Working tree
- 수정 42 · 신규 9 파일, 모두 이 feature 변경이다. 커밋하지 않았다.
- 신규 파일
  - `RejectChallengeConfirmDialog`, `HomeModalEffect`, `BetIneligibleSheet`
  - `BetEligibility`, `CheckBetEligibilityUseCase` 와 그 테스트
  - `BetEligibilityResponse`, `BetEligibilityMapper` 와 그 테스트

## 실기기 확인 항목 (play.sh = `challenge-server/scripts/play.sh`)
- **알림 목적지**: 도전장 푸시와 알림 목록에서 맹세로 들어가는지. 수락·거절·시작 알림은 목록에서 상세로 가는지.
- **N5**: 이미 서명·거절·만료된 도전장의 알림을 눌렀을 때
  - 로딩 → 스낵바 → 상세로 가는지
  - 상세에서 뒤로 가면 들어온 화면(맹세 아님)으로 가는지
- **맹세 거절**
  - 다이얼로그가 열린 채 진행 표시가 나오고, 바깥 탭과 뒤로가기가 막히는지
  - 성공 뒤 들어온 화면(홈·전적·알림)에 스낵바가 뜨는지
- **맹세 포인트 부족**: `play.sh balance <나> 1` → 포인트 도전장 맹세에 들어가 `[돌아가기][거절하기]` 바가 나오는지
- **360dp·글자 1.3배**: `[✕ 거절]` 이 한 줄에 들어가는지, 그룹 시트 버튼 두 개가 한 줄에 들어가는지
- **만들기 N7** (서버 N7 배포 후)
  1. `export PHONE_TESTER=1`, `play.sh friend 1 2`, `play.sh friend 1 3`
  2. **1:1 부족**: `play.sh balance 2 5000` → 테스터2 · 10,000 → `다음`
     - 기대: 버튼 로딩 → 1:1 시트(`금액 바꾸기`)
     - 5,000 으로 낮추면 통과해야 한다(경계 `≥`).
  3. **그룹**: 테스터2(5000)·3(`play.sh balance 3 1000000`) · 10,000 → `다음`
     - 기대: 부족한 사람이 먼저 나오는 그룹 시트
     - `1명 빼고 계속` → 1:1 로 진행하고, 계약서 상대가 테스터3 인지 본다.
  4. **생성 700 경합**: 전원 가능 상태로 계약서까지 간 뒤 `play.sh balance 2 5000` → `맹세한다`
     - 기대: `…님의 포인트가 부족해서 걸 수 없어요` 스낵바와 1:1 시트
  5. **옛 서버(404)·비행기 모드**: `다음` 이 막히지 않고 표시 없이 진행되는지
- 잔액은 `balance N 값` 으로 맞춘다. 값은 그 테스터에게 묶인 포인트보다 커야 한다.

## API 계약 대비 구현 차이
없음.
- 앱은 `userIds` 를 `12,15` 로 보낸다.
- 서버는 반복 형식도 받는다고 합의했다.
- 실서버 연동은 서버 N7 배포 후에 확인한다.
