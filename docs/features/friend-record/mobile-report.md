# Mobile Report — friend-record

- 작성: 2026-11-17 fr-mobile
- 계약: api-contract.md `confirmed` (파일 확인 후 착수) / 디자인: design.md 최종본(fr-design 재통지분, §3.1.4 재대결 CTA 포함)

## 구현 요약
- **T-M1 Domain/Data/Remote** — 사용자 커밋 `34cad16`. Friends 계열(Api·RemoteDataSource·Repository)에 메서드 2개(`getFriendRecord`, `getFriendChallenges`) 추가. 새 Api/Repository 없음. 도메인 `FriendRecord`·`FriendScore`·`FriendOngoingChallenge`·`FriendChallengeStatus`·`FriendPastChallenge`·`FriendChallengePage`. 커서 목록은 `GetFriendChallengesUseCase`(PaginatedUseCase, size 20). 다음 키는 응답 `nextChallengeId` 그대로, 멈춤은 `isPageEnd` 만.
  - `sentByMe` 는 DTO 에 **기본값 없음**. 키가 빠지면 역직렬화 실패로 고정했다(테스트).
  - 스코어 4값에서 다른 값을 파생하는 프로퍼티 없음.
  - §1 단건 UseCase 는 만들지 않았다. 레포 관례상 VM 이 Repository 를 직접 호출한다.
- **T-M3 생성 화면 선택 상대** — `Route.Challenge.Create(opponentId: Long? = null)`. 기존 호출부 3곳(홈 ×2, 보관함)은 `Create()` 로만 바꿨고 동작은 그대로다. 생성 VM 에 `@InjectedParam opponentId: Long?` 추가.
  - 지정 진입: 친구 로드 후 MissionInput 으로 시작한다. 대조가 끝날 때까지 Loading 이라 FriendPick 이 깜빡이지 않는다. 미션 입력에서 뒤로 가면 `NavigateBack` 으로 화면을 나간다. 목록에 그 친구가 없으면 FriendPick(선택 없음)이다.
- **T-M2 친구 전적 화면** — 신규 모듈 `:feature:friends:record`, `Route.Friends.Record(friendId)`.
  - 친구 목록 `FriendListItem` 카드 전체 클릭 → 이 화면.
  - 첫 로드는 §1 + §2 첫 쪽을 한 단위로 받는다(`combine`, 병렬). 둘 다 와야 그리고, 하나라도 실패하면 Error(EmptyStateCard, message 그대로, 다시 시도 = 둘 다 재호출). error code 분기 없음.
  - Empty = §2 첫 쪽 `[]` && `ongoing` `[]`. 스코어로 판별하지 않는다. muted·보조 줄은 스코어 4값 기준(design §3.1.1, 두 축 분리).
  - 스코어 `myWins : friendWins` 그대로. 내 승 `text.point`, 친구 승 `text.primary`. 보조 줄은 0인 항목을 빼고 `RESULT_BOTH_LOSE_TEXT` 를 쓴다.
  - 재대결 CTA(D8): 스코어 행이 그려질 때 항상 노출. 빈 상태 CTA 와 콜백 공유 → `Route.Challenge.Create(opponentId = friendId)`.
  - 진행 중 탭: `PENDING && !sentByMe` → `Route.Challenge.Oath`, 그 외 → `Route.Challenge.Detail`(spec D5). 판정은 UiState `routeOf`. 지난 카드 탭 → Detail.
  - 다음 쪽: `PaginationEffect` → `nextPage()`. 실패하면 목록 유지 + 스낵바.
  - 공용 컴포넌트 확장(기존 호출부 무변경): `ChallengeCardHeader` 에 `leadingText` 오버로드, `ChallengeCardMissionRow` 에 `mission: String?` + `emptyMissionText`, `ChallengeCardContainer` 에 cardInfo 없는 오버로드. 세 파일 모두 `@ThemePreviews` 추가.
