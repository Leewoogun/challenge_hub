# Backend Report — group-challenge

- **작성**: 2026-11-18 by backend-dev (gc-backend)
- **레포**: `/Users/hwamulman/woogunProject/challenge/challenge-server`, 브랜치 `main`, 기준 커밋 `3dc7ad2`. 🔴 **커밋하지 않았다**(커밋은 사용자가 한다). 인덱스는 비어 있다(스테이징 0).
- **계약**: [api-contract.md](./api-contract.md) — **`confirmed`**(2026-11-18). gc-mobile 리뷰(`ruleSentence`·`myResponse`·`me.forfeited` 삭제)와 pm 판정 G24~G28 을 반영했다. §15 그룹 알림 **문구만** 사용자 확인 중이다.

## 구현 요약

- **T-B1 도메인 N명 전환.** `Challenge` 는 이제 `participants: List<Participant>` 를 들고, 순서는 신청자 → 초대 순이다. `Contract` 는 본문과 완결 여부만 든다. 서명은 참가자의 것이 됐다. 그래서 참가자 행을 쓰는 저장소가 `ChallengeRepositoryImpl` 하나로 줄었다. ①의 *"두 저장소가 같은 행의 다른 컬럼을 나눠 쓰는"* 구조는 없어졌다.
- **규칙의 출처는 각각 하나다.**
  - 판정: `ChallengeVerdict.decideAll`. 배치·기권·친구 전적 쌍 판정이 모두 이 함수를 쓴다.
  - 응답 뒤 상태(계약 §0.5)와 `canStartNow`: 새 `ChallengeResponses`.
  - 역할 기준 어휘는 지웠다: `ChallengeResult`·`decide`·`outcomeFor`·`resultOf`·`Forfeit`·`RelativeParty`·`ReceivedChallenge`·`CompletedResultCount`.
- **T-B2 서비스.**
  - 생성은 1~4명이고 G8(전원이 신청자와 친구)을 검사한다. 2명이면 `rejectRule` 을 `CANCEL_ALL` 로 정규화한다.
  - 수락·거절은 "응답 하나"로 처리하고, 마지막 응답이면 그 자리에서 자동 시작하거나 파기한다. 거절이 마지막 응답이어도 시작할 수 있다.
  - "지금 시작"(G9)을 넣었다.
  - 수락·거절·시작·취소·기권은 모두 `findByIdForUpdate` 로 잠그고 시작한다. 동시에 마지막 응답이 와도 시작이 한 번만 일어난다.
  - 계약서 본문은 N명으로 렌더한다. 응답이 올 때마다 다시 렌더하고, 시작 시 확정한다. 파기되면 손대지 않는다.
- **기권(G4·G16).** 남은 사람이 1명이면 배치와 같은 `judge()` 로 그 자리에서 끝낸다. 2명 이상이면 기권자 `outcome` 만 판정 함수로 확정한다. 진행 중 그룹의 기권자는 인증을 제출할 수 없다.
- **T-B3 조회.**
  - 상세는 `participants[]` 로 바꿨다. 인증을 여기에 합쳤고, 그래서 **인증 현황 API 를 삭제**했다.
  - `GET /challenges/waiting` 을 새로 만들었다.
  - 받은 도전장에 `members`·`participantCount`·`rejectRule` 을 더했다.
  - 홈과 보관함은 `others[]` 로 바꿨다.
  - 친구 전적은 **쌍 결과**(`PairOutcome`)로 센다. 사진 경로는 `{userId}` 로 바꿨다.
- **T-B4 알림.**
  - 수신자는 G11 그대로다(행동한 사람과 거절자를 뺀 전원).
  - 그룹 문구는 `GroupNotice` 변형으로 낸다. 2명이면 `null` 을 넘겨 현행 문구가 바이트 그대로 나간다.
  - 새 타입은 `CHALLENGE_STARTED` 하나다.
  - 판정 배치는 여전히 알림을 보내지 않는다.

## 엔드포인트

