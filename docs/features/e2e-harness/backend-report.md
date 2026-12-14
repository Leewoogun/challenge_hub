# Backend Report — e2e-harness (1단계 상대역 스크립트)

- **작성**: 2026-12-14 by backend-dev (challenge-server 세션)
- **커밋**: `636c4c1` test: E2E 하네스 — 상대역 스크립트(play.sh)·실DB 포인트 생애 시나리오·개발용 판정 경로 (2026-12-14, 사용자 지시; 1·2단계 + S11). 선행 N7 = `73962cd`. 미푸시·배포 안 함.

## 구현 요약
- 사용자는 휴대폰에서 테스터 한 명으로 앱을 쓰고, 나머지 테스터 역할은 `challenge-server/scripts/play.sh` 가 API 로 대신한다. 기반은 dev-test-login(테스터1~3, `kakao_id 999000001~3`).
- **판정 즉시 실행 = 서버 개발용 경로 1개 추가** — `POST /api/v1/dev/judge`(`controller/dev/DevJudgementController`).
  - 🔒 **운영에 새 경로를 열지 않는다**: 테스트 로그인과 **같은 조건**(`TestLoginEnabledCondition`, `challenge.dev.test-login.enabled=true`)일 때만 빈이 생긴다 → 운영은 핸들러 없음. permitAll 도 두지 않았다(JWT 필요, `anyRequest().authenticated()`).
  - **근거 — 판정 경로를 새로 만들지 않았다**: 자정 스케줄러가 부르는 그 함수 `ChallengeJudgementRunner.run()` 을 그대로 부른다(AI 판별 → 판정·정산 → 만료, 대상 선정 `deadline <= now` 도 같다). "마감 무시" 분기를 서버에 두지 않고, 스크립트가 **로컬 DB 에서 그 챌린지의 마감을 오늘 00:00 으로 당긴 뒤** 호출한다. 그래서 스크립트로 확인한 결과가 배치 동작을 그대로 보증한다.
  - 다른 안(검토 후 기각): ① SQL 로 결과를 직접 쓰기 — 정산·전적·AI 를 재구현하게 된다(판정 규칙 사본 금지 원칙 위반) ② 서버 재기동으로 기동 직후 배치(`runOnStartup`) 유도 — "지금" 이 아니고 매번 재기동이 필요.

## 사용법 (요약 — 전체는 `challenge-server/scripts/README.md`)
1. 로컬 서버를 테스트 로그인 켠 채로(루트 `.env` 에 이미 `CHALLENGE_DEV_TEST_LOGIN_ENABLED=true`) 띄운다.
2. 휴대폰: debug 빌드 · 로컬 서버 주소 · 테스트 로그인으로 테스터 한 명.
3. 터미널: `export PHONE_TESTER=1` (휴대폰 번호, 안 쓰면 `none`) — **필수**.

## 명령 목록
| 명령 | 동작 |
|---|---|
| `play.sh login N` | 테스터N 토큰(캐시 `~/.cache/challenge-play`, 살아 있으면 재사용) |
| `play.sh friend A B` | 친구 맺기(이미 친구면 통과, 휴대폰 쪽은 수락 안내) |
| `play.sh create N --to M [--to K] (--point X \| --text "..") [--date] [--mission]` | 도전장 신청(서명 포함). stdout = challengeId |
| `play.sh accept N ID [미션]` · `reject` · `start` · `forfeit` · `cancel` | 응답·지금 시작·기권·취소 |
| `play.sh verify N ID [사진]` | 인증 제출(없으면 64px 기본 JPEG 생성 — sips) |
| `play.sh judge [ID]` | 지금 판정 — ID 가 있으면 마감을 오늘 00:00 으로 당긴 뒤 `/dev/judge` |
| `play.sh balance N [값]` | 잔액 조회/설정(로컬 DB, `points = Σ원장` 유지 — 지급 행을 역산) |
| `play.sh status ID` | 참가자별 응답·인증·기권·결과·받은 포인트·잔액(DB 읽기) |