- **T-M4** — `FriendRecordViewModelTest` 20건, `ChallengeCreateViewModelTest` +5건.

## 사용한 모바일 레포 스킬
child 세션(cwd = challenge-app)에 위임했다. 스킬 도구 호출은 두 번 다 에러를 냈고, child 가 SKILL.md 를 직접 읽고 그 절차를 따랐다.
- `domain`, `data-remote`, `test-usecase`: T-M1
- `modify-feature`, `test-viewmodel`: T-M3
- `feature`, `viewmodel`, `navigation`, `test-viewmodel`, `design-system`: T-M2·T-M4. `generate-feature.sh` 는 중첩 모듈(`feature/friends/record`)을 만들 수 없어서 쓰지 않고, friends/search·notification 을 본떠 수동 생성했다.

## 변경된 파일
**T-M1** (커밋 `34cad16`)
- 신규 `domain/model/.../friend/FriendRecord.kt`
- 신규 `domain/model/.../friend/FriendChallengePage.kt`
- 신규 `domain/usecase/.../GetFriendChallengesUseCase.kt`
- 신규 `remote/model/.../friend/FriendRecordResponse.kt`
- 신규 `remote/model/.../friend/FriendChallengesResponse.kt`
- 수정 `FriendsApi`, `FriendsRemoteDataSource(+Impl)`, `FriendsRepository(+Impl)`, `FriendMappers`, `UseCaseModule`
- 수정: FakeFriendsRepository 3곳(create, friends/list, friends/search) — 인터페이스 확장에 맞춤
- 테스트: `FriendRecordResponseTest`, `FriendChallengesResponseTest`, `FriendRecordMappersTest`, `GetFriendChallengesUseCaseTest`

**T-M3** (미커밋)
- `feature/challenge/create/build.gradle.kts`(commonTest `koin-test`), 테스트 `ChallengeCreateViewModelKoinTest.kt`(신규)
- `core/navigation/.../Route.kt`
- `feature/home/.../HomeRoute.kt`
- `feature/mypage/archive/.../ArchiveRoute.kt`
- `feature/main/.../MainScreen.kt`
- `feature/challenge/create/.../ChallengeCreateRoute.kt`, `ChallengeCreateViewModel.kt`, `contract/ChallengeCreateState.kt`
- 테스트: `ChallengeCreateViewModelTest.kt`

**T-M2·T-M4** (미커밋)
- 신규 `feature/friends/record/` 모듈 전체
  - Route, ViewModel, PreviewFixtures
  - contract 2개, di
  - screen 4개(Data / Loading / Error / Empty)
  - component 7개
  - commonTest 2개(FakeFriendsRepository, FriendRecordViewModelTest)
- 수정: `settings.gradle.kts`, `feature/main/build.gradle.kts`, `MainScreen.kt`, `Route.kt`, `composeApp/build.gradle.kts`, `composeApp/.../App.kt`(Koin 모듈 등록)
- 수정: `core/ui/.../card/ChallengeCardContainer.kt`, `card/component/ChallengeCardHeader.kt`, `card/component/ChallengeCardMissionRow.kt`
- 수정: `feature/friends/list/.../FriendsRoute.kt`, `component/FriendListItem.kt`, `component/FriendsListSection.kt`, `screen/FriendsScreen.kt`

## 테스트 결과
판정은 로그의 `BUILD SUCCESSFUL` 과 test-results XML 직접 집계다(시각은 KST).