| Method | Path | 인증 | 변경 | 상태 |
|---|---|---|---|---|
| POST | `/api/v1/challenges` | JWT | `opponentIds` + `rejectRule` | implemented |
| GET | `/api/v1/challenges/{id}` | JWT | `participants[]` · `rejectRule` · `ruleSentence` · `canStartNow`, 계약서 2필드 | implemented |
| POST | `/api/v1/challenges/{id}/accept` | JWT | 응답 `status` PENDING/IN_PROGRESS | implemented |
| POST | `/api/v1/challenges/{id}/reject` | JWT | 응답 `status` REJECTED/PENDING/IN_PROGRESS | implemented |
| POST | `/api/v1/challenges/{id}/start` | JWT | **신규** | implemented |
| POST | `/api/v1/challenges/{id}/forfeit` | JWT | `result` 삭제 · `completedAt` nullable | implemented |
| GET | `/api/v1/challenges/waiting` | JWT | **신규** | implemented |
| GET | `/api/v1/challenges/received` | JWT | +3필드 | implemented |
| GET | `/api/v1/challenges/active` | JWT | `opponent` → `others[]`(+`profileImageUrl`, confirmed 후 추가) | implemented |
| GET | `/api/v1/challenges/history` | JWT | `opponent*` → `others[]` | implemented |
| GET | `/api/v1/friends/{id}/record` · `/challenges` | JWT | 쌍 결과 + `participantCount`, 진행 중 `myResponse` | implemented |
| GET | `/api/v1/challenges/{id}/photos/{userId}` | JWT | `{party}` → `{userId}` | implemented |
| GET | `/api/v1/challenges/{id}/verifications` | — | 🔴 **삭제** (404) | implemented |

배포 상태는 전부 **미배포**다.

## 변경된 모듈 & 파일

**신규 (main 3)**
- `app/.../db/migration/V16__group_challenge.sql`
- `domain/model/.../challenge/ChallengeResponses.kt`
- `domain/model/.../friendrecord/PairOutcome.kt`

**삭제 (main 3)**
- `RelativeParty.kt` · `ReceivedChallenge.kt` · `CompletedResultCount.kt`

**수정 (main)**
- `:domain:model` — `Challenge.kt`(참가자 모델) · `ChallengeVerdict.kt` · `Contract.kt` · `NotificationType.kt` · `NotificationMessages.kt`
- `:domain:repository` — `ChallengeRepository.kt`(`findReceivedPending` → `List<Challenge>`, `findWaitingByUser`) · `FriendChallengeRepository.kt`(`findAllCompleted`)
- `:infra:entity` — `ChallengeEntity.kt`(`reject_rule`, N명 조립) · `ChallengeParticipantEntity.kt`(`rejected`) · `ContractEntity.kt`
- `:infra:jpa` — `ChallengeJpaRepository.kt`
  - 진행 중·종료 술어에 `signedAt IS NOT NULL` 을 걸었다. 진행 중에는 기권 제외도 건다.
  - 받은 도전장은 native 에서 JPQL 로 바꾸고, "아직 응답 안 함" 조건을 더했다.
  - waiting 쿼리를 새로 만들었다.
- `:infra:jpa` — `FriendChallengeJpaRepository.kt`(둘 다 서명)
- `:infra:repositoryimpl` — `ChallengeRepositoryImpl.kt`(참가자 전 컬럼 sync) · `ContractRepositoryImpl.kt` · `FriendChallengeRepositoryImpl.kt`
- `:service`
  - `ChallengeCommandService.kt`(전면 개정) · `ContractContent.kt`(N명 render) · `ChallengeDetailService.kt`
  - `ActiveChallengeService.kt` · `ChallengeHistoryService.kt` · `ChallengeForfeitService.kt` · `ChallengeJudgementService.kt`
  - `FriendRecordService.kt` · `VerificationService.kt` · `MissionVerificationRunner.kt`
  - `ChallengeNotificationEvent.kt` · `NotificationDispatcher.kt`
- `:controller`
  - `ChallengeCommandController.kt`(`/start` · `/waiting`) · `ActiveChallengeController.kt` · `ChallengeHistoryController.kt` · `VerificationController.kt` · `FriendRecordController.kt`
  - DTO 5파일

## DB 마이그레이션 — V16 (한 트랜잭션)

1. `challenges.reject_rule VARCHAR(20) NOT NULL DEFAULT 'CANCEL_ALL'` + CHECK 2값
2. `challenge_participants.rejected BOOLEAN NOT NULL DEFAULT FALSE` + CHECK `NOT (rejected AND signed_at IS NOT NULL)`
   - 거절 시각을 두지 않은 이유: 시각을 쓰는 화면이 없다. 또 기존 REJECTED 행은 시각을 몰라 백필할 값이 없다.
