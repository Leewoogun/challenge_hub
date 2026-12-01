# Mobile Report — group-challenge

- 작성: gc-mobile, 2026-11-18
- 기준 문서: [spec.md](./spec.md)(G1~G28) · [design.md](./design.md)(확정본, 13:04 이력까지) · [api-contract.md](./api-contract.md)(**confirmed** + confirmed 후 추가 2건: §10 `others[].profileImageUrl`, §9 `members[].isChallenger` 문서 정정)

## 구현 요약
T-M1~T-M7 과 모바일 수용 기준을 모두 구현했다. 1:1 은 "참가자 2명인 그룹"으로 같은 코드 경로를 탄다. 1:1 화면이 바뀐 곳은 design §10 에 적힌 의도된 변화(아래 표)뿐이다.

| 태스크 | 내용 |
|---|---|
| T-M1 Domain/Data/Remote | 옛 필드는 모두 삭제했다(하위 호환 없음): 상세 `me`/`opponent`/`myResult`/`forfeitedBy`/계약서 서명 4필드, 진행 중 `opponent`, 보관함 `opponentNickname`/`opponentMission`, 기권 `result`.<br>새로 받는 값: 상세 `participants[]`·`rejectRule`·`ruleSentence`·`canStartNow`, 진행 중 `others[]`, 보관함 `others[]`, 받은 도전장 `participantCount`·`rejectRule`·`members[]`, 친구 전적 `participantCount`·`myResponse`.<br>신규 API: `POST /challenges/{id}/start`, `GET /challenges/waiting`.<br>🔴 `GET /verifications` 를 삭제했다. 그래서 `GetChallengeDetailDataUseCase` 는 상세 1회 호출로 `Flow<ChallengeDetail>` 을 반환한다.<br>그 밖에 `PushEvent.ChallengeStarted`(목적지 = 상세), 생성 요청 `opponentIds`·`rejectRule` |
| T-M2 생성 | 친구 다중 선택(최대 4명, 선택 순서 = `opponentIds`, 체크 원, 하단 CTA 3종), 3명 이상이면 거절 규칙 선택(숨겨도 값은 기억), 계약서 step 2 의 `함께하는 사람` 행과 `거절 시 · 라벨` 한 줄(G24 — 문장 사본 없음). `Route.Challenge.Create(preselectedFriendId)` 는 미리 고른 채 step 0 에서 시작 |
| T-M3 맹세 | 공용 `:core:ui SignerList`(G17, 1:1 포함), 3명 이상이면 신청자 행·함께하는 사람 행·사람별 미션 행, `ruleSentence` 는 non-null 일 때만 그린다. CTA 위 안내 2종 |
| T-M4 상세 | N명 헤더(3명 이상은 아바타 한 줄, 기권자는 흐림+채도 0), `parties` 수만큼 미션 카드(응답·인증·기권 pill), 계약서 서명자 명단, 참가 현황(PENDING 일 때만), 지금 시작 하단 바 + 바텀시트(`canStartNow` 만 본다), 그룹 결과 카드(`outcome` 만 본다, 내기 방향 문장, G22 면제), 기권 다이얼로그 문구 1명/2명+, `BOTH_LOSE` 2명 `양측 패배` / 3명+ `전원 패배` |
| T-M5 홈 | 시작 대기 섹션(G19·G20, 0건이면 숨김, 1:1 보낸 도전장 포함, 홈엔 버튼 없이 `지금 시작할 수 있어요` 안내만), 받은 도전장에 `나 포함 n명`·다른 초대자 응답 줄, CANCEL_ALL 그룹 거절 확인 다이얼로그, 3명 이상 진행 중·최근 결과 카드(`vs 민수 외 n명`, `함께하는 사람` 아바타 스택). 공용 `ChallengeCardInfo.others[]` |
| T-M6 보관함·친구 전적 | 보관함 그룹 카드(`함께한 사람: …`, `전원 패배`), 친구 전적 지난·진행 중 카드에 `{n}명 챌린지` 칩, 진행 중 라벨 4종(G27), 탭 목적지 `myResponse == WAITING` → 맹세 / 그 외 → 상세 |
| T-M7 테스트 | 아래 "테스트 결과" |
| 알림 | `CHALLENGE_STARTED` visual = ACCEPTED 와 같다(design §5.4, 한계 주석 남김) |

