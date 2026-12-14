# Backend Report — notification-landing (N7 걸 수 있는지)

- **작성**: 2026-12-14 by backend-dev (challenge-server 세션)
- **계약**: [api-contract.md](./api-contract.md) — confirmed (mobile challenge-app-18 OK · design oathbound-challenges-bc 문구 결정)
- **커밋**: `73962cd` feat: 포인트 내기 신청 시 초대자 잔액 검사 + 걸 수 있는지 조회(bet-eligibility) (2026-12-14, 사용자 지시) — E2E S11·scripts 조정은 `636c4c1`. 미푸시·배포 안 함.

## 구현 요약
- **검사는 한 곳** — 생성(`ChallengeCommandService.create`)에 있던 초대자 검사를 private 함수로 추출해 생성과 조회가 같이 쓴다: `requireInviteeShape`(빈 → 5명+ → 중복 → 자기 자신) → `loadInvitees`(없는·비활성 → 친구 아님) → `requireInviteesCanAfford`(초대자 잔액, POINT 만). 생성의 기존 순서·문구는 그대로(기존 테스트 전부 초록).
- **§1 조회** `GET /api/v1/challenges/bet-eligibility` — `ChallengeCommandService.betEligibility(me, betPoint, userIds): BetEligibilityView`(readOnly). 응답 `data { betPoint, items[{userId, canBet}] }`, 요청 순서 보존. 잔액 숫자는 `PointService.canAfford(userIds, amount): Map<Long, Boolean>` 밖으로 나가지 않는다. 친구 아님·없는 사용자면 **잔액을 읽지도 않고** 700.
  - 파라미터는 문자열로 받아 직접 파싱 — `userIds=12,15` / `userIds=12&userIds=15` / 공백 포함 모두 같은 결과, 숫자 아닌 값·`betPoint` 비정수는 500 이 아니라 700.
- **§2 생성 검증** — 친구 검사 바로 뒤, `saveAndFlush` 앞(INSERT 자체가 없다 → 신청자 차감보다도 앞). 문구 `지연님의 포인트가 부족해서 걸 수 없어요` / `지연·소영님의 …`(가운뎃점, 초대 순). TEXT 는 잔액 조회 없음. 잠금 없는 조회(생성 뒤 변동은 수락 705 가 막는다).
- **포트** `PointRepository.balancesOf(userIds): Map<Long, Long>` — 어댑터는 `PointLedgerJpaRepository.findPointsByIds`(native `SELECT id, points FROM users WHERE id IN (...)`). `users.points` 는 계속 `UserEntity` 에 매핑하지 않는다(로그인 MERGE 덮어쓰기 방지 결정 유지).

## 엔드포인트
| Method | Path | 인증 | 상태 |
|---|---|---|---|
| GET | `/api/v1/challenges/bet-eligibility` | JWT | implemented |
| POST | `/api/v1/challenges` (초대자 잔액 검증 추가) | JWT | implemented |

## 변경된 파일 (challenge-server, 미커밋)
- 수정: `domain/repository/.../point/PointRepository.kt`, `infra/jpa/.../point/PointLedgerJpaRepository.kt`, `infra/repositoryimpl/.../point/PointRepositoryImpl.kt`, `service/.../point/PointService.kt`, `service/.../challenge/ChallengeCommandService.kt`, `controller/.../challenge/ChallengeCommandController.kt`, `controller/.../challenge/dto/ChallengeCommandDtos.kt`
- 테스트 수정: `service/.../point/FakePointRepository.kt`, `app/.../controller/WireShapeContractTest.kt`, `app/.../controller/challenge/ChallengeCommandControllerTest.kt`, `app/.../integration/PointBetIntegrationTest.kt`
- 테스트 신규: `service/.../challenge/BetEligibilityServiceTest.kt`
- e2e-harness 산출물(미커밋)에 반영: `app/.../integration/PointLifecycleE2ETest.kt`(S11 추가, S3·S4·S7 준비 변경), `scripts/scenario-point-short.sh`(생성 뒤 잔액 감소로 순서 변경)