| 모듈 | Android | iOS | 시각 |
|---|---|---|---|
| `:feature:friends:record` | 20/20 | 20/20 | 11-17 09:05 / 09:06 |
| `:feature:challenge:create` | 33/33 (기존 26 + VM 5 + Koin 2) | 33/33 | 11-17 09:10 |
| `:feature:friends:list` | 9/9 | 9/9 | 11-17 09:05 / 09:06 |
| `:feature:home` | 24/24 | (이번 미실행) | 11-17 09:05 |
| `:feature:mypage:archive` | 25/25 | (이번 미실행) | 11-17 09:05 |
| `:domain:usecase` | jvm 15/15 | 15/15 | 11-16 16:25 |
| `:remote:mapper` | 118/118 | 118/118 | 11-16 16:25 |
| `:remote:model` | 34/34 | 34/34 | 11-16 16:25 |
| `:remote:datasource` | 39/39 (`--rerun-tasks`) | 미실행 | 11-17 08:29 |
| `:data:repositoryImpl` | 15/15 (`--rerun-tasks`) | — | 11-17 08:29 |
| `:feature:friends:search` | 15/15 | — | 11-16 16:25 |

- 실패 0. 행 합계: Android(jvm 포함) 347/347, iOS 229/229.
- **nullable `@InjectedParam` 런타임 해석** — `ChallengeCreateViewModelKoinTest` 2건으로 고정했다. KSP 가 생성한 `ChallengeCreateModule().module` 을 `koinApplication` 으로 띄우고 `koin.get { parametersOf(null) }` → FriendPick(기존 진입), `{ parametersOf(7L) }` → MissionInput 을 확인했다. 생성 코드는 `viewModel() { (opponentId : kotlin.Long?) -> ChallengeCreateViewModel(opponentId, …) }` 로, `getOrNull` 이 아니라 ParametersHolder 구조분해로 꺼낸다. `koin-test`(4.1.0, 이미 버전 카탈로그에 있었음) 를 create 모듈 commonTest 에 추가했다. 소스로도 확인됨(pm): Koin 4.1.0 `ParametersHolder.kt:41-47` 은 `i < _values.size` 면 `_values[i] as T`, `parametersOf(null)`(:163)은 `[null]` 이라 null 이 그대로 `Long?` 으로 나온다 — **해소**.
- Android 빌드: ok. `:composeApp:compileDebugKotlinAndroid`, `:feature:main`, `:core:ui`, `:feature:challenge:detail`, `:feature:home`, `:feature:mypage:archive` 컴파일 성공(build4.log BUILD SUCCESSFUL, 11-17).
- iOS 빌드: 위 모듈별 `iosSimulatorArm64Test` 는 ok. `:composeApp:linkDebugFrameworkIosSimulatorArm64` 는 미실행. `:remote:datasource` iOS 는 기존 결함(백로그)으로 컴파일할 수 없어 돌리지 않았다.

## Working tree 상태
- 작업 브랜치: `feature/친구전적#3` (`develop` 에서 분기, pm 지시)
- T-M1 은 사용자가 커밋했다(`34cad16`). T-M3·T-M2·T-M4 변경분은 **unstaged 그대로** 둔다. 커밋·푸시·PR 은 하지 않았다.

## 미해결 이슈
- **실기 미확인**: 전 화면을 앱에서 실제로 띄워 보지 않았다. 아래는 실기에서만 확인된다.
  - 실서버 왕복. 서버는 로컬 미배포 상태다.
- design.md 에 없던 결정 6건(내 승 `text.point`, leading 헤더 🔥 유지, 간격 12/16/20dp·빈 상태 Column, 다음 쪽 스피너 `!isPageEnd` 상시, 숫자 tabular, 재진입 실패 시 Data 면 스낵바만) — **해소**: fr-design 이 전부 현 코드 유지로 판정하고 design.md 를 구현에 맞춰 갱신했다(2026-11-17).
- child 는 Lovable `friend-record.tsx` 와 spec 을 읽지 않았다(시간 제한). design.md·계약만 보고 구현했다.

## API 계약 대비 구현 차이
- 없음. 한 가지만 적어 둔다: ongoing 에서 `deadline` 파싱이 실패한 항목은 버린다. 홈 진행 중 목록과 같은 처리이고, 도메인 `deadline` 을 non-null 로 두기 위해서다. 서버는 non-null 로 내려주므로 정상 응답에서는 발생하지 않는다.