3. **백필**: 기존 `REJECTED` 1:1 의 상대 행 중 서명 없는 OPPONENT 를 `rejected = TRUE` 로 바꾼다. 이 백필이 없으면 그 상대가 "응답 대기"로 읽힌다.
4. 검증 DO 블록 — 거절 행 수 ≠ REJECTED 챌린지 수면 RAISE 해서 전부 롤백한다.
5. `notifications.type` / `reference_id` COMMENT 에 `CHALLENGE_STARTED` 를 추가했다(DML 0). `NotificationTypeTest` 기준 파일도 V16 으로 옮겼다.

- 초대 순서는 참가자 행 id 순이다. 신청자 → `opponentIds` 순서로 INSERT 하므로 순서 컬럼을 두지 않았다.
- 🔴 **①(V15)도 아직 미배포다.** ②를 배포하면 한 번의 기동에서 V15·V16 이 차례로 적용된다. Flyway 는 마이그레이션마다 트랜잭션을 따로 쓴다. 그래서 V16 이 실패하면 V15 는 적용된 채로 남는다.
- 🔴 **되돌리기.** V16 이 적용된 DB 에서는 `3dc7ad2` 이미지도 기동하지 못한다. Flyway 가 "로컬에 없는 적용된 마이그레이션 16" 으로 validate 에 실패한다. 되돌리려면 `deploy/README.md` §4-1 의 **백업 복원**이 필요하다. 절차 자체는 V15 와 같다.

## OpenAPI

- SpringDoc URL (로컬): http://localhost:8080/swagger-ui/index.html
- 반영된 경로: 위 표 전부. `@Schema` 의 description·allowableValues·nullable 을 계약 문구와 맞췄다.

## 테스트 결과

colima env 3개를 설정한 상태(`DOCKER_HOST` · `TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE` · `TESTCONTAINERS_RYUK_DISABLED`)에서 `./gradlew cleanTest test --continue --no-build-cache` 를 돌려 **`BUILD SUCCESSFUL`** 을 받았다.

| 모듈 | baseline `3dc7ad2` | 현재 |
|---|---|---|
| `:app` | 267 | **274/274**, skip 0 |
| `:domain:model` | 82 | **86/86**, skip 0 |
| `:service` | 324 | **368/368**, skip 0 |
| `:core` | 29 | 29/29, skip 0 |
| `:infra:external` | 58 | 58/58, skip 0 |
| **합계** | **760/760, skip 0** | **815/815 passed, skip 0** |

- baseline 은 `3dc7ad2` 를 `git archive` 로 내보낸 사본에서 직접 쟀다. 첫 실행이 `FROM-CACHE` 로 나와서 `--no-build-cache cleanTest` 로 다시 쟀다.
- 테스트 이름 기준으로 **삭제·개명 46 · 추가 100** 이다(760 − 46 + 100 = 814).

### 신규 테스트 (주요)

- `ChallengeVerdictTest`(재작성, domain)
  - N=2 는 일반화 이전 1:1 규칙표와 대조한다.
  - **N=2·3·5 전 조합 9 + 27 + 243칸**을 spec 결정표 오라클과 대조한다.
  - G1·G4·G16 예시와 전원 기권(Q2) 칸을 넣었다.
- `ChallengeResponsesTest`(domain)
  - settle **N=2·3·5 × 규칙 2 × 응답 3상태 전 조합 186칸**을 계약 §0.5 표와 대조한다.
  - 1:1 칸을 따로 고정했다.
  - `canStartNow` 는 조건마다 하나씩 빼서 확인하고, 마감 정각 경계도 본다.