## 테스트 결과
`./gradlew build` + 모든 test 태스크 `--rerun`(IntelliJ 서버 보호로 clean·`--rerun-tasks` 미사용), colima env → **BUILD SUCCESSFUL**. XML 전부 이번 실행분(backend 세션 재확인: 최고령 2분).

| 모듈 | tests | failures | errors | skipped |
|---|---|---|---|---|
| app | 333 | 0 | 0 | 0 |
| service | 443 | 0 | 0 | 0 |
| domain/model | 103 | 0 | 0 | 0 |
| infra/external | 58 | 0 | 0 | 0 |
| core | 29 | 0 | 0 | 0 |
| **합계** | **966** | **0** | **0** | **0** |

신규 테스트:
- `BetEligibilityServiceTest` 16 — canBet 경계(= true / < false / >), 순서 보존, 친구 아님·없는 사용자는 잔액 미조회, §1 검증 순서, 같은 입력이면 조회·생성 같은 문구 / 생성: 1명·여러 명 문구와 초대 순, 아무것도 안 쓰임, 경계 = 통과, 초대자·신청자 동시 부족 → 초대자 문구, 친구 아님이 초대자 부족보다 먼저, TEXT 는 잔액 조회 없음.
- 컨트롤러 슬라이스 5 — userIds 쉼표형·반복형·공백 동일, 응답 키, 파싱 실패 700(500 아님), 친구 아님이면 data 없음.
- `WireShapeContractTest` 1 — 응답 키 집합 고정(잔액 필드 금지).
- **E2E S11** (`PointLifecycleE2ETest`, 실 Postgres) — 조회: 요청 순서 그대로(false / true(잔액 = betPoint) / false), 두 직렬화 동일, 키는 userId·canBet 뿐, 조회는 아무것도 안 씀(I4) · 조회 에러 전부 실경로 700 · 토큰 없으면 401(실 필터). 생성: 1명 부족·여러 명 부족(`소영·지연님의 …`, 초대 순)·초대자+신청자 동시 부족 → 700, I4 전체 스냅샷 불변·챌린지 0건·신청자 잔액 그대로. TEXT 성공, 초대자 잔액 = betPoint 면 생성되고 초대자는 차감 안 됨. 끝에 I1~I3.

### 바꾼 기존 시나리오와 이유
N7 로 "생성 시점부터 초대자가 부족한" 준비는 이제 생성에서 700 으로 막힌다(의도된 새 동작). 그래서 아래는 **생성 때는 충분 → 생성 뒤 잔액을 낮춤 → 수락 705** 로 바꿨다. 각 시나리오가 검증하는 것(수락 부족 705·거절/파기 환불·G29)과 기대값은 그대로다.
| 테스트 | 변경 |
|---|---|
| E2E S3 | 수락자 B 를 충분한 잔액으로 생성 → 생성 뒤 5,000 |
| E2E S4 | C 를 충분 → 생성 뒤 5,000. 변형의 B2 도 생성 뒤 1 |
| E2E S7 | ③ 지금 시작 판의 C 를 생성 직후 5,000 (C 는 어느 판에도 서명하지 않아 ①② 결과 동일) |
| E2E S5·S6 | 변경 없음 — 원래 생성 시점에 충분한 구조 |
| `PointBetIntegrationTest` "생성 잔액 부족 700" | 이 테스트는 **신청자** 부족·롤백을 본다 — 초대자 잔액을 판돈 이상으로 올림(`setGrantBalance` 헬퍼, 원장 불변식 유지) |
| `PointBetIntegrationTest` "수락 잔액 부족 705" | 순서를 바꿔 도전장을 먼저 받은 뒤 수락자가 다른 판에 걸어 부족해지게 |
| `scripts/scenario-point-short.sh` | 받는 사람 잔액 5,000 을 생성 **뒤**로 |