시나리오: `scenario-point-short.sh`(포인트 부족 → 705 → 취소 환불) · `scenario-group-reject.sh`(3인 그룹 1명 거절 → 2명 시작 → 판정·정산, 테스터1 수락은 휴대폰) · `scenario-forfeit-settle.sh`(기권 즉시 정산 / 마감 뒤 기권 705 → 판정 BOTH_LOSE 소멸).

## 안전장치
| 장치 | 동작 | 실측 |
|---|---|---|
| 로컬 전용 | `BASE`·`PGHOST` 호스트가 localhost/127.0.0.1 아니면 종료 | `BASE=https://api.woo-challenge.shop` → 거부, `PGHOST=10.0.0.5` → 거부 |
| 휴대폰 세션 보호 | `PHONE_TESTER` 미지정이면 거부, 그 번호 login 거부 (test-login = refresh 회전 → 1시간 뒤 앱이 로그인 화면으로 튕김) | 미지정 → 거부, `PHONE_TESTER=1 login 1` → 거부. 시나리오 실행 전후 테스터1 `refresh_token_issued_at` 불변(13:33:42) |
| 실데이터 보호 | DB 쓰기는 테스터 행만. `judge ID` 마감 당기기는 참가자 전원이 테스터일 때만 | 코드 가드(`kakao_id BETWEEN 999000001 AND 999000003`) |
| 운영 경로 없음 | `/dev/judge` 는 fail-closed 조건 + JWT | `DevJudgementIsolationTest` 3건(미설정·비"true" 6종 → 빈 없음 / true → 실행기 1회 위임) |

## 돌린 결과 (로컬 서버, 2026-12-14 14:04 — 사용자가 새 코드로 재기동한 서버, OpenAPI 에 `/api/v1/dev/judge` 확인)
휴대폰 = 테스터1 로 보고 `PHONE_TESTER=1` (근거: DB `refresh_token_issued_at` — 테스터1 오늘 13:33, 테스터2 8/31(만료), 테스터3 없음). 테스터2·3 만 쓰는 시나리오 2개를 돌렸다. 그룹 시나리오는 테스터1 수락이 휴대폰 단계라 자동 실행하지 않았다.

### scenario-point-short.sh 2 3
```
════ 0. 준비 — 친구 · 잔액
· 테스터2 → 테스터3 친구 요청
  → 200 {"requestId": 16, "status": "PENDING"}
· 테스터3 수락
  → 200 {"friendshipId": 16, "status": "ACCEPTED"}
테스터2 잔액: 100000 (원장 합 100000)
테스터3 잔액: 5000 (원장 합 5000)
════ 1. 테스터2 → 테스터3  POINT 10,000 신청
  → 200 {"challengeId": 40, "status": "PENDING", "challengeDate": "2026-12-14", "deadline": "2026-12-15 00:00:00"}
  challengeId=40 · 신청자 잔액 90000 (기대 90000)
════ 2. 테스터3 수락 시도 (잔액 5,000 < 판돈 10,000)
  → 705 포인트가 부족해요
  수락자 잔액 5000 (기대 5000 — 불변)
챌린지 40 · PENDING · POINT 10000 · 마감 2026-12-15 00:00:00
  이름   응답    인증    기권   결과     받음   잔액
  테스터2 SIGNED    -                  -          -        90000
  테스터3 WAITING   -                  -          -        5000
════ 3. 신청자 취소 → 신청자 환불
  → 200 {"challengeId": 40}
  신청자 잔액 100000 (기대 100000)
════ 4. 정리 — 테스터3 잔액 원복 (300000)
테스터3 잔액: 300000 (원장 합 300000)
```

