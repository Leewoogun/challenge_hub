# Backend Report — point-bet

- **작성**: 2026-12-01 by backend-dev (challenge-server 세션)
- **계약**: [api-contract.md](./api-contract.md) — confirmed, §10 O1~O5 사용자 확정 반영
- **커밋**: 없음 (코드 레포 커밋은 사용자 판단). 배포 안 함.

## 구현 요약

- T-B1 마이그레이션 `V17__point_bet.sql` — `users.points`(CHECK ≥ 0), `point_ledger`(FK 없는 `challenge_id`, `UNIQUE(challenge_id,user_id,reason)`, 지급 부분 유니크 `(user_id) WHERE challenge_id IS NULL`), `challenges.bet_type/bet_point/burned_point` + 조합 CHECK, `bet_content` nullable, `challenge_participants.payout`. 탈퇴 아닌 기존 사용자 1,000,000 + `MIGRATION_GRANT`(탈퇴 계정 0·원장 없음). 끝의 `DO` 블록이 지급 건수·잔액·`잔액=원장합`·빈 TEXT 내기(유니코드 공백 포함)를 검증하고 어긋나면 전체 롤백.
- T-B2 차감·환불 — 잔액은 조건부 UPDATE 한 문장(`points + Δ >= 0`) + 원장 1행. `PointService`(전 메서드 `@Transactional(propagation = MANDATORY)`)로만 움직인다. 생성(700)·수락(705) 차감, 환불 5경로(거절 파기 CANCEL_ALL / CONTINUE 서명<2 파기 / DELETE 취소 / 만료 배치 / 탈퇴 보낸 PENDING 삭제 — O1). 신규 가입 `SIGNUP_GRANT`.
- T-B3 정산 — 도메인 순수 함수 `PointSettlement.distribute(outcomes, betPoint)`: 받는 사람 = `outcome ∈ {WIN, DRAW}` 한 줄뿐(판정 규칙 사본 없음). P9 나머지는 문서 순서 첫 수령자. 호출 위치는 `ChallengeJudgementService.judge` 하나 → 자정 배치·1:1 기권·그룹 1명 남는 기권이 같은 경로. `judge`·`expire` 는 첫 조회를 `findByIdForUpdate` 로 바꿔 멱등을 잠금 + 상태 가드 + 원장 UNIQUE 로 3중 보장.
- T-B4 응답 — 모든 엔드포인트 `bet`/`betContent` → `betType`/`betContent`/`betPoint`(`BetWire` 한 곳에서 펼침), 상세 `pot`·`participants[].payout`, `/active`·`/history` `myPayout`, 친구 전적 3필드, `/users/me` `points`. 계약서 내기 행: TEXT 바이트 동일, POINT `· 내기: 10,000 포인트`. 정산 규칙 문장은 넣지 않음(사용자 판정 대기).
- 설계 메모: `users.points` 는 `UserEntity` 에 **매핑하지 않았다** — 로그인의 `save(merged)`(전 컬럼 UPDATE)가 다른 트랜잭션의 차감·지급을 옛 값으로 덮기 때문. 잔액 읽기·쓰기는 `PointLedgerJpaRepository` 의 native 쿼리 두 개뿐.

## 엔드포인트
| Method | Path | 인증 | 상태 |
|--------|------|------|------|
| GET | `/api/v1/users/me` (`points`) | JWT | implemented |
| POST | `/api/v1/challenges` (`betType`·`betPoint`, 차감) | JWT | implemented |
| GET | `/api/v1/challenges/{id}` (3필드·`pot`·`payout`) | JWT | implemented |
| POST | `/api/v1/challenges/{id}/accept` (차감, 705) | JWT | implemented |
| POST/DELETE | `/reject` · `/start` · DELETE `/{id}` · 만료 배치 · 탈퇴 (환불) | JWT | implemented |
| POST | `/api/v1/challenges/{id}/forfeit` (종료 시 정산) | JWT | implemented |
| GET | `/challenges/received` · `/waiting` · `/active` · `/history` | JWT | implemented |
| GET | `/friends/{id}/record` · `/friends/{id}/challenges` | JWT | implemented |

배포 상태: 미배포. 🔴 V17 은 운영 데이터를 바꾼다 — 백업 후 서버·앱 동시 배포(deploy/README.md §4-1). 이전 V15+V16 도 아직 미배포라 함께 나간다.