- `GroupChallengeCommandServiceTest` 29 — 생성 검증 순서 · 정규화 · 계약서 본문(나열·규칙 문장·재렌더·제외) · 자동 시작(수락/거절) · CANCEL_ALL 파기 · 지금 시작 성공·거부 6종 · 받은 도전장/시작 대기 · G11 수신자와 문구 변형.
- `GroupForfeitAndJudgementTest` 9 — 기권 후 계속·종료 · 전적이 참가자당 정확히 1건(Q4) · G1·G16 판정 · 멱등.
- `FriendRecordServiceTest` +4 — **N=3 시드로 쌍 조합 전수를 돌리고 "스코어 합 == 목록 건수" 와 칸별 개수 일치**를 본다. 친구가 거절한 판은 제외된다. `participantCount` 도 본다.
- `GroupChallengeIntegrationTest` 4(Testcontainers, HTTP) — CONTINUE 5명 왕복 · CANCEL_ALL 파기 · 거절이 마지막 응답일 때 자동 시작 · 사진 경로와 인증 현황 API 삭제.
- `ChallengeParticipantsMigrationTest` +2 — V16 백필 · CHECK.
- `ChallengeReceivedPredicateBindingTest` +1 — 두 술어에 미서명·미거절 조건이 함께 걸렸는지.
- WireShape · 컨트롤러 슬라이스 · 알림 문구(2명 바이트 동일 · 그룹 변형 · 타입 불일치 시 throw)

### 🔴 삭제·개명한 기존 테스트 (46) — 이유별

- **역할 기준 어휘 삭제 (19)** — `ChallengeVerdictTest` 의 `decide`/`outcomeFor` 단위 테스트 11, `ChallengeVerdictParticipantsTest` 5(파일 삭제). 같은 칸은 `decideAll` 전수표와 예시로 옮겼다. 그 밖에 `ChallengeCommandControllerTest` `opponent 가 기권하면 result 는 CHALLENGER_WIN…`, `ActiveChallengeServiceTest` `진행 중이면 result 와 myResult 가…`(개명), `ChallengeJudgementServiceTest` `forfeited_by 가 있으면…`(개명) 이 여기에 든다.
- **표현할 수 없게 된 상태 (1)** — `당사자가 아닌 사람이 기권자로 기록돼 있으면 판정이 터진다`. 기권이 참가자 행의 플래그가 되면서 그런 상태를 만들 수 없게 됐다.
- **인증 현황 API 삭제 (9)** — `VerificationControllerTest` §4 4건과 `VerificationServiceTest` 조회 3건. 의미는 `ChallengeDetailControllerTest` 의 인증 4건(제3자 700 포함)으로 옮겼다. `party 대소문자`·`party 잘못된 문자열` 은 `userId 숫자 아님 400`·`경로 userId → 서비스` 로 바꿨다.
- **상세 shape 교체 (6)** — `ChallengeDetailControllerTest` 를 participants 모양으로 다시 썼다. 의도(키 존재 + null, 서명 문자열, 계약서 null, null 최대)는 그대로 유지했다.
- **wire shape 교체 (10)** — `WireShapeContractTest` 의 해당 테스트를 새 기대 집합으로 바꿨다. 옛 키가 되살아나지 않는다는 테스트를 새로 넣었다.
- **어휘 기준 파일 (1)** — `어휘 전체가 V12 컬럼 주석과 일치한다` 를 V16 기준으로 옮겼다.

**하네스만 바꾼 곳 (단언 무변경)**

- 1:1 시드는 테스트 전용 `oneOnOne(...)` 과 `PairResult` 어휘로 옮겼다(`service`·`app` test 의 `OneOnOneFixtures.kt`). `Challenge(` 를 `oneOnOne(` 으로 바꾼 기계적 변환이다.
- fake 저장소에는 `findWaitingByUser` 를 추가하고, received 술어를 JPQL 사본으로 맞췄다.
- 통합 테스트 요청 본문은 `opponentId` → `opponentIds`, jsonPath 는 `.opponent.` → `.others[0].` 로 바꿨다.
- 🔴 **`ContractContentTest` 는 헬퍼 본문만 새 API 로 바꿨고 단언 18개는 그대로다.** 2명 본문 바이트 동일을 이 테스트가 지킨다.

### 뮤테이션 9/9 killed (원복 후 `cmp` 동일 확인)