## 발견 사항
- 🔴 없음 — 현행 규칙과 다른 동작 0.
- 🟡 **잔액 추정 위험**(계약 "알려 둘 위험") — `canBet` 반복 조회로 친구 잔액을 이분 탐색(약 20회)할 수 있다. 서버 빈도 제한·금액 구간화 미적용, pm 판단 대기. mobile 도 "클라이언트 제한은 우회 가능 — 서버 제한 필요" 에 동의.
- 🟢 `users.points` 매핑 금지 결정 유지(native 조회), 생성·조회 문구 단일 출처.

---

## 실서버 E2E (2026-12-14 15:07~15:09, 로컬 서버)

- 대상: 사용자가 15:06:33 에 재기동한 로컬 서버. OpenAPI 에 `/api/v1/challenges/bet-eligibility` · `/api/v1/dev/judge` · `/api/v1/auth/test-login` 모두 있음 확인 후 진행.
- `PHONE_TESTER=1` — 테스터1 로그인 0회(스크립트는 테스터2·3 토큰만 사용). "친구 아님" 확인에는 테스터2와 친구가 아닌 이우건(id 1)을 **조회만** 했다(쓰기 0).

### 결과 요약
| # | 확인 | 결과 |
|---|---|---|
| N7-1 | 조회 canBet=true (테스터3 잔액 충분) | ✅ PASS |
| N7-2 | 조회 canBet=false (`balance 3 1`) · 반복형 `userIds=16&userIds=14` 요청 순서 보존 | ✅ PASS — 응답에 잔액 숫자 없음(키: `betPoint`·`items[userId,canBet]`) |
| N7-3 | 친구 아님 → 700 / 없는 사용자 → 700 / `betPoint=1.5`·`userIds=abc` → 700(500 아님) | ✅ PASS |
| N7-4 | 생성 거부 1:1 → 700 `테스터3님의 포인트가 부족해서 걸 수 없어요` · I4(챌린지·참가자·계약서·원장·알림 수·잔액 전후 동일) | ✅ PASS |
| N7-4b | 그룹(테스터3·테스터1, 테스터3만 부족) → 같은 문구, 미생성 | ✅ PASS |
| S-short | `scenario-point-short.sh 2 3` — 생성 뒤 잔액 감소 → 수락 705 → 취소 환불 | ✅ PASS |
| S-reject | 생성 → 잔액 감소 → 수락 705 → **거절** → REJECTED · 신청자 환불 100,000 | ✅ PASS |
| S-forfeit | `scenario-forfeit-settle.sh` — 기권 즉시 정산(WIN 10,000 / LOSE 0) · 마감 뒤 기권 705 · `/dev/judge` judged=1 → BOTH_LOSE 소멸 10,000 | ✅ PASS |
| I1·I2 | 실행 후 전체 사용자 잔액 ≥ 0, 잔액 = 원장 합 | ✅ PASS (위반 0 / 0) |

### 출력 원문 — N7
```
✅ 테스터2 로그인 (userId=15, 토큰 캐시 /Users/hwamulman/.cache/challenge-play/tester2.token)
## N7-1 조회 canBet=true (테스터3 잔액 충분)
$ GET bet-eligibility?betPoint=10000&userIds=16
{"data":{"betPoint":10000,"items":[{"userId":16,"canBet":true}]},"error":false,"code":200,"message":""}
테스터3 잔액: 1 (원장 합 1)
## N7-2 조회 canBet=false (테스터3 잔액 1)
$ GET bet-eligibility?betPoint=10000&userIds=16
{"data":{"betPoint":10000,"items":[{"userId":16,"canBet":false}]},"error":false,"code":200,"message":""}
$ 반복형 userIds=16&userIds=14
{"data":{"betPoint":10000,"items":[{"userId":16,"canBet":false},{"userId":14,"canBet":true}]},"error":false,"code":200,"message":""}
## N7-3 친구 아님 (이우건 id=1)
{"error":true,"code":700,"message":"친구에게만 챌린지를 걸 수 있어요"}
## N7-3b 없는 사용자 / 파싱 실패
{"error":true,"code":700,"message":"상대를 찾을 수 없어요"}
{"error":true,"code":700,"message":"걸 포인트를 1 이상 입력해주세요"}
{"error":true,"code":700,"message":"함께할 친구를 골라주세요"}
## N7-4 생성 거부 (테스터3 잔액 1 < 10000)
before: challenges=3 participants=6 contracts=3 ledger=12 notif=7 pts2=100000 pts3=1
  → 700 테스터3님의 포인트가 부족해서 걸 수 없어요
❌ 700 테스터3님의 포인트가 부족해서 걸 수 없어요
after:  challenges=3 participants=6 contracts=3 ledger=12 notif=7 pts2=100000 pts3=1
I4: PASS (불변)
## 그룹 생성 거부 이름 나열 확인 (테스터2 → 테스터3·테스터1 중 테스터3만 부족)
  → 700 테스터3님의 포인트가 부족해서 걸 수 없어요
❌ 700 테스터3님의 포인트가 부족해서 걸 수 없어요
테스터3 잔액: 290000 (원장 합 290000)
```