### 1:1 회귀 — 의도된 변화(design §10)만
- 생성 step 0: 친구를 탭한 뒤 CTA 를 누르는 2단계로 바뀌었다. 부제가 바뀌었고, 오른쪽 chevron 이 체크 원으로 바뀌었다.
- 맹세·상세 계약서: 서명 블록이 서명자 명단 모양으로 바뀌었다(G17).
- 홈: 보낸 1:1 도전장이 상대가 수락하기 전까지 "시작 대기" 섹션에 보인다(G20).
- 상세: 시작 대기 상태에서 참가 현황 카드가 보인다.
- 친구 전적 → 생성: 친구를 미리 고른 채 step 0 으로 들어간다. 부수 효과로, 미션 단계에서 뒤로 가면 화면을 닫지 않고 친구 선택으로 돌아간다.
- 그대로인 것: 헤더 VS 카드, 헤드라인, 기권 문구(남은 사람 1명이면 기존 `FORFEIT_DIALOG_MESSAGE`), 받은 도전장 카드, 진행 중 카드. 1:1 에서 상대가 거절하면 VS 상대로 그대로 둔다(design §1-4 1:1 예외, pm 승인 12:49).

## 사용한 모바일 레포 스킬
코드 편집은 모두 `cd challenge-app && claude -p` 로 child 에 위임했다(**10회**, 모두 exit 0. 그중 1회는 테스트 픽스처만, 1회는 생성 CTA 바만 고쳤다). child 는 Edit/Write 만 했다. 빌드·테스트는 본체에서 background 로 돌리고, 로그 끝 줄과 XML 을 직접 폴링해 확인했다.
- `modify-feature`: 9회 전부의 진행 틀
- `data-remote` / `domain`: T-M1 의 DTO·Mapper·DataSource·Repository·UseCase
- `design-system`: T-M2~T-M7 화면 전부. `ChallengeTheme` 만 쓰고, 새 Composable 에는 `@ThemePreviews` 를 붙였다
- `viewmodel` / `test-viewmodel`: 생성·맹세·상세·홈·친구 전적 VM 과 그 테스트
- `test-usecase`: 매퍼와 wire fixture 테스트

## 변경된 파일
challenge-app 에서 145 경로가 바뀌었다(수정 117 · 신규 24 · 삭제 2 · 이름 변경 2, `git diff --stat HEAD` 기준 121 files, +5737 / −2201). 새 모듈은 없다(settings 35개 그대로).
- **신규**
  - `:core:ui`: `SignerList`, `ResponseStatusPill`, `RejectRuleLabel`(거절 규칙 라벨의 단일 출처 — 생성·상세 공용), `card/component/MemberAvatarStack`, `ChallengeCardOthersRow`
  - `:domain:model`: `GroupChallengeTerms`(`RejectRule`·`ParticipantResponse`·`ChallengeMember`), `WaitingChallenge`
  - `:remote:*`: `ChallengeMemberDto`, `WaitingChallengesResponse`, `StartChallengeResponse`, `GroupChallengeMappers`
  - create: `RejectRuleSelector`, `RejectRuleText`
  - detail: `ParticipationCard`, `StartNowBar`, `StartNowSheet`, `GroupResultCard`, `NameStack`, `DimmedAvatar`
  - home: `WaitingChallengeCard`
  - 테스트: `GroupChallengeSerializationTest`, `WaitingChallengeMapperTest`, `ChallengeCardInfoTest`, `ChallengeCardGroupTest`
- **삭제**: detail `SignatureColumn.kt`(서명자 명단으로 대체), detail 테스트 `FakeVerificationRepository.kt`
- **이름 변경**(`git mv` 라 index 에 staged): `ChallengeVerifications.kt` → `VerificationResult.kt`, `ChallengeVerificationsResponse.kt` → `VerificationResultDto.kt`
- **주요 수정**: `:core:navigation Route.Challenge.Create`, `:core:ui ContractCard`(`partyLabel`·`challengerNickname`·`extraMissionRows`·`rejectRuleLabel`·`ruleSentence`), `ChallengeOutcomePill`(`label` 인자 — 카드 안 사본 제거), `ChallengeCard`/`card/*`, `:core:push PushEvent`·`PushEventRoute`, `composeApp App.kt`(사진 경로 주석 `{party}` → `{userId}` — 앱이 경로를 조립하는 곳은 0건), 그 외 각 feature 의 State·VM·Screen·Route·component·테스트

## 테스트 결과
판정은 로그의 `BUILD SUCCESSFUL`(최종 실행 `b7.log`, 3m 23s) 과 test-results XML 직접 집계다(KST 11-18). 시각이 13:01 인 행은 최종 실행에서 `UP-TO-DATE` 였다 — 입력이 13:01 실행 이후 바뀌지 않았다는 뜻이고, 그 결과를 그대로 쓴다.