### scenario-forfeit-settle.sh
```
✅ 테스터2 ↔ 테스터3 이미 친구
════ ① 기권 즉시 정산
  → 200 {"challengeId": 41, "status": "PENDING", "challengeDate": "2026-12-14", "deadline": "2026-12-15 00:00:00"}
  → 200 {"challengeId": 41, "status": "IN_PROGRESS"}
  → 200 {"challengeId": 41, "status": "COMPLETED", "myResult": "LOSE", "completedAt": "2026-12-14 14:04:35"}
챌린지 41 · COMPLETED · POINT 5000 · 마감 2026-12-15 00:00:00 · 소멸 0
  이름   응답    인증    기권   결과     받음   잔액
  테스터2 SIGNED    FAILED             WIN        10000    105000
  테스터3 SIGNED    FAILED    forfeit  LOSE       0        295000
  기대: COMPLETED · 테스터2 WIN 10000 / 테스터3 LOSE 0
════ ② 마감 뒤 기권은 거부
  → 200 {"challengeId": 42, "status": "PENDING", "challengeDate": "2026-12-14", "deadline": "2026-12-15 00:00:00"}
  → 200 {"challengeId": 42, "status": "IN_PROGRESS"}
  → 705 마감이 지나 기권할 수 없어요
  기대: 705 마감이 지나 기권할 수 없어요
· 챌린지 42 마감을 오늘 00:00 으로 당김 (IN_PROGRESS)
  → 200 {"judged": 1, "expired": 0, "failed": 0, "skipped": 0, "aiRejected": 0, "aiFailOpen": 0}
챌린지 42 · COMPLETED · POINT 5000 · 마감 2026-12-14 00:00:00 · 소멸 10000
  이름   응답    인증    기권   결과     받음   잔액
  테스터2 SIGNED    FAILED             BOTH_LOSE  0        100000
  테스터3 SIGNED    FAILED             BOTH_LOSE  0        290000
  기대: COMPLETED · 둘 다 미인증 → BOTH_LOSE · 소멸 10000
```
실행 후: `points ≠ Σ원장` 사용자 0명. 잔액 변화(테스트 계정): 테스터2 100,000(시나리오가 신청자 잔액을 100,000 으로 맞춘 뒤 +5,000 −5,000), 테스터3 290,000.

## 테스트 결과 (서버 코드 변경분 포함)
`./gradlew build` + 모든 test 태스크 `--rerun`, colima env 3개 → **BUILD SUCCESSFUL**. XML 집계 — 전부 실행 직후 생성분:

| 모듈 | tests | failures | errors | skipped |
|---|---|---|---|---|
| app | 316 | 0 | 0 | 0 |
| service | 427 | 0 | 0 | 0 |
| domain/model | 103 | 0 | 0 | 0 |
| infra/external | 58 | 0 | 0 | 0 |
| core | 29 | 0 | 0 | 0 |
| **합계** | **933** | **0** | **0** | **0** |

신규: `app/.../controller/dev/DevJudgementIsolationTest.kt` 3건.

## Working tree (challenge-server, 미커밋 — 전부 신규)
- `controller/src/main/kotlin/com/lwg/challenge/controller/dev/DevJudgementController.kt`
- `app/src/test/kotlin/com/lwg/challenge/controller/dev/DevJudgementIsolationTest.kt`
- `scripts/play.sh` · `scripts/scenario-point-short.sh` · `scripts/scenario-group-reject.sh` · `scripts/scenario-forfeit-settle.sh` · `scripts/README.md`

## 미해결 / 메모
- `scenario-group-reject.sh` 는 휴대폰(테스터1) 수락 단계가 있어 이번엔 자동 실행하지 않았다(`PHONE_TESTER=none` 이면 끝까지 자동).
- `/dev/judge` 는 배치와 같아 **마감 지난 모든 챌린지**(테스터 외 포함)를 판정·만료한다 — 자정 배치가 어차피 할 일이라 결과는 같다. 특정 챌린지만 고르는 기능은 두지 않았다(배치와 다른 경로가 된다).
- 시나리오는 테스트 계정 잔액을 바꾼다(포인트 부족 시나리오는 받는 사람 잔액만 원복). 필요하면 `play.sh balance N 값` 으로 맞춘다.

---

## 2단계 — 포인트 부족 전 생애 실DB 시나리오 테스트 (2026-12-14)

