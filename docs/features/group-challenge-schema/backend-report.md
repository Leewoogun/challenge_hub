# Backend Report — group-challenge-schema

- **작성**: 2026-11-17 by backend-dev (gcs-backend)
- **레포**: `/Users/hwamulman/woogunProject/challenge/challenge-server` — 브랜치 `main`, 기준 커밋 `f03d2c0`. 🔴 **미커밋**(커밋은 사용자). 인덱스도 비워 두었다(스테이징 0).
- **계약**: [api-contract.md](./api-contract.md) — `confirmed`

## 구현 요약

챌린지의 두 사람을 **컬럼 → 참가자 행**으로 옮겼다. 겉동작은 바이트 단위로 같고, 의도된 예외 2건만 다르다.

- **신규 테이블 `challenge_participants`**(V15) — 참가자 1명 = 1행: `user_id`, `role`(CHALLENGER/OPPONENT), `mission`, `signature_data`, `signed_at`, `outcome`(Outcome 4값), `forfeited`.
- **출처는 하나다** — 옛 2인 컬럼 6개(`challenges.challenger_id/opponent_id/challenger_mission/opponent_mission/result/forfeited_by`)와 `contracts` 서명 4컬럼을 **같은 마이그레이션에서 DROP** 했다. 미룬 컬럼 없음.
- **도메인 모양 유지(pm 승인)** — `Challenge`/`Contract` 는 2인 모양 그대로이고, 영속 계층(`ChallengeEntity.toDomain(participants)`, `ContractEntity.toDomain(participants)`)이 참가자 2행의 **N=2 투영**으로 조립한다. 그래서 **서비스 단위 테스트의 단언은 한 줄도 바뀌지 않았다.** ②의 첫 태스크가 도메인 N명 전환이다.
- **판정 규칙은 `ChallengeVerdict` 한 곳** — 본체를 N명 `decideAll(List<Standing>) → List<Outcome>` 로 옮기고, 기존 `decide` 는 그 N=2 어댑터가 됐다. 역할 기준 결과는 저장하지 않고 `resultOf(신청자 outcome)` 로 되돌린다(`outcomeFor` 의 역함수, 테스트로 고정).
- **G12** — `rejectIfDuplicated`·`findConflicting`·`MSG_DUPLICATE_OWN/REVERSE`·`uq_challenges_active_pair_date` 삭제.
- **G14** — `friend_records` 적재 중단, 엔티티·리포지토리·도메인·테이블 삭제.
- **의도된 예외 2 — 탈퇴 FK 버그 수정** — 보낸 PENDING 일괄 삭제를 **계약서 → 참가자 → 챌린지** 순으로 바꿨다(재현·회귀 테스트·뮤테이션 확인 아래).

## 엔드포인트

신규·삭제 0, shape 변경 0.

| Method | Path | 인증 | 변경 | 상태 |
|--------|------|------|------|------|
| POST | `/api/v1/challenges` | JWT | 중복 에러 2종 삭제 → 성공 (G12) | implemented |
| DELETE | `/api/v1/users/me` | JWT | 보낸 PENDING 있을 때 HTTP 500 → 성공 (예외 2) | implemented |
| (그 외 전부) | | | 무변경 — 바이트 비교 동일 | implemented |

## 변경된 모듈 & 파일

**신규 (5)**
- `app/src/main/resources/db/migration/V15__challenge_participants.sql`
- `infra/entity/.../challenge/ChallengeParticipantEntity.kt`
- `infra/jpa/.../challenge/ChallengeParticipantJpaRepository.kt`
- `domain/model/src/test/.../challenge/ChallengeVerdictParticipantsTest.kt`
- `app/src/test/.../integration/ChallengeParticipantsMigrationTest.kt`

**삭제 (5, G14)** — `FriendRecord.kt` · `FriendRecordRepository.kt` · `FriendRecordEntity.kt` · `FriendRecordJpaRepository.kt` · `FriendRecordRepositoryImpl.kt`