| 뮤테이션 | 잡은 테스트 |
|---|---|
| 진행 중 쿼리에서 `p.forfeited = FALSE` 제거(Q1) | `GroupChallengeIntegrationTest` |
| 받은 도전장 JPQL 에서 `p.signedAt IS NULL` 제거 | `GroupChallengeIntegrationTest` + `ChallengeReceivedPredicateBindingTest` |
| `PairOutcome` 이 그룹 판에도 저장 outcome 을 씀 | `FriendRecordServiceTest` 그룹 2건 |
| `settle` 의 CANCEL_ALL 행 제거 | `ChallengeResponsesTest` + `GroupChallengeCommandServiceTest` |
| 알림 수신자에서 거절자 제외 조건 제거 | `GroupChallengeCommandServiceTest` |
| 기권자 인증 거부 게이트 제거 | `VerificationServiceTest` |
| `decideAll` 전원 기권 행 제거(Q2) | `ChallengeVerdictTest` 2 + `FriendRecordServiceTest` |
| 2명 머리말을 N명 나열로 바꿈 | `ContractContentTest` 6 |
| `ruleSentence` 기준을 "생성 인원" 에서 "서명 인원" 으로 바꿈 | `GroupChallengeIntegrationTest` (3명 생성 → 2명 시작 판) |

### 테스트가 잡은 실제 버그 2건 (구현 중 수정)

1. 1:1 거절에서 계약서를 다시 렌더하다가 당사자가 1명만 남아 예외가 났다. 기존 테스트 5건이 실패해서 드러났다. 지금은 파기되면 계약서를 건드리지 않는다. 1:1 의 현행 동작이 그랬고, 계약 §2.3 에도 이 규칙을 적었다.
2. 1:1 에서 수락 전인 상대가 인증·기권을 호출하면 응답이 705 "진행 중인 챌린지만" 에서 700 "내 챌린지가 아니에요" 로 바뀌어 있었다. 신규 테스트를 쓰다가 발견했다. 검사 순서를 참가자 → 상태 → 서명으로 되돌렸고, 이 순서를 테스트로 고정했다.

## 🔴 실기동 — throwaway PG16, 옛 jar → 새 jar 배포 경로 (36/36 checks)

하네스는 scratchpad `gcboot/run.py` 다(로그는 `gcboot/logs/`).

- **옛 jar** 는 `3dc7ad2` 소스로 빌드했다(V16 0개, V15 1개 확인). **새 jar** 는 현재 working tree 다(V16 1개).
- 진행 순서:
  1. 옛 jar 로 빈 DB 를 띄워 V15 를 만들었다.
  2. 사용자 6명과 친구 관계를 넣었다.
  3. **옛 jar 의 HTTP 로** 1:1 실사용 데이터를 만들었다: PENDING · 수락 · 거절 · 기권 · 진행 중.
- 같은 DB 에 새 jar 를 띄웠다. **V16 이 이 기동에서 적용**됐다(로그 `Successfully applied 1 migration`, 최신 version 16). 이어서 아래를 확인했다.
  - **1:1 읽기 39항목이 옛 jar 와 같은 값이다.** 상세의 계약서 본문·양측 서명·내 결과·미션, 받은 도전장, 진행 중, 보관함, 전적, 친구 전적 스코어와 목록, 3명 관점을 모두 봤다. 상세·홈·보관함은 shape 이 바뀌었으므로 의미가 같은 값만 뽑아 비교했다.
  - **1:1 쓰기 경로.** 같은 사람·미션·내기로 새 jar 에서 생성하고 수락했을 때 **계약서 본문이 옛 jar 와 바이트 동일**하다.
  - 백필은 거절 1행에만 들어갔다. `reject_rule` 은 전부 CANCEL_ALL 이다. 1:1 에 CONTINUE 를 보내도 CANCEL_ALL 로 저장된다. G20(보낸 1:1 이 시작 대기에 보임)을 확인했다.
  - N=3 CONTINUE: 부분 수락 후 마지막 거절이 오면 서명 2명으로 자동 시작한다. 인증 행은 2건이다.
  - N=3 CANCEL_ALL: 거절 한 번이면 파기되고, 계약서 본문은 그대로다.
  - N=5 의 지금 시작:
    - `canStartNow` 는 신청자에게 true, 수락자에게 false 다. 시작 대기 목록의 값도 같다.
    - 응답 순서와 값, 규칙 문장이 맞다.
    - 지금 시작하면 미응답자는 거절 처리되고, 빠진 사람에게 `CHALLENGE_STARTED` 알림이 저장된다. 두 번째 시작은 705 다.
  - 인증과 사진: 사진 경로는 `/photos/{userId}` 다. 참가자는 사진 바이트를 받고, 비참가자는 403 이다.
  - 기권: 남은 사람이 2명이면 `IN_PROGRESS` 로 계속되고 `completedAt` 은 null 이다. 기권자는 진행 중 목록에서 빠진다(Q1). 기권자 전적은 아직 없다(Q4).