### 구현
- `challenge-server/app/src/test/kotlin/com/lwg/challenge/integration/PointLifecycleE2ETest.kt` (신규, 847줄, 10 테스트 = S1~S10).
- 실 Postgres(Testcontainers `postgres:16-alpine`) + Flyway V1~V18 전부 적용(로그 "Successfully applied 17 migrations … now at version v18").
- 상태는 **API 로만** 만든다 — MockMvc(SecurityFilter → 컨트롤러 → 서비스 → JPA → Postgres), S2·S6 은 실제 Tomcat 포트로 병렬 HTTP, 인증은 실제 multipart JPEG, 판정은 `POST /api/v1/dev/judge`(= `ChallengeJudgementRunner.run()`), 탈퇴는 실제 `DELETE /api/v1/users/me`(카카오 unlink 포트만 `@MockitoBean`). 서비스·리포지토리 직접 호출 0. JDBC 는 스펙 허용 3가지뿐(사용자·친구·잔액 준비 — 지급 행 역산 / 마감 UPDATE / 조회).
- 매 시나리오 끝 I1~I3, 실패 요청마다 I4(잔액·원장·참가자 서명·거절·기권·결과·지급액·챌린지·계약서·인증·알림 수 전체 스냅샷 전후 비교).
- 기대값 = 현행 규칙(point-bet P1~P20·§10 O1~O5, group G29, forfeit 마감 경계). S7·S9·S10 기대값 21곳에 `// point-ledger 에서 개정`.

### 시나리오별 결과
| # | 결과 | 확인한 것 |
|---|---|---|
| S1 생성 | ✅ PASS | 잔액<판돈 700 `포인트가 부족해요`·미생성 / 잔액=판돈 성공 → 0 / 0P 는 1P 판도 700, `1.5` 는 P19 문구 / 0P 도 TEXT 가능·원장 0 |
| S2 동시 생성 | ✅ PASS | 실 HTTP 병렬 3라운드 모두 정확히 1건 200, 나머지 700. 실패 측 챌린지·계약서·알림·원장 흔적 0 |
| S3 1:1 수락 | ✅ PASS | 수락자 부족 705·서명 없음 → 거절 → REJECTED, 신청자 환불 |
| S4 그룹 수락 | ✅ PASS | 부족한 1명만 705. 그 사람 거절 → G29 남은 사람끼리 시작, 묶인 30,000 정확. 변형(서명 1명 남음) → 파기·신청자 환불 |
| S5 대기 중 변동 | ✅ PASS | 다른 판에서 져서 부족 → 두 도전장 모두 705 → 거절 경로·만료 경로 각각 환불 |
| S6 동시 수락 | ✅ PASS | 실 HTTP 병렬 3라운드 모두 1건만 성공. 실패 판의 서명·계약서·원장 = 요청 전 스냅샷 |
| S7 대기 종료 | ✅ PASS | 만료·취소 → 서명자 전원 환불. 지금 시작 → 빠진 사람 원장 0, 서명자 몫 20,000 잔류 (개정 표시) |
| S8 진행 | ✅ PASS | 1:1 기권 즉시 정산. 그룹 기권자 즉시 LOSE·payout 은 종료 전 null → 판정 때 DRAW 끼리 분배. 마감 뒤 기권 705 `마감이 지나 기권할 수 없어요`·무변경 |
| S9 판정 | ✅ PASS | 한 배치에 5판 — 승패 / 무승부 / 전원 실패(소멸 2,000) / 5인 기권 섞임(2,503·2,502, 나머지 1 은 신청자) / 기권 후 전원 실패(소멸 3,000). 재실행 무변경 (개정 표시) |
| S10 탈퇴 | ✅ PASS | O1 보낸 PENDING 삭제·서명자 환불 / O2 받아서 서명한 PENDING 유지 → 만료 시 환불 / O3 진행 중 자동 기권 없이 미인증 패 / O4 탈퇴자에게도 판정값대로 지급 (개정 표시) |