**수정 (main)**
- `:domain:model` — `ChallengeVerdict.kt`(decideAll/Standing/resultOf), `Challenge.kt`·`Contract.kt`·`CompletedResultCount.kt`(KDoc)
- `:domain:repository` — `ChallengeRepository.kt`(`findConflicting` 삭제, KDoc), `FriendChallengeRepository.kt`(KDoc)
- `:infra:entity` — `ChallengeEntity.kt`(6필드 삭제, `toDomain(participants)`), `ContractEntity.kt`(서명 4필드 삭제, `toDomain(participants)`)
- `:infra:jpa` — `ChallengeJpaRepository.kt`(전 술어 참가자 서브쿼리, `findConflicting` 삭제, `deletePendingSentBy` → `findPendingIdsSentBy` + `deleteAllByIdIn`), `ContractJpaRepository.kt`(`deleteAllByChallengeIdIn`), `FriendChallengeJpaRepository.kt`(두 사람 술어 = 둘 다 참가자, 스코어 = 신청자 `(user_id, outcome)`)
- `:infra:repositoryimpl` — `ChallengeRepositoryImpl.kt`(조립·`syncParticipants`·삭제 순서), `ContractRepositoryImpl.kt`(서명 ↔ 참가자 행), `FriendChallengeRepositoryImpl.kt`
- `:service` — `ChallengeCommandService.kt`(중복 검사 제거), `ChallengeJudgementService.kt`(friend_records 적재 제거), `ChallengeForfeitService.kt`·`WithdrawalService.kt`(KDoc)
- `:controller` — `ChallengeCommandController.kt`·`ChallengeCommandDtos.kt`(KDoc 만, 코드·shape 무변경)
- `deploy/README.md` — §4-1 DB 백업(T-B4)

🔴 **옛 컬럼 참조 grep(SQL·엔티티 컬럼명 기준, pm 판정)**: 코드 0건. 남은 일치는 ① native SELECT 의 **출력 별칭** `AS challenger_id`/`AS challenger_mission`(컬럼 참조가 아니다 — `ReceivedChallenge` 매핑 순서용) ② 이력을 설명하는 KDoc 뿐이다. 도메인 프로퍼티명 `challengerId` 등은 ①에서 남는다(승인된 해석).

## DB 마이그레이션 — V15 (한 트랜잭션)

1. `challenge_participants` 생성 — `UNIQUE(challenge_id, user_id)`, 부분 유니크 `(challenge_id) WHERE role='CHALLENGER'`(신청자 정확히 1명 — ②에서도 유효), `idx_challenge_participants_user`. FK 는 ON DELETE 없음(V7 판단 승계). 컬럼 주석 전부 기재.
2. 이전 — 챌린지 1건 → 2행. 서명은 `contracts` LEFT JOIN(계약서 없는 옛 행은 서명 NULL), 결과는 `outcomeFor` 와 같은 CASE, 기권은 `forfeited_by = user`.
3. **검증 DO 블록 → 어긋나면 RAISE(전체 롤백)**: 행 수 = 2×챌린지 / 매핑 안 된 result 0 / 당사자 아닌 forfeited_by 0 / 서명 수 보존.
4. `DROP INDEX uq_challenges_active_pair_date` (G12)
5. 옛 2인 컬럼 6개 + `contracts` 서명 4컬럼 DROP (`idx_challenges_challenger/opponent_status` 동반 소멸, `idx_challenges_deadline_status` 유지)
6. `DROP TABLE friend_records` (G14)

**응답 상태 컬럼을 만들지 않았다** — 수락 = 서명 원자라 `signed_at IS NOT NULL` 이 곧 "수락"이다.

### ②가 이 스키마에 자연스럽게 얹히는가