- **판정 배치.** 마감을 과거로 당긴 뒤 배치를 켜고 재기동했다. 결과: `judged=5 expired=0 failed=0 skipped=0 aiFailOpen=1`. 키 없음으로 fail-open 이 정상 동작한 것이다.
  - N=5(G16): 인증한 사람 WIN, 미인증 LOSE, 기권자 LOSE, 거절자 null.
  - N=3: 전원 미인증이라 BOTH_LOSE.
  - 전적은 **참가자별로 정확히 1건씩** 늘었다(Δ 5/4/2/0/0/0, 거절자는 0).
  - 친구 전적: **스코어 합 == 지난 목록 건수**. G6 쌍 결과(N=5 판에서 1 LOSE, 3명 판 → BOTH_LOSE)를 확인했다.
- 새 jar 로그에 ERROR 는 0줄이다. 단 macOS netty DNS native-lib 경고 1줄은 빼고 셌다. 이 줄은 옛 jar 로그에도 똑같이 있다.

## 미해결 이슈 / pm 전달

1. ✅ **계약 confirmed** — 막혀 있던 건(§2 `ruleSentence`)과 확인 2건(`me.forfeited` 삭제, §12 `myResponse`)을 서버와 계약에 함께 반영했다. `ruleSentence` 는 본문 렌더와 같은 `ContractContent.ruleOf` 에서 나온다. 3명으로 생성돼 2명이 된 판에서도 non-null 이다(G24). 이 추가로 새 테스트 메서드는 늘지 않았고, 기존 테스트에 단언과 WireShape 키를 더했다 — 총 814/814 그대로, skip 0.
2. ✅ **pm 판정 G25~G28**(Q1~Q4) — 잠정 구현이 그대로 확정됐다. Q3 은 `myResponse`(SIGNED|WAITING)로 구현했다. 🟡 **Q5 알림 문구**는 사용자 확인 중이다. 바뀌어도 `NotificationMessages.ofGroup` 의 문자열만 고치면 된다.
3. ✅ **선행 계약 10건에 인라인 폐기 표시 24곳을 달았다**(2026-11-18) — 바뀐 규칙을 적은 절 머리 바로 앞줄마다 `> 🔴 폐기 (… group-challenge …)` 한 줄과 이 계약의 해당 § 링크를 넣었다. 대상: soul-oath 3 · challenge-verification 3 · challenge-forfeit 3 · challenge-result 4 · mypage 3 · challenge-create 3 · friend-record 2 · home-feed 1 · push-fcm 1 · challenge-deadline-date 1. 본문은 지우지 않았다(이력 보존). 계약 lint ERROR 0 이고 WARN 24 는 변동 없다. design 문서(mypage design §2.4.1)는 pm 이 이미 표시해 두어 건드리지 않았다.
4. 🟡 **서명한 초대자가 시작 전에 탈퇴하는 경우**는 기존 정책(보낸 PENDING 만 삭제)을 그대로 뒀다. 그 사람은 서명자로 남아 시작에 포함된다. 관측된 문제가 없어서 손대지 않았다.
5. 🟢 **동시성.** 수락·거절·시작·취소·기권을 행 잠금으로 직렬화했다. 단위 fake 는 잠금을 흉내내지 못하므로, 이 직렬화는 코드 판독과 KDoc 으로만 근거가 있다. 동시 요청 테스트는 없다.
6. 🔴 **커밋 안 함 · 미배포.** 배포는 서버와 앱을 동시에 해야 한다(계약 §0.6). 배포 전에 백업한다(§4-1).
7. ✅ **confirmed 후 변경 2건**([change-log](./change-log.md)) — 둘 다 gc-mobile 이 적발했다. ① §9 받은 도전장 `members[]` 의 `isChallenger` 는 문서 누락이었고 wire 변경은 0 이다. ② §10 `others[]` 에 `profileImageUrl` 을 추가했다(additive). 그 결과 815/815, skip 0 이다(②의 service 테스트 1건 증가).
