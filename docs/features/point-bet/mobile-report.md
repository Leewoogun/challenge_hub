# Mobile Report — point-bet

- 작성: mobile(challenge-app 레포 세션), 2026-12-01 · 최종 갱신 2026-12-10
- 기준 문서: [spec.md](./spec.md)(P1~P20) · [api-contract.md](./api-contract.md)(**confirmed**, 2026-12-10 P15·P19·P20) · [design.md](./design.md)(**확정** 2026-12-10) · group-challenge G29(spec·api-contract·design 폐기 표시)
- 진행 단계: **T-M1 · T-M2 · T-M3 · G29 앱 반영 완료.** Android·iOS 단위 테스트 전부 통과. 커밋 안 함

## 구현 요약

### T-M1 Data/Domain
- **Domain**
  - `Bet` sealed interface(`Text(content)` / `Point(amount)`)를 새로 두었다.
  - 내기 필드 이름을 전 모델에서 `bet: Bet` 로 통일했다(`penalty`·`betContent`·`bet: String` 교체). 대상: `ActiveChallenge`·`ReceivedChallenge`·`WaitingChallenge`·`ChallengeHistory`·`ChallengeDetail`·`ChallengeCreateInput`·`ChallengeCardInfo`·`FriendOngoingChallenge`·`FriendPastChallenge`.
  - 새 필드: `ChallengeDetail.pot`·`settlementSentence`(P15), `ChallengeParticipant.payout`, `ActiveChallenge.myPayout`, `ChallengeHistory.myPayout`, `ChallengeCardInfo.myPayout`(홈·보관함 카드 공용).
  - `UserInfoRepository.getMyPoints()`. 잔액은 프로필 캐시(`UserInfo`, CACHE_FIRST)에 넣지 않고 매번 `/users/me` 를 조회한다(계약 §0.3).
  - `MyPageData.myPoints`: 합성은 `GetMyPageDataUseCase` 에서 한다.
- **Remote**
  - `BetTypeDto`(닫힌 집합)를 두고, 8개 DTO 를 3필드로 바꿨다. `pot`·`payout`·`myPayout`·`settlementSentence`·`UserInfoData.points` 를 추가했다.
  - 조합 검증은 `betOf()` 한 곳에서 한다. 어긋나면 목록은 항목 제외(받은 도전장·시작 대기는 `droppedCount` 집계), 상세는 null(에러 경로).
  - 생성 body 는 반대쪽 필드를 명시적 null 로 보낸다.
  - `points` 키가 빠지면 잔액 조회만 실패시키고 프로필은 살린다.

### G29(P20) — 거절 규칙 고정
- `rejectRule` 을 요청·응답 DTO, 도메인 4모델, `RejectRule`·`RejectRuleDto` enum 에서 모두 지웠다.
- 생성 step 1 `RejectRuleSelector`·`RejectRuleText` 를 삭제했다. step 2 `거절 시` 행은 3명 이상이면 고정 라벨 `남은 사람끼리 진행` 으로 남긴다(`:core:ui REJECT_RULE_TEXT`).
- 홈 그룹 거절 확인 다이얼로그를 삭제했다(`HomeModalEffect`·`requestReject`·`needsRejectConfirm` 제거). 그룹도 1:1 처럼 바로 거절한다.
- 맹세 CTA 위 안내와 상세 참가 현황 안내에서 파기 분기를 지웠다. `canStartNow` 는 그대로 서버값이다.

### T-M2 생성 (design §2)
- 내기 토글 `직접 적기`(기본) / `포인트 걸기`(`SelectedButton` × 2). 토글을 바꿔도 반대쪽 입력을 기억하고, 보낼 때는 고른 쪽만 보낸다.
- 포인트 입력
  - 라벨 줄 오른쪽 `내 포인트 n`, 숫자 키패드, 입력 중에도 천 단위 쉼표(`VisualTransformation`), 단위 suffix `포인트`.
  - 숫자만 남기고 앞자리 0 을 지우며 9자리 상한.
  - 금액 > 잔액이면 error 테두리 2dp + `포인트가 부족해요. 내 포인트까지만 걸 수 있어요`. 빈칸·0 은 안내 없이 비활성.
- 잔액: 화면 진입 시 조회하고, 신청 실패 시 다시 조회한다. 조회 실패면 `—` 를 두고 상한 검사를 서버(700)에 맡긴다.
- 계약서 `내기` 행: `1인당 10,000 포인트`.
- 디자인시스템 `ChallengeInputField` 에 `isError`·`visualTransformation` 인자를 추가했다(범용 프리미티브).

### T-M3 맹세·상세·카드·마이페이지
- **맹세**
  - `내기` 행 `1인당 n 포인트`, `정산` 행(`settlementSentence`, non-null 일 때만, `ContractCard.settlementSentence` 슬롯).
  - 잔액 충분이면 CTA 위 `내 포인트 n · 서명하면 n 포인트가 바로 빠져요`.
  - 잔액 부족이면 미션·서명·CTA 대신 `InsufficientPointsCard`(거절 버튼 없음, P17).
  - 잔액은 진입 시 조회하고, 수락 실패(705 등) 시 다시 조회한다.