| ② 결정 | 얹을 자리 | 판단 |
|---|---|---|
| G3 거절 시 규칙(파기/남은 사람끼리) | `challenges` 에 컬럼 1개 | 챌린지 단위 속성이라 참가자 테이블을 건드리지 않는다 |
| G9 미응답자 거절 처리 · 부분 수락 | `challenge_participants` 에 거절 표지 1개(예: `rejected_at`) | "수락"은 이미 `signed_at` 이 표현한다 — 거절만 더하면 된다 |
| G4 N≥3 기권(챌린지가 안 끝난다) | `forfeited BOOLEAN` → 시각으로 | N=2 에선 기권 시각 = `completed_at` 이라 지금 만들면 중복값(V12 근거) |
| G6 친구 전적 쌍별 판정 | 쌍의 **인증 여부**로 `decide` 를 다시 태운다 | 🔴 참가자 `outcome` 을 그대로 쓰면 N≥3 에서 틀린다(그룹 승자 둘 = 쌍으로는 무). ①은 N=2 라 같은 값 |
| G7 최대 5명 · G8 친구 조건 | 애플리케이션 검증 | 스키마 무관 |
| outcome `BOTH_LOSE` · role `OPPONENT` 이름 | — | ② 이름 정리 후보(pm 이 spec 에 등재) |

## OpenAPI
- SpringDoc URL (로컬): http://localhost:8080/swagger-ui/index.html — shape 무변경이라 spec 변화 0. 기권 응답 `result` 의 `@Schema` 그대로.

## 테스트 결과

🔴 colima env 3개 설정 상태(`DOCKER_HOST` / `TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE` / `TESTCONTAINERS_RYUK_DISABLED`), `./gradlew cleanTest test` — **`BUILD SUCCESSFUL`**.

| 모듈 | 결과 |
|---|---|
| `:app` | 267/267, skip 0 |
| `:domain:model` | 82/82, skip 0 |
| `:service` | 324/324, skip 0 |
| `:core` | 29/29, skip 0 |
| `:infra:external` | 58/58, skip 0 |
| **합계** | **760/760 passed, skip 0** |

baseline 761(`f03d2c0`) 대비 **삭제 14 · 추가 13** → 760. 모듈별: domain 77 → +5 = 82 · service 330 → −9 +3 = 324 · app 267 → −5 +5 = 267 · core 29 · external 58 (77+330+267+29+58 = 761).

### 🔴 삭제한 기존 테스트 — 이름 (14건, 전부 중복 제한·friend_records 관련)

**중복 제한 (G12) — 10건**
- `ChallengeCommandServiceTest` — `create - 내가 건 PENDING 이 있으면 중복이다` / `create - 상대가 나에게 건 PENDING 도 중복이고 문구가 다르다` / `create - IN_PROGRESS 챌린지가 있으면 방향과 무관하게 중복이다` / `create - 중복 문구는 날짜 중립이다` / `create - 3개월 뒤 같은 날짜로 두 번 걸면 중복이고, 하루라도 다르면 생성된다`
- `ChallengeCommandControllerTest` — `create - 역방향 중복은 받은 도전장으로 안내하는 문구다`
- `ChallengeCreateIntegrationTest` — `같은 날 내가 이미 건 챌린지가 있으면 중복이다` / `상대가 나에게 건 PENDING 도 중복이고 받은 도전장으로 안내한다` / `부분 유니크 인덱스가 애플리케이션 검사를 우회한 중복 INSERT 도 막는다` / `부분 유니크 인덱스는 REJECTED 를 대상으로 하지 않는다`

**friend_records (G14) — 4건**
- `ChallengeJudgementServiceTest` — `판정은 friend_records 를 양방향 2행으로 갱신한다` / `무승부는 friend_records 양쪽 draws 를 올린다` / `이미 있는 friend_records 행 위에 누적한다`
- `ChallengeForfeitServiceTest` — `친구 전적도 양방향으로 갱신된다`

### 테스트는 남기고 friend_records **단언 1줄만** 뺀 곳 (4곳)
- `ChallengeJudgementServiceTest` — `이미 COMPLETED 인 챌린지는 판정하지 않고 아무것도 저장하지 않는다`, `PENDING 만료는 EXPIRED 로만 바꾸고 result 와 전적을 건드리지 않는다`
- `ChallengeJudgementRunnerTest` — `만료된 챌린지는 전적에 집계되지 않는다`
- `ChallengeForfeitServiceTest` — 헬퍼 `assertNothingHappened`(거부 케이스 공용)
- 생성자 인자 `friendRecords` 제거: 위 3 파일 + `JudgementFakes.kt` 의 `FakeFriendRecords` 클래스 삭제