### 출력 원문 — scenario-point-short.sh
```
$ PHONE_TESTER=1 scripts/scenario-point-short.sh 2 3
════ 0. 준비 — 친구 · 잔액
✅ 테스터2 ↔ 테스터3 이미 친구
테스터2 잔액: 100000 (원장 합 100000)
════ 1. 테스터2 → 테스터3  POINT 10,000 신청
  → 200 {"challengeId": 43, "status": "PENDING", "challengeDate": "2026-12-14", "deadline": "2026-12-15 00:00:00"}
  challengeId=43 · 신청자 잔액 90000 (기대 90000)
테스터3 잔액: 5000 (원장 합 5000)
════ 2. 테스터3 수락 시도 (잔액 5,000 < 판돈 10,000)
  → 705 포인트가 부족해요
  수락자 잔액 5000 (기대 5000 — 불변)
챌린지 43 · PENDING · POINT 10000 · 마감 2026-12-15 00:00:00
  이름   응답    인증    기권   결과     받음   잔액
  테스터2 SIGNED    -                  -          -        90000
  테스터3 WAITING   -                  -          -        5000
════ 3. 신청자 취소 → 신청자 환불
  → 200 {"challengeId": 43}
  신청자 잔액 100000 (기대 100000)
════ 4. 정리 — 테스터3 잔액 원복 (290000)
테스터3 잔액: 290000 (원장 합 290000)
```

### 출력 원문 — 거절 환불 경로
```
$ create 2 --to 3 --point 10000 → balance 3 5000 → accept 3 → reject 3
  → 200 {"challengeId": 46, "status": "PENDING", "challengeDate": "2026-12-14", "deadline": "2026-12-15 00:00:00"}
challengeId=46
테스터2 잔액: 90000 (원장 합 90000)
테스터3 잔액: 5000 (원장 합 5000)
  → 705 포인트가 부족해요
  → 200 {"challengeId": 46, "status": "REJECTED"}
챌린지 46 · REJECTED · POINT 10000 · 마감 2026-12-15 00:00:00
  이름   응답    인증    기권   결과     받음   잔액
  테스터2 SIGNED    -                  -          -        100000
  테스터3 REJECTED  -                  -          -        5000
테스터2 잔액: 100000 (원장 합 100000)
테스터3 잔액: 280000 (원장 합 280000)
I2 위반 사용자 수: 0
I1 음수 잔액: 0
```