## 변경된 모듈 & 파일
- domain/model: `challenge/Bet.kt`(신규), `challenge/Challenge.kt`(`bet`·`burnedPoint`·`pot`, `Participant.payout`), `point/{PointReason,PointLedgerEntry,PointPolicy,PointSettlement}.kt`(신규)
- domain/repository: `point/PointRepository.kt`(신규), `challenge/ChallengeRepository.kt`(`findPendingSentByForUpdate`)
- service: `point/PointService.kt`(신규), `challenge/{ChallengeCommandService,ChallengeJudgementService,ContractContent,ChallengeDetailService,ActiveChallengeService,ChallengeHistoryService}.kt`, `friendrecord/FriendRecordService.kt`, `user/{UserService,WithdrawalService}.kt`, `auth/{AuthService,TestLoginService}.kt`
- infra: `entity/challenge/{ChallengeEntity,ChallengeParticipantEntity}.kt`, `entity/point/PointLedgerEntity.kt`(신규), `entity/auth/UserEntity.kt`(KDoc), `jpa/point/PointLedgerJpaRepository.kt`(신규), `jpa/challenge/ChallengeJpaRepository.kt`, `repositoryimpl/point/PointRepositoryImpl.kt`(신규), `repositoryimpl/challenge/ChallengeRepositoryImpl.kt`
- controller: `challenge/dto/BetWire.kt`(신규), `challenge/dto/*`, `friend/dto/FriendRecordResponses.kt`, `user/dto/UserInfoResponse.kt`, 컨트롤러 5개
- app: `db/migration/V17__point_bet.sql`(신규)
- 설계·QA 산출물: challenge-server `_workspace/point-bet/` (계획서, 빌더 요약, QA 리포트 1·2)

## DB 마이그레이션
- `V17__point_bet.sql` — V1~V16 무수정(`git diff` 확인).
- 실기동 확인(아래)으로 V16 시드 데이터 위에 적용됨.

## OpenAPI
- SpringDoc URL (로컬): http://localhost:8080/swagger-ui.html (`/v3/api-docs` 실기동 200 확인)
- 반영: 위 엔드포인트 전부. nullable 의미(계약 §0.4)는 `BetWire` 의 공통 설명으로 각 필드 `@Schema` 에 실림.

## 테스트 결과
`./gradlew build --rerun-tasks` (colima env 3개 export) → **BUILD SUCCESSFUL**. build/test-results XML 집계:

| 모듈 | tests | failures | errors | skipped |
|---|---|---|---|---|
| app | 301 | 0 | 0 | 0 |
| service | 415 | 0 | 0 | 0 |
| domain/model | 100 | 0 | 0 | 0 |
| infra/external | 58 | 0 | 0 | 0 |
| core | 29 | 0 | 0 | 0 |
| **합계** | **903** | **0** | **0** | **0** |

신규 테스트 요지:
- `PointSettlementTest` — P8 경우표 6행(`decideAll` 출력을 입력으로), P9 5명·3승 `[1668,1666,1666,0,0]`, N=2~5 전 조합 × 금액 5종 6,800 케이스 `Σpayout + burned = pot`.
- service: `PointServiceTest`, `PointBetCommandServiceTest`, `PointBetJudgementTest` — 경로별 차감·환불, judge 재실행 멱등, 잔액 부족 시 무변경, 계약서 POINT 행.
- app 통합(Testcontainers): `PointBetIntegrationTest`(15) — 생성 700 롤백(챌린지·참가자·계약서·알림 0), 수락 705 서명 미기록, **실 HTTP 동시 수락 경합**(1건 성공·1건 705, 음수 없음), 환불 5경로, 정산·멱등·전원 소멸·기권 정산, TEXT 원장 0 + 계약서 바이트 동일, MANDATORY 4종, 매 테스트 후 `points = Σ원장` 전수. `PointBetMigrationTest`(3) — MIGRATION_GRANT·DELETED 제외·기존 TEXT·제약 위반 17종 거부.

### 실기동 (throwaway Postgres 16 컨테이너, 확인 후 삭제)
1. V16 까지만 마이그레이션 → 사용자 3명(ACTIVE 2, DELETED 1) + TEXT 챌린지 시드.
2. 실제 `app.jar` 기동 → `Migrating schema to version "17 - point bet"` 성공, `Started … in 6.1 seconds`.
3. HTTP 스모크: 신규 가입 `/users/me points=1000000` → 2,000,000 걸기 `700 포인트가 부족해요` → 10,000 POINT 생성·수락 → 1:1 기권 → 상세 `COMPLETED pot 20000`, 승자 payout 20000 / 기권자 0, 계약서 `· 내기: 10,000 포인트`, `/active` `myPayout 20000`, 잔액 1,010,000 / 990,000.
4. DB: 기존 ACTIVE 2명 `MIGRATION_GRANT` 1,000,000, DELETED 0·원장 없음, 시드 챌린지 `bet_type=TEXT`, `points ≠ Σ원장` 사용자 0.

## 미해결 이슈
- ✅ ~~Jackson 이 `betPoint` 비정수를 관대하게 받는다~~ — 2026-12-10 P19 로 해소(아래 후속 절).
- ✅ ~~계약서 정산 문장 판정 대기~~ — 2026-12-10 P15 로 해소(아래 후속 절).
- ⚠️ DB 가 막지 못하는 불변식 1개: TEXT 판 참가자 `payout` non-null(테이블 간 제약). 쓰는 경로가 `settle` 하나이고 `Challenge.init` 이 거부한다.
- ⚠️ 탈퇴 경로의 "잠근 건수 = 지운 건수" `check` 가 경합으로 깨지면 500(설계 의도, 확률 극히 낮음).

---

## 후속 — P15 · P19 · P20(group-challenge G29) (2026-12-10)