### 단언 무변경 + 하네스만 바꾼 곳 (pm 허용 조건)
- **fake 의 죽은 override 삭제(G12)** — `findConflicting` 이 인터페이스에서 사라져 7개 fake 에서 삭제: `ActiveChallengeServiceTest` · `ChallengeCommandServiceTest` · `ChallengeHistoryServiceTest` · `JudgementFakes` · `NotificationQueryServiceTest` · `WithdrawalServiceTest` · `VerificationServiceTest`. 단언 변화 0.
- **통합 테스트 시드 헬퍼 (5 파일)** — `ChallengeEntity(challengerId=…)` 대신 **도메인 `ChallengeRepository.save(Challenge(…))`** 로 시드(참가자 행까지 한 번에): `ActiveChallengeApiIntegrationTest` · `ChallengeHistoryQueryIntegrationTest` · `NotificationReferencePendingIntegrationTest` · `ChallengeCreateIntegrationTest` · `FriendRecordIntegrationTest`.
  - 정리 단계: `TRUNCATE users CASCADE` → `TRUNCATE users, challenges CASCADE` (3 파일) — V15 이후 `challenges` 가 `users` 를 직접 참조하지 않아 CASCADE 가 닿지 않는다. `deleteAll()` 방식 2 파일은 참가자 → 챌린지 순 추가.
  - `FriendRecordIntegrationTest` 의 기권 시드 `UPDATE challenges SET forfeited_by` → `UPDATE challenge_participants SET forfeited = TRUE`.
  - `ChallengeCreateIntegrationTest` 의 **읽기** 4곳(`row.challengerId/opponentId/challengerMission/opponentMission`)은 엔티티에 그 필드가 없어 도메인 저장소로 읽는다 — 기대값 무변경.
- `ChallengeServerApplicationTests` — `FriendRecordJpaRepository` mock → `ChallengeParticipantJpaRepository` mock.
- **`ChallengeReceivedPredicateBindingTest` 3번** — 무엇을 증명하던 테스트인지 유지된다: *"받은 도전장 술어 두 벌(홈 목록 native / 알림 referencePending JPQL)이 둘 다 «내가 받은 쪽» 으로 방향을 건다."* 옛 `opponent_id = :me` 한 조건이 V15 에서 `role = 'OPPONENT'` + `user_id = :me` 둘로 나뉘어 **두 조건을 각각** 본다(패턴 1 → 2). 1·2번(status·deadline) 무변경.

### 신규 테스트 (13건)
- `ChallengeVerdictParticipantsTest` 5 — 🔴 **N=2 × 12칸(4 인증조합 × 기권 3상태) 전수**를 일반화 *이전* `when` 표와 대조(양쪽 관점 + `decide`), `resultOf` 역함수, N=3 G1 2건·G4 1건. ② 미정 칸(기권자 + 남은 2명 이상)은 **고정하지 않음**.
- `ChallengeParticipantsMigrationTest` 2 — V14 에 실데이터 형태 시드(PENDING / IN_PROGRESS / COMPLETED 4결과 / 기권 / EXPIRED / REJECTED / 계약서 없는 옛 행, **같은 사용자가 신청자·상대 양쪽**) → V15 → 참가자 20행 칸별 대조 + 옛 컬럼·`friend_records`·중복 index 소멸. 모르는 result 값이면 RAISE 후 **전부 롤백**.
- `ChallengeCommandServiceTest` 3 — G12 같은 날 두 번 / 역방향 PENDING / IN_PROGRESS 있어도 성공
- `ChallengeCreateIntegrationTest` 3 — G12 두 번 성공 / 역방향 PENDING 성공 + **양쪽 받은 도전장에 각 1건**(방향 안 섞임) / 🔴 **탈퇴 회귀**: 보낸 PENDING·받은 PENDING 이 있는 사용자 탈퇴 → 200, 보낸 것의 챌린지·계약서·참가자 0행, 받은 것은 그대로