- **상세**
  - 계약서 카드에 `1인당` 내기 · 판돈 행(시작 대기 `지금 판돈 · 서명한 사람 몫` / 그 외 `판돈`, 서버 `pot`) · `정산` 행.
  - 헤더 헤드라인 아래 `받은 포인트 +n / 0`(내 `payout` non-null 일 때만).
  - G21 결과 카드: `payout > 0` 인 사람만 이름 옆 `+금액`(사람마다 서버 값). 띠는 `판돈 n 포인트를 나눠 가졌어요` / `받을 사람이 없어 판돈 n 포인트가 사라졌어요`이며, 고르는 기준은 payout 값뿐이다.
  - 기권 다이얼로그는 POINT 면 끝에 `걸었던 포인트는 돌려받지 못해요.`(P16).
- **카드**
  - 내기 띠 `내기: 10,000 포인트`(홈 진행 중·받은 도전장·시작 대기·보관함·친구 전적 공용 `Bet.text`).
  - 홈 결과 카드·보관함 카드 띠 오른쪽에 `받은 포인트 +n / 0`(`myPayout != null` 일 때만, `ChallengePenaltyArea.trailing`).
- **마이페이지**: 프로필 카드 아래 `내 포인트` 줄(`MyPointsCard`, 눌리지 않음, 진입마다 조회, 실패 `—`).
- **분배 계산 없음**: 추가된 main 코드에 나눗셈·`floor` 0건(grep — 유일한 일치는 KDoc 의 "이긴 사람 / 진 사람").

## 계약 리뷰 (소비자 관점) — 2026-12-01 backend(`challenge-server-02`)에 제안 7건 송부

| # | 제안 | 근거(앱 실측) |
|---|---|---|
| A | 모든 엔드포인트의 내기 필드명을 `betType`/`betContent`/`betPoint` 로 통일한다(`bet` → `betContent`) | `/active`·`/waiting`·`/history`·친구 전적 2종은 `bet`, 상세·`/received`·생성 body 는 `betContent` 로 섞여 있다 |
| B | 친구 전적 `GET /friends/{id}/record`(ongoing·past)·`GET /friends/{id}/challenges` 항목에도 내기 3필드를 둔다. 지급액은 받지 않는다 | 두 DTO 모두 `bet` 이 있다. 계약 §7 목록에 빠져 있다 |
| C | `/active` 항목에 `myPayout: Long?` 를 둔다(`/history` 와 같은 의미) | 홈은 `status=COMPLETED` 카드에 결과를 그린다. 보관함으로 넘어가기 전 홈에서도 받은 포인트를 보여야 한다 |
| D | null 의미를 고정한다. ① TEXT ⇔ `betContent` non-null & `betPoint` null(POINT 는 반대) ② `pot` null ⇔ TEXT ③ 정산된 판의 SIGNED 참가자 `payout` 은 전원 non-null(소멸 판도 0) ④ 진행 중 그룹 기권자는 종료 전까지 null ⑤ `/history` `myPayout` null ⇔ TEXT | 앱은 ③ 으로 "정산 전" 과 "0 포인트" 를 구분한다. ① 을 어긴 항목은 목록에서 제외하고, 상세는 에러로 처리한다(기존 deadline 정책과 같다) |
| E | 앱은 `/users/me` 를 다시 조회한다: 생성·맹세 화면 진입 시, 그리고 생성·수락·취소·1:1 기권 요청 뒤(**성공과 실패 모두**). 그래서 잔액 부족 전용 에러 코드는 요청하지 않는다. 700/705 잔액 부족 문구 톤만 맞춘다 | 앱은 에러 code 로 분기하지 않고 서버 message 를 그대로 띄운다(`suspendOnFailureWithErrorHandling`) |
| F | 생성 body 의 키 누락과 명시적 `null` 을 똑같이 받는다 | 앱 Json 이 `encodeDefaults=true` 라 null 필드를 키째 보낸다 |
| G | 금액 필드(`betPoint`·`pot`·`payout`·`myPayout`·`points`)는 JSON number 로 보낸다 | 앱은 Long 으로 받는다 |

§0.4 근거 제공: 옛 앱은 `bet`/`betContent` 를 non-null(기본값 `""`)로 선언했고 `coerceInputValues` 가 꺼져 있다. 그래서 명시적 null 이 오면 그 응답 **전체**가 파싱에 실패한다(`KtorfitModule.provideJson` 실측).

## 사용한 모바일 레포 스킬
- `modify-feature`: T-M1·P15/G29·T-M2·T-M3 진행 틀(영향 레이어 분석 → 레이어별 수정 → 경계면 확인)
- `design-system`: Compose UI 작성 규칙(토큰·타이포·`@ThemePreviews`). 새/수정 Composable 마다 Preview 를 추가했다(포인트 분기별)