### 구현 요약
- **P15 정산 문장**: `ContractContent.SETTLEMENT_POINT` = `판돈은 이기거나 비긴 사람이 나눠 갖고, 그런 사람이 없으면 사라진다. 기권하면 건 포인트를 돌려받지 못한다.` — `POINT` 본문에서 규칙 문장(3명+) 다음·맺음말 앞. 상세 `settlementSentence` 는 본문과 같은 함수(`settlementSentenceOf`). TEXT 본문 바이트 동일(기존 기대 문자열 무수정).
- **P19 정수 검증**: `CreateChallengeBody.betPoint` 필드 전용 `StrictBetPointDeserializer`(정수 토큰 ∧ Long 범위만) → `UserFacingJsonException` → `GlobalExceptionHandler.handleNotReadable` 이 cause 체인에서 문구를 꺼내 700 `걸 포인트는 정수로 입력해주세요`. 다른 본문 오류 문구 무변경, 전역 Jackson 설정 무변경.
- **P20/G29 거절 규칙 고정**: `RejectRule` enum·`Challenge.rejectRule` 삭제. 파기 = 대기 0명 ∧ 서명 < 2 뿐. `canStartNow` 규칙 항목 삭제. 3명+ 계약서 규칙 문장 = 항상 CONTINUE. `rejectRule` 요청·응답 삭제(생성 요청에 보내면 무시 — 테스트 고정). 스키마 **`V18__fixed_reject_rule.sql`**(`reject_rule` 컬럼·CHECK 삭제, V1~V17 무수정).
- ⚠️ `NotificationMessages.kt` 는 pm 지시대로 **수정하지 않았다**. 서비스가 `GroupNotice.RejectedCanceled` 를 더 만들지 않아 그 분기(`"…님이 도망쳐 맹세가 깨졌습니다"`)는 **도달 불가**로 남았다 — 그룹 알림 문구 확정 때 함께 정리 필요.

### 변경 파일 (추가분)
- domain/model: `challenge/Challenge.kt`, `challenge/ChallengeResponses.kt`
- service: `challenge/ContractContent.kt`, `challenge/ChallengeCommandService.kt`, `challenge/ChallengeDetailService.kt`
- infra: `entity/challenge/ChallengeEntity.kt`
- controller: `challenge/dto/StrictBetPointDeserializer.kt`(신규), `common/exception/UserFacingJsonException.kt`(신규), `common/exception/GlobalExceptionHandler.kt`, `challenge/dto/{ChallengeCommandDtos,ChallengeDetailResponse}.kt`, `challenge/ChallengeCommandController.kt`
- app: `db/migration/V18__fixed_reject_rule.sql`(신규) + 테스트
- 작업 지시·결과: challenge-server `_workspace/point-bet/05_followup_p15_p19_p20.md`

### 테스트 결과
IntelliJ 서버(8080)가 떠 있어 `--rerun-tasks` 대신 **테스트 태스크만 `--rerun`**(컴파일 산출물 무변경 — compileKotlin 전부 UP-TO-DATE 확인) + colima env 3개 → **BUILD SUCCESSFUL**. 결과 XML 전부 실행 직후 생성분.

| 모듈 | tests | failures | errors | skipped |
|---|---|---|---|---|
| app | 313 | 0 | 0 | 0 |
| service | 423 | 0 | 0 | 0 |
| domain/model | 103 | 0 | 0 | 0 |
| infra/external | 58 | 0 | 0 | 0 |
| core | 29 | 0 | 0 | 0 |
| **합계** | **926** | **0** | **0** | **0** |

G29 로 바뀐 테스트: CANCEL_ALL 전제 테스트(저장 정규화 2건 삭제 — 필드 없음, 파기·환불 왕복 → G29 판으로 교체). 이유는 `_workspace/point-bet/05_followup_p15_p19_p20.md` 표.

### 실기동 (throwaway PG16, 확인 후 삭제)
1. V16 까지 마이그레이션 → 사용자 4명(DELETED 1) + **`reject_rule='CANCEL_ALL'` 3명 PENDING 챌린지** 시드.
2. `app.jar` 기동 → V17·V18 두 개 적용(`now at version v18`), `Started … in 8.1 seconds`. 시드 챌린지 `bet_type=TEXT`, `reject_rule` 컬럼 부재.
3. HTTP: `betPoint` `1.5`·`10000.0`·`"10000"`·`true`·`9223372036854775808` 모두 700 `걸 포인트는 정수로 입력해주세요`, POINT 챌린지 0건·잔액 1,000,000 불변. 깨진 JSON 은 기존 `요청 형식이 올바르지 않습니다`. `"rejectRule":"CANCEL_ALL"` 을 보낸 3명 생성 → 200, 한 명 거절 → `PENDING`(파기 안 됨), 남은 한 명 수락 → `IN_PROGRESS`, `pot 20000`. 상세에 `rejectRule` 키 없음, `settlementSentence` 가 본문에 그대로 포함(규칙 문장 다음·맺음말 앞). `points ≠ Σ원장` 0명.