### 뮤테이션 확인 3/3 (고친 뒤 원복 — `cmp` 로 바이트 동일 확인)
| 뮤테이션 | 결과 |
|---|---|
| V15 의 OPPONENT 결과 매핑 뒤집기 | `ChallengeParticipantsMigrationTest` FAILED |
| native 받은 도전장에서 `me.role = 'OPPONENT'` 삭제 | `ChallengeReceivedPredicateBindingTest` 3번 FAILED |
| `deletePendingSentBy` 에서 계약서 삭제 줄 삭제 | `ChallengeCreateIntegrationTest` 탈퇴 회귀 FAILED |

## 🔴 바이트 비교 — 옛 jar vs 새 jar, 같은 시드 (이 feature 의 핵심 증거)

**방법** (스크립트·산출물: scratchpad `bytecmp/` — `run.sh`, `gen_seed.py`, `capture.py`, `out/`, `masked/`)
1. 옛 jar = `f03d2c0` 소스로 빌드(`bootJar UP-TO-DATE` 로 일치 확인). 새 jar = 현재 working tree. `V15__` 포함 여부 old 0 / new 1 확인.
2. throwaway PG16 컨테이너에 옛 jar 를 띄워 V14 스키마 생성 → **V14 컬럼에 직접** 시드(사용자 4, 친구 4쌍, 챌린지 21건: PENDING 살아있음·**마감 지난 PENDING**·IN_PROGRESS(한쪽 인증)·COMPLETED 4결과·**신청자 기권·상대 기권**·EXPIRED·REJECTED·3자 쌍·**나와 무관한 쌍**·계약서 없는 옛 행·**배치 대상(마감 지난 IN_PROGRESS)**·탈퇴할 사람이 보낸 PENDING. **같은 사용자가 신청자/상대 양쪽에 고루**, 인증 행·user_stats·알림 13건).
3. 그 DB 를 `TEMPLATE` 로 2벌 복제(`cmp_old` / `cmp_new`) → 각 jar 기동(새 쪽은 V15 적용 로그 확인: `Successfully applied 1 migration ... v15`).
4. 단계별 캡처(사용자 1·2·3 각각): 홈 active·received·상세 26건·인증 26건·보관함 5개월+기본·전적·랭킹·친구 전적(record + 커서 전 페이지)·알림(커서 전 페이지)·unread-count·users/me·friends
   - **1-read**: 기동 직후 읽기
   - **2-write**: 쓰기 13건(수락·기권×2·이미 인증해 기권 거부·취소·이미 수락 취소 거부·만료 거절 거부·거절·이미 처리 수락·신청×2·수락·read-all)
   - **3-after-write**: 다시 읽기
   - **4-after-batch**: 판정 배치 켠 채 재기동(startup 1회 — `judged=1, expired=1` 양쪽 동일) 후 읽기
   - **5-g12-withdraw**: 의도된 예외 3건

**결과**

| 단계 | 파일 수 (old / new) | 차이 |
|---|---|---|
| 1-read | 231 / 231 | **0 — 바이트 동일** (마스킹 없음) |
| 2-write | 13 / 13 | 0 (실행 시각 마스킹 후¹) |
| 3-after-write | 234 / 234 | 0 (〃) |
| 4-after-batch | 236 / 236 | 0 (〃) |
| 5-g12-withdraw | 3 / 3 | **3 — 전부 의도된 예외** |

¹ 마스킹은 **실행 중 서버가 찍은 시각**(오늘 16시 이후 `yyyy-MM-dd HH:mm:ss`, 시드엔 0건)만 `<RUNTIME>` 으로 바꿨다. 마스킹 전 차이는 기권 응답 `completedAt` 초 단위뿐이었다(16:32:24 vs 16:32:43).
- 1-read 231건 중 `error:false` 141 / `error:true` 90(남의 챌린지·없는 id) — 빈 응답 비교가 아니다. 예: u1↔수아 스코어 `myWins 1 · friendWins 4 · draws 1 · bothLose 1`.
- DB 상태 교차 확인: `user_stats` 9컬럼 **동일**(updated_at 초 제외), `verifications` md5 **동일**.