### 출력 원문 — scenario-forfeit-settle.sh
```
$ PHONE_TESTER=1 scripts/scenario-forfeit-settle.sh
✅ 테스터2 ↔ 테스터3 이미 친구
════ ① 기권 즉시 정산
  → 200 {"challengeId": 44, "status": "PENDING", "challengeDate": "2026-12-14", "deadline": "2026-12-15 00:00:00"}
  → 200 {"challengeId": 44, "status": "IN_PROGRESS"}
  → 200 {"challengeId": 44, "status": "COMPLETED", "myResult": "LOSE", "completedAt": "2026-12-14 15:08:00"}
챌린지 44 · COMPLETED · POINT 5000 · 마감 2026-12-15 00:00:00 · 소멸 0
  이름   응답    인증    기권   결과     받음   잔액
  테스터2 SIGNED    FAILED             WIN        10000    105000
  테스터3 SIGNED    FAILED    forfeit  LOSE       0        285000
  기대: COMPLETED · 테스터2 WIN 10000 / 테스터3 LOSE 0
════ ② 마감 뒤 기권은 거부
  → 200 {"challengeId": 45, "status": "PENDING", "challengeDate": "2026-12-14", "deadline": "2026-12-15 00:00:00"}
  → 200 {"challengeId": 45, "status": "IN_PROGRESS"}
  → 705 마감이 지나 기권할 수 없어요
  기대: 705 마감이 지나 기권할 수 없어요
· 챌린지 45 마감을 오늘 00:00 으로 당김 (IN_PROGRESS)
  → 200 {"judged": 1, "expired": 0, "failed": 0, "skipped": 0, "aiRejected": 0, "aiFailOpen": 0}
챌린지 45 · COMPLETED · POINT 5000 · 마감 2026-12-14 00:00:00 · 소멸 10000
  이름   응답    인증    기권   결과     받음   잔액
  테스터2 SIGNED    FAILED             BOTH_LOSE  0        100000
  테스터3 SIGNED    FAILED             BOTH_LOSE  0        280000
  기대: COMPLETED · 둘 다 미인증 → BOTH_LOSE · 소멸 10000
```

### 실행 후 I2
```
 id | nickname | points | ledger_sum | i2 
----+----------+--------+------------+----
  1 | 이우건   | 800000 |     800000 | t
 14 | 테스터1  | 100000 |     100000 | t
 15 | 테스터2  | 100000 |     100000 | t
 16 | 테스터3  | 280000 |     280000 | t
(4개 행)

 nickname | refresh_token_issued_at 
----------+-------------------------
 테스터1  | 
(1개 행)

```

### 휴대폰(테스터1)에서 할 일 — 이번에 건너뜀
1. **group-reject** — `PHONE_TESTER=1 scripts/scenario-group-reject.sh`: 테스터2 가 테스터1·3 에게 POINT 그룹 신청 → 테스터3 거절 → 📱 테스터1 수락 → 시작 확인 → 테스터2 인증 → 판정 → 테스터2 WIN 20,000.
2. **N7 만들기 화면(앱 연동 후)** — 테스터1 로 포인트 금액 입력 → 친구별 `걸 수 있어요 / 포인트가 부족해요` 표시. 부족 표시용: 터미널에서 `scripts/play.sh balance 3 1`.
3. **맹세 화면 잔액 부족 카드** — 터미널에서 테스터2 가 테스터1 에게 신청(`play.sh create 2 --to 1 --point 50000`) → 신청 **뒤** 터미널에서 테스터1 잔액을 낮춘다(`play.sh balance 1 1000` — DB 만 바꾸고 로그인하지 않아 휴대폰 세션에 영향 없음) → 📱 맹세 화면의 `포인트가 부족해요` 안내 확인.
4. **생성 700 스낵바(경합)** — 📱 테스터1 로 테스터3 에게 포인트 신청 화면까지 간 뒤, 제출 직전 터미널에서 `play.sh balance 3 1` → 제출 → 스낵바 `테스터3님의 포인트가 부족해서 걸 수 없어요` 확인.

### 관찰 (실패 아님)
- 실행 중 테스터1 `refresh_token_issued_at` 이 15:07:07 → **NULL** 로 바뀌었다(= 로그아웃 처리). 스크립트는 테스터1 토큰을 만들거나 쓰지 않았다 — 같은 시간대 이우건 잔액이 1,000,000 → 800,000 으로 바뀐 것과 함께 보면 **사용자가 휴대폰에서 계정을 바꾼 것**으로 보인다. 확인 필요 시 사용자에게.
- 시나리오가 테스트 계정 잔액을 바꿨다: 테스터2 100,000 · 테스터3 280,000(기권 정산·소멸 반영).