| 모듈 | Android / jvm | iOS | 시각 |
|---|---|---|---|
| `:domain:model` | jvm 11/11 | 11/11 | 13:01 / 13:14 |
| `:domain:usecase` | jvm 15/15 | 15/15 | 13:13 / 13:14 |
| `:remote:model` | 40/40 | 40/40 | 13:13 / 13:14 |
| `:remote:mapper` | 140/140 | 140/140 | 13:01 |
| `:remote:datasource` | 42/42 | 미실행(기존 결함) | 13:14 |
| `:data:repositoryImpl` | 15/15 | — | 13:15 |
| `:core:push` | 32/32 | 32/32 | 13:13 / 13:14 |
| `:core:ui` | 9/9 | 9/9 | 13:14 |
| `:feature:challenge:create` | 43/43 | 43/43 | 13:14 / 13:15 |
| `:feature:challenge:oath` | 25/25 | 25/25 | 13:14 / 13:15 |
| `:feature:challenge:detail` | 91/91 | 91/91 | 13:14 / 13:15 |
| `:feature:challenge:verify` | 21/21 | — | 13:14 |
| `:feature:home` | 45/45 | 45/45 | 13:14 / 13:15 |
| `:feature:mypage:archive` | 26/26 | 26/26 | 13:14 / 13:15 |
| `:feature:friends:record` | 29/29 | 29/29 | 13:14 / 13:15 |
| `:feature:notification` | 46/46 | 46/46 | 13:14 / 13:15 |
| `:feature:main` | 18/18 | — | 13:16 |

- **단위 테스트: Android(jvm 포함) 648/648, iOS 552/552, 실패 0 · 스킵 0.**
- 13:21 추가 실행: design §2.1 확정분(생성 친구 선택 하단 CTA 바 — 배경 `background.screen` 90% + 상단 1dp `line.border`, blur 없음)을 반영한 뒤 `:feature:challenge:create` Android 43/43 · iOS 43/43, `:composeApp:compileDebugKotlinAndroid` BUILD SUCCESSFUL. 테스트 수는 위 집계와 같다. child 위임은 이 건까지 **10회**다
- 실행 중 실패가 한 번 있었다: T-M1 직후 `:remote:model` `WireDateTimeSerializersTest` 6건이 `MissingFieldException` 으로 실패했다. 픽스처에 새 필수 키(`participantCount`·`rejectRule`)가 빠져 있었고, child 가 픽스처만 고친 뒤 40/40 이 됐다.
- Android 빌드: ok — `:composeApp:compileDebugKotlinAndroid` 실행, BUILD SUCCESSFUL
- iOS 빌드: ok — `:composeApp:linkDebugFrameworkIosSimulatorArm64` 실행, BUILD SUCCESSFUL. `:remote:datasource` iOS 테스트는 기존 결함(백로그)으로 돌리지 않았다
- 실기기·서버 왕복 실행은 하지 않았다(서버 실기동 왕복은 backend-report 소관)

## Working tree 상태
- 작업 브랜치: `feature/그룹챌린지#4` — pm 지시로 `develop`(`238a1f5`, clean)에서 새로 땄다(사용자 명명 관례)
- 변경분은 unstaged 로 두었다. 예외는 `git mv` 이름 변경 2건으로, index 에 staged 돼 있다. 커밋·푸시·PR 은 하지 않았다

## 미해결 이슈
- **실기기 육안 확인 안 함**: 작은 서명 칸(96dp, 패딩을 빼면 약 72dp)의 `불러오기 실패` 문구가 폰트에 따라 2줄로 꺾일 수 있다. 5명 상세의 세로 길이(design §8-④ 열린 항목)도 실기에서 확인해야 한다
- **알림 문구**: §15 그룹 알림 문구는 사용자 확인 중이다. 앱은 서버가 박제한 문구를 그릴 뿐이라 앱 변경은 없다. 단 `NotificationCard` 의 `CHALLENGE_STARTED` Preview 본문은 child 가 지어낸 문구(`계약 완료. 지연님 외 2명과의 맹세가 시작됐습니다`)라 계약 초안과 다르다. Preview 전용이다
- **`ChallengeCardInfo` 홈/보관함 구분**: 그룹 카드가 아바타 스택(홈)을 그릴지 이름 나열(보관함)을 할지를 `myVerification != null`(홈에만 있는 값)로 가른다. 동작은 맞지만 암묵적이다. 정리성 작업 때 명시적인 구분 값으로 바꿀 후보다
- **ruleSentence Preview**: G24 를 지키려고 Preview 에는 정식 문장 대신 `미리보기 문장 — …` 임시 문구를 넣었다

## API 계약 대비 구현 차이
없다. confirmed 이후 계약에 생긴 변화 2건은 gc-mobile 이 요청했고, gc-backend 가 계약과 change-log 에 반영한 뒤 앱에 넣었다:
1. §10 `others[].profileImageUrl` 추가 — 홈 3명+ 카드의 아바타 스택용
2. §9 받은 도전장 `members[].isChallenger` 문서 정정 — 서버는 처음부터 보내고 있었고, wire 변경은 0이다

협의 과정에서 앱 쪽 요청으로 계약에 들어간 것: `ruleSentence`(G24), `myResponse`(G27), 요약표 `me.forfeited` 삭제.