**의도된 차이 3건 (전문)**
```
x00 POST /challenges (u1→u3, 같은 날 두 번째)
  old: {"error":true,"code":700,"message":"이 날짜에 이 친구와 이미 챌린지가 있어요"}
  new: {"data":{"challengeId":24,"status":"PENDING","challengeDate":"2026-11-17","deadline":"2026-11-18 00:00:00"},"error":false,"code":200,"message":""}
x01 POST /challenges (u3→u1, 역방향)
  old: {"error":true,"code":700,"message":"이 날짜에 이 친구와 이미 챌린지가 있어요"}
  new: {"data":{"challengeId":25,"status":"PENDING",...},"error":false,"code":200,"message":""}
x02 DELETE /users/me (u4 — 보낸 PENDING 보유)
  old: HTTP 500 {"error":true,"code":500,"message":"서버 오류가 발생했습니다"}
  new: HTTP 200 {"error":false,"code":200,"message":""}
```

### 실기동 확인
- 새 jar 가 **V14 실데이터 DB 위에서** Flyway V15 적용 후 `ddl-auto=validate` 통과·기동(위 3단계), 재기동(4단계)도 정상. JPQL 신규 쿼리 전부 바이트 비교 경로에서 실행됨.
- 보관함 EXPLAIN(V15 이후): `idx_challenge_participants_user` → `challenges_pkey`(소량 시드에선 Seq Scan — `enable_seqscan=off` 로 경로 확인). `ChallengeJpaRepository` KDoc 갱신.

## 배포 — 백업 단계 (T-B4)

`deploy/README.md` §4-1 신설: **pg_dump(-Fc) → 크기·`pg_restore --list` 확인 → 그다음 기동.** 되돌리기 절차 포함 — 🔴 **V15 성공 후엔 옛 이미지가 기동하지 않는다**(`ddl-auto=validate` 가 사라진 컬럼을 찾는다) → 백업 복원 + 옛 이미지 태그. ECR 이 `latest` 덮어쓰기라 **배포 전 현재 이미지에 날짜 태그**를 붙이라고 명시. 백업·`--list`·복원 명령은 throwaway DB 에서 그대로 실행해 행 수 동일(21/20/4) 확인.

## 미해결 이슈 / pm 전달

1. 🟡 **② 미정 칸 2개** — 기권자가 있고 남은 사람이 2명 이상일 때 전원 인증(현재 DRAW) / 전원 미인증(현재 BOTH_LOSE). 코드엔 잠정값이 있고 KDoc 에 *"미확정, 테스트 미고정"* 명시. pm 이 group-challenge spec 에 등재함.
2. 🟡 **G6 쌍별 판정은 참가자 outcome 으로 못 한다** — N≥3 에서 `FriendChallengeRepository.countCompletedResults` 를 인증 여부 기반 `decide` 로 바꿔야 한다(위 ② 표).
3. 🟡 **보관함 "월 단위면 상한 유계" 근거가 G12 로 약해졌다** — 서버 KDoc·mypage 계약에 폐기 표시. 결론(페이지네이션 불요)은 유지. ⚠️ `mypage/design.md:708` 에도 *"같은 상대와 하루 한 판이 상한(`findConflicting`…)"* 이 남아 있다 — design-bridge 소유라 손대지 않았다.
4. 문서 정정(backend-dev 소유 계약, 인라인 폐기 표시 + change-log): `challenge-create`·`challenge-deadline-date` 중복 문구(지시분), 추가로 `mypage`(상한 근거·탈퇴 보존 목록 friend_records), `friend-record`(`(challenger_id, result)` 표기·*"friend_records 는 그대로 쌓인다"*), `challenge-result` §3.4·판정 도식. challenge-result 는 change-log 파일이 없어 계약 협의 이력에 기록.
5. 기존 관대한 매핑 보존 — `ChallengeEntity.toDomain` 은 모르는 status → PENDING, 모르는 outcome → null 로 삼키던 옛 동작을 그대로 옮겼다(겉동작 0 원칙). 이전 시점의 모르는 값은 V15 가 RAISE 로 막는다.
6. 🔴 **미커밋 · 미배포.** 운영 반영 시 §4-1 백업 필수.