## 변경된 파일
- `git status` 기준 수정 98 · 신규 14 · 삭제 2.
- 신규 main: `Bet.kt`, `BetTypeDto.kt`, `BetMappers.kt`, `BetText.kt`, `BetTypeToggle.kt`, `BetPointInput.kt`, `InsufficientPointsCard.kt`, `MyPointsCard.kt`
- 신규 test: `BetMappersTest`, `PointBetSerializationTest`, `UserInfoRemoteDataSourceImplTest`, `BetTextTest`, create·oath `FakeUserInfoRepository`
- 삭제: `RejectRuleSelector.kt`, `RejectRuleText.kt`(G29)

## 테스트 결과 (2026-12-10 07:34~07:37Z 실행 · XML 기준 · 모듈 18개)
| 타깃 | tests | failures+errors | skipped |
|---|---|---|---|
| Android/JVM (`testDebugUnitTest` 16 + `jvmTest` 2) | **673** | 0 | 0 |
| iOS (`iosSimulatorArm64Test`) | **673** | 0 | 0 |

- 모듈: domain:model·usecase, remote:model·mapper·datasource, data:repositoryImpl, core:ui, feature:home·challenge(create·detail·oath·verify)·friends(record·list)·mypage(archive·mypage)·main·login. XML timestamp 전부 이번 실행이다(stale 없음).
- 컴파일: 영향 모듈 전체 `compileCommonMainKotlinMetadata`·`:core:designsystem:compileDebugKotlinAndroid`·`:composeApp:compileDebugKotlinAndroid` 모두 `BUILD SUCCESSFUL`.
- T-M1 시점(07:05~07:10Z)에는 662/662였다. 이후 G29 테스트 삭제·대체와 포인트 테스트 추가로 673이 됐다.
- iOS 테스트 컴파일을 막던 **기존** 백틱 테스트명 22건(`,`·`()` 포함 — Kotlin/Native 불허)은 이름만 고쳤다: `ChallengeRemoteDataSourceImplTest` 8 · `LoginRemoteDataSourceImplTest` 6 · `UserInfoRepositoryImplTest` 5 · `FcmTokenRepositoryImplTest` 3.
- ⚠️ 화면은 Compose Preview 만 작성했다. 실기기·에뮬레이터 육안 확인과 로컬 서버 연동 확인은 하지 않았다.

## Working tree 상태
- 작업 브랜치: `feature/포인트#5`(새로 만든 게 아님)
- 변경분: 모두 unstaged. 커밋·푸시·PR 생성 안 함
- ⚠️ 커밋 메모: 사용자가 #5 로 커밋할 때 **#4(group-challenge) 후속인 G29 변경이 섞인다.** G29 를 따로 떼려면 아래 파일들의 `rejectRule`/`RejectRule`/거절 확인 다이얼로그 관련 hunk 가 대상이다. 다만 같은 파일에 포인트 변경도 들어 있어 파일 단위로는 분리되지 않는다.
  - 데이터: `ChallengeCreateBody`·`ChallengeDetailResponse`·`ReceivedChallengesResponse`·`WaitingChallengesResponse`·`ChallengeMemberDto`(RejectRuleDto 삭제), 매퍼 `ChallengeDetailMapper`·`ChallengeMappers`·`GroupChallengeMappers`, 도메인 `GroupChallengeTerms`(RejectRule 삭제)·`ChallengeDetail`·`ReceivedChallenge`·`WaitingChallenge`·`ChallengeCreateInput`
  - 화면: 생성 `RejectRuleSelector`·`RejectRuleText`(삭제)·`ChallengeCreateState`·`ChallengeCreateViewModel`·`ChallengeCreateRoute`·`MissionInputScreen`·`OathScreen`, 홈 `HomeUiEffect`·`HomeViewModel`·`HomeRoute`·`HomeUiState`, 맹세 `OathState`, 상세 `ChallengeDetailState`·`ParticipationCard`, `:core:ui RejectRuleLabel`(`REJECT_RULE_TEXT`)·`ContractCard`
  - 테스트: 위 모듈들의 ViewModel·매퍼·직렬화 테스트

## 미해결 이슈
- 실기기 확인 미실시(위 ⚠️). 로컬 서버(`172.30.1.64:8080`)는 응답 중이라 바로 확인할 수 있다.
- 마이페이지는 프로필 캐시가 없을 때(첫 진입) `/users/me` 를 2번 부른다(프로필 1 + 잔액 1). 잔액을 프로필 캐시에 넣지 않기로 한 결과이며, 캐시가 있으면 잔액 1번뿐이다.
- 잔액 조회 실패는 화면마다 스낵바 없이 `—`(생성·마이페이지)나 안내 생략(맹세)으로만 처리한다. 상한 검사는 서버 700/705 에 맡긴다(design §2.3).

## API 계약 대비 구현 차이
없음. 계약 반영 위치: A §0.2, B §8, C §7, D §0.4, E §1, F §2, G §0.5 · P15 §3 `settlementSentence` · G29 `rejectRule` 삭제(요청·응답)