### 발견 사항
- 🔴 **없음** — 현행 규칙과 다른 동작·규칙 공백 0건, `@Disabled` 0건, 서버 main 코드 변경 0.
- 🟡 **탈퇴 계정에 포인트가 계속 쌓인다** — O2 만료 환불·O4 지급이 탈퇴 계정으로 들어간다(S10 에서 탈퇴자 잔액 994,000). 규칙(P13·O4)대로지만 아무도 쓸 수 없는 포인트다. point-ledger L17 에서 다시 볼 항목.
- 🟡 미커버: 탈퇴자가 서명한 그룹 PENDING 을 남은 사람이 수락해 **시작**되는 경로(판정값대로 탈퇴자 패 예상) · AI 판별 **거부** 경로(테스트는 Gemini 키 없음 = NoOp 통과).
- 🟡 S2·S6 은 요청이 DB 에서 실제로 겹쳤는지까지는 증명하지 못한다 — 어떤 순서여도 "정확히 1건만" 이 기대값이라 단언은 유효하다.
- 🟢 생성·수락 부족 700/705 문구 통일, 롤백 시 행 0, 환불 5경로, 정산 3경로(배치·1:1 기권·그룹 1명 남는 기권), 멱등, 마감 뒤 기권 705, G29 — 전부 현행 규칙대로.

### 테스트 위치가 증명하는 것
- 같은 S1 안에서 층별 차단이 각각 일어난다: 토큰 없음 → SecurityFilter bare 401 / `1.5` → 컨트롤러 역직렬화 700(P19 문구) / 잔액 부족 → DB 조건부 UPDATE 700 + 이미 INSERT 된 챌린지 행 롤백 소멸. 기존 smoke(JPA 제외)가 못 잡던 JPQL·마이그레이션·락·트랜잭션 롤백을 이 테스트가 탄다.
- **뮤테이션(빨강 확인 → 원복 → 초록 재확인, main `git diff` 0)**:
  1. I2 — `PointRepositoryImpl.change` 의 원장 `saveAndFlush` 주석 처리 → **10/10 실패**. 예 S8 `I2 — 사용자 30 points = Σ원장 ==> expected: <1005000> but was: <1000000>`.
  2. I3 — `ChallengeCommandService.cancel` 의 `refundSigned` 제거 → **S7 1건만 실패** `I3 — 챌린지 29(삭제) 종료 판 묶인 잔여 0: lock=20000 paid=0 refund=0 burned=0 ==> expected: <0> but was: <20000>`.

### 실행 시간 · 테스트 숫자
- 새 테스트만: `./gradlew :app:test --tests '…PointLifecycleE2ETest' --rerun` → BUILD SUCCESSFUL, 벽시계 15초(스위트 3.2초), 10/0/0/0. (backend 세션이 재실행해 재확인)
- 전체: `./gradlew build` + 모든 test 태스크 `--rerun`(IntelliJ 서버가 떠 있어 clean·`--rerun-tasks` 미사용), colima env → **BUILD SUCCESSFUL in 1m 19s**, XML 전부 실행 직후 생성분.

| 모듈 | tests | failures | errors | skipped |
|---|---|---|---|---|
| app | 326 | 0 | 0 | 0 |
| service | 427 | 0 | 0 | 0 |
| domain/model | 103 | 0 | 0 | 0 |
| infra/external | 58 | 0 | 0 | 0 |
| core | 29 | 0 | 0 | 0 |
| **합계** | **943** | **0** | **0** | **0** |

### Working tree (challenge-server, 미커밋 — 전부 신규)
- 2단계: `app/src/test/kotlin/com/lwg/challenge/integration/PointLifecycleE2ETest.kt`
- 1단계(그대로): `controller/.../controller/dev/DevJudgementController.kt`, `app/.../controller/dev/DevJudgementIsolationTest.kt`, `scripts/{play.sh, scenario-point-short.sh, scenario-group-reject.sh, scenario-forfeit-settle.sh, README.md}`
