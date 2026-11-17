# Backend Report — challenge-deadline-date

- **작성**: 2026-11-16 by backend-dev (ddl-backend)
- **레포**: `challenge-server` (branch `main`, HEAD `1f439d1`) — 🔴 **미커밋** (working tree 변경만. 커밋은 사용자 판단)
- **계약**: [api-contract.md](./api-contract.md) v3 — **confirmed** (2026-11-16, ddl-mobile 동의)

## 구현 요약

`POST /api/v1/challenges` 요청 바디에서 `deadlineType` 을 **삭제**하고 `challengeDate: "yyyy-MM-dd"` 를 **필수**로 교체했다(하위 호환 없음, spec D5). 서버는 그 날짜를 `KST 오늘 ≤ d ≤ 오늘.plusMonths(3)`(양끝 포함)로 검증하고, 마감은 기존과 같이 `d + 1일 00:00` 으로 만든다. 응답 shape 변경 없음, **마이그레이션 0**, 중복 판정·unique index 변경 없음.

## 결정 사항 — 형식 오류 경로: **B (String 수신 + service STRICT 파싱)**

| 안 | 내용 | 판정 |
|---|---|---|
| A | `LocalDate?` + `@JsonFormat(pattern = WIRE_DATE)` | ❌ 기각 |
| **B** | `String?` 수신 → service `LocalDate.parse`(ISO_LOCAL_DATE, STRICT) | ✅ 채택 |

**결정 근거(실측 2건)** — A 는 *문구가 하나 다르다* 수준의 문제가 아니라 **없는 날짜를 다른 날짜로 받아들인다.**
1. jshell(JDK 17): `LocalDate.parse("2026-02-30", ofPattern("yyyy-MM-dd"))` → **`2026-02-28`**(SMART resolver 의 말일 clamp). `LocalDate.parse("2026-02-30")` → `DateTimeParseException`.
2. 프로젝트 `@JsonTest` ObjectMapper 로 `@JsonFormat(pattern="yyyy-MM-dd") LocalDate` 에 `"2026-02-30"` 역직렬화 → 예외 없이 **`2026-02-28`**(일회성 probe, 삭제함).

부차 근거: 형식 오류·없는 날짜·범위 밖이 한 문구(`오늘부터 3개월 안의 날짜를 골라주세요`)로 통일되고, `signature` 의 *"문자열로 받아 검증은 우리가"* 선례와 같은 방향이다.

**고정 방법**: service 테스트가 범위 **안** 달의 없는 날짜 `2026-09-31` 을 거부하는지 본다(`2026-02-30` 은 과거라 SMART 로 회귀해도 범위 판정이 대신 거부해 버려서 이 회귀를 못 잡는다). **뮤테이션 확인**: 파싱을 `ofPattern("yyyy-MM-dd")` 로 바꾸면 `거부돼야 함: '2026-09-31'` 로 실패한다 — 원복 후 통과.

## 엔드포인트

| Method | Path | 인증 | 상태 |
|--------|------|------|------|
| POST | `/api/v1/challenges` | Bearer JWT | implemented (미배포 · 미커밋) |

## 변경된 모듈 & 파일

| 모듈 | 파일 | 변경 |
|---|---|---|
| `:core` | `core/src/main/kotlin/com/lwg/challenge/core/challenge/KstDeadlineCalculator.kt` | `DeadlineType` enum · `calculate(type, now)` **삭제**. `scheduleFor(date)` · `isSelectable(date, now)` · `MAX_MONTHS_AHEAD = 3` 추가. KDoc 정정 |
| `:controller` | `controller/.../challenge/dto/ChallengeCommandDtos.kt` | `CreateChallengeBody.deadlineType` 삭제 → `challengeDate: String?` (`@NotNull "마감을 선택해주세요"`, String 인 이유 KDoc). `ChallengeCreateData.deadline` `@Schema` 의 "TODAY 선택 시" 삭제 |
| `:controller` | `controller/.../challenge/ChallengeCommandController.kt` | `create` 에 `challengeDate` 전달. `@Operation` description 에 범위 기재 |
| `:service` | `service/.../challenge/ChallengeCommandService.kt` | `create(…, challengeDate: String, …)`. `parseSelectableDate` 추가. `now` 를 서명 검증 직후 **한 번** 읽어 범위·환산·중복·createdAt 이 공유. `MSG_DATE_OUT_OF_RANGE` 신설, `MSG_DUPLICATE_OWN` 문구 교체. 계약서 렌더에 `oathDate` 전달(생성 = `now` 날짜, 수락 재렌더 = `createdAt` 날짜) |
| `:service` | `service/.../challenge/ContractContent.kt` | 🔴 `render(…, oathDate)` 추가 — **머리말 = 서명한 날**(pm-lead 승인, 아래 §계약서 머리말). 마감 줄은 `challengeDate 24:00` 그대로 |
| `:service` | `service/.../challenge/ChallengeHistoryService.kt` | T-B4 — `DeadlineType` 인용을 `KstDeadlineCalculator` 로. `firstArchivedMonth` 의 "과거로 밀리지 않는다" 정정(아래 §T-B4) |
| `:domain:repository` | `domain/repository/.../challenge/ChallengeRepository.kt` | T-B4 — `findEarliestCompletedChallengeDate` 의 "과거로 밀리지 않는다" 정정 |
| test | `core/src/test/.../KstDeadlineCalculatorTest.kt` | enum 케이스 **이관**(자정 1초 전·자정 정각·심야 구제·월말·연말·윤년 전부 날짜 입력으로) + 범위 경계·clamp·윤년 clamp·자정 경계 신규 |
| test | `service/src/test/.../ChallengeCommandServiceTest.kt` | 64곳 이관(`TODAY`/`TOMORROW` → 날짜 문자열 상수) + 신규 8(머리말: 먼 날짜 생성 → 이틀 뒤 수락해도 머리말 = 생성일) |
| test | `service/src/test/.../ContractContentTest.kt` | 3개월 뒤 날짜 마감 표기 1건. `맹세 날짜와 마감 날짜가 같은 날이다` → **`오늘 마감이면 출력이 머리말 분리 이전과 바이트 단위로 같다`**(전체 문자열 비교 — 리터럴이 HEAD 사본에서도 통과함을 별도 확인) + `먼 날짜 마감이면 머리말은 서명한 날, 마감 줄은 마감 날짜다` 로 교체 |
| test | `app/src/test/.../ChallengeCommandControllerTest.kt` | 12곳 이관 + 신규 4(누락 · 구 앱 본문 · 범위 밖 문구 · 배열 값) |
| test | `app/src/test/.../integration/ChallengeCreateIntegrationTest.kt` | 5곳 이관 + 신규 2(3개월 뒤 생성→받은 도전장→수락 왕복 · 범위 밖/형식 오류 HTTP 200+700) + 중복 문구 갱신 |

`GlobalExceptionHandler.kt:67` · `GlobalExceptionHandlerTest.kt:39` 의 `{"deadlineType":"YESTERDAY"}`(2026-07-31 실측 이력)는 **손대지 않았다.**

### grep 기준 결과 — 🔴 **예외가 2줄이 아니라 3줄이다**

```
$ grep -rn "DeadlineType\|deadlineType" --include='*.kt' .   (build/ 제외)
app/src/test/.../ChallengeCommandControllerTest.kt:233   ← 구 앱 요청 본문
app/src/test/.../GlobalExceptionHandlerTest.kt:39         ← 2026-07-31 실측 이력
controller/.../GlobalExceptionHandler.kt:67               ← 2026-07-31 실측 이력
```

spec 수용 기준끼리 서로 부딪친다. *"구 앱 요청(`deadlineType` 만 실림)이 `마감을 선택해주세요` 로 떨어지는 것을 테스트 1건으로 고정"* 하려면 **그 본문에 구 필드명이 들어가야 한다.** 이 줄은 배포된 구 빌드가 실제로 보내는 바이트라 지우면 그 테스트는 아무것도 증명하지 못한다. 문자열을 쪼개 grep 을 피하는 것은 기준을 속이는 일이라 하지 않았다. 테스트 이름·주석에서는 구 필드명을 빼서 **본문 1줄**로 줄였다. → spec 의 grep 기준에 예외 1줄을 추가해야 한다.

## T-B4 — 규칙 결과 훑기

- `"오늘 또는 내일"` grep 결과 **0건**.
- 🔴 **spec 의 *"불변식은 여전히 참이다"* 는 틀렸다** — 근거 문장만 바꾸지 않고 불변식 자체를 정정했다. *"`firstArchivedMonth` 는 과거로 밀리지 않는다"* 는 `challengeDate ≈ 생성일` 일 때만 성립한다. **기권은 마감 전에 `COMPLETED` 를 만든다**(`ChallengeForfeitService.kt:107`). 그래서 먼 날짜 챌린지를 기권해 최소값이 미래 날짜에 잡히면, 그 뒤 이른 날짜 챌린지가 끝날 때 최소값이 **내려간다.** 2지선다 시절에도 폭이 하루라 무시할 수 있었을 뿐이다. 코드 영향은 없다 — 보관함은 2026-08-28 개정 이후 이 값을 null 여부로만 쓴다. KDoc 2곳(`ChallengeRepository`, `ChallengeHistoryPage.firstArchivedMonth`)을 "밀릴 수 있고 미래 월일 수도 있다"로 고쳤다.
- `V6__datetime_kst_convention.sql:71` 의 컬럼 주석 `'… TODAY 선택 시 challenge_date 익일 00:00 KST'` — 적용된 마이그레이션이라 수정할 수 없다. 내용이 틀린 것은 아니고(`TODAY` 는 이제 "날짜" 의 한 경우), 계약이 *마이그레이션 0* 이라 새 마이그레이션도 만들지 않았다. → 미해결 ③.
- `ContractContent.kt:76` 의 `"오늘 자정 / 7/31 24:00"` 은 design.md §4.2 화면 예시 인용이고, 그 논거(24:00 표기)는 그대로 유효하다. 손대지 않았다.

## 계약서 머리말 — 서명한 날 (2026-11-16 pm-lead 승인)

1차 실기동에서 11/16 에 서명한 계약서가 `2027년 2월 16일, 도윤과 수아는 …맹세한다` 로 박제됐다. 원인은 템플릿 머리말이 `challengeDate` 를 쓴 것이다. 고친 방식:
- 머리말 = `challenges.created_at` 의 날짜. 수락 재렌더에도 수락일이 아니라 생성일을 넘긴다.
- 마감 줄 = `challengeDate 24:00`, 변경 없음.
- 오늘 마감이면 출력이 이전과 바이트 단위로 같다. 테스트가 분리 이전 출력 리터럴과 전체 문자열을 비교한다.

**2차 실기동 결과 (수정 후)**: 2027-02-16 마감으로 생성 → 수락 → `contracts.content`:
```
2026년 11월 16일, 도윤과 수아는
아래의 약속을 걸고 맹세한다.
…
· 마감: 2027년 2월 16일 24:00
```
soul-oath 문서에 이 동일성 규칙이 남아 있던 곳은 `soul-oath/backend-report.md` 의 테스트 목록 하나다. 거기에 인라인 정정을 달았고, `soul-oath/change-log.md` 에 2026-11-16 항목을 추가했다. soul-oath `api-contract.md` 는 `content` 를 `"..."` 로만 적고 있어 정정할 규범 문장이 없다.

## DB 마이그레이션

없음. `uq_challenges_active_pair_date` 가 이미 `challenge_date` 기준이다.

## OpenAPI

- SpringDoc (로컬): http://localhost:8080/swagger-ui/index.html · JSON `/v3/api-docs`
- 반영: `CreateChallengeBody.challengeDate`(String, example `2026-11-20`, 범위 description), `ChallengeCreateData.deadline` description 정정, `POST /challenges` `@Operation` description

## 테스트 결과

Docker(colima)로 Testcontainers 를 실제 기동했다. **skip 0.**

| 구분 | 결과 |
|---|---|
| **전체** | **733/733 passed, 0 skipped** (`./gradlew test --rerun-tasks` → `BUILD SUCCESSFUL`) |
| baseline (HEAD `1f439d1`, `git archive` 사본) | 711/711 passed, 0 skipped |
| 회귀 | **0** — 의미가 폐기된 1건(`맹세 날짜와 마감 날짜가 같은 날이다`)을 교체한 것 외 삭제 0, 순증 +22 |

클래스별 증감: `KstDeadlineCalculatorTest` 16→22 · `ChallengeCommandServiceTest` 55→63 · `ChallengeCommandControllerTest` 24→28 · `ChallengeCreateIntegrationTest` 21→23 · `ContractContentTest` 11→13.

> ⚠️ **Testcontainers 실행 조건**: colima 는 기본 소켓 위치가 달라서 환경변수가 없으면 Testcontainers 가 Docker 를 못 찾는다. 그러면 통합 테스트가 **조용히 skip** 된다(env 없이 돌렸을 때 실측: 731 중 52 skip). 다음 env 가 필요하다: `DOCKER_HOST=unix://$HOME/.colima/default/docker.sock TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE=/var/run/docker.sock TESTCONTAINERS_RYUK_DISABLED=true`.

### 수용 기준(서버) 대응

| 수용 기준 | 고정 위치 |
|---|---|
| `challenge_date` = 그 날짜, `deadline` = +1일 00:00 저장 | service `3개월 뒤 날짜로 생성하면…` · integration `3개월 뒤 날짜로 신청…`(실 DB row) |
| 범위 경계 4건(오늘·plusMonths(3) 허용 / 어제·+1일 거부) | calculator `범위 - …` 2건 · service `범위 경계 4건` · integration `범위 밖 과 형식 오류…` |
| 말일 clamp 11/30 → 2/28 허용 · 3/1 거부 | calculator `11월 30일이면…`(+ 윤년 2/29 추가) · service `11월 30일이면…` |
| 형식 오류 3종 → HTTP 200 + 700 | service `형식 오류와 없는 날짜는…`(+`2026-09-31` · `""` · `T` 구분자) · integration(실 Jackson+핸들러, HTTP 200 assert) · controller(배열 값 → `요청 형식이 올바르지 않습니다` 700) |
| 누락 → `마감을 선택해주세요` + 구 앱 본문 → 같은 700 | controller `challengeDate 누락…` · `구 앱 요청…`(service 미호출까지 verify) |
| `DeadlineType` grep | 위 §grep — **예외 3줄**(spec 은 2줄) |
| 계약서 머리말 = 서명일 (추가 지시) | `ContractContentTest` 바이트 동일 + 먼 날짜 · service `먼 날짜 챌린지의 계약서 머리말은…` · 2차 실기동 |
| 중복 새 문구 / 다른 날짜면 생성 | service `3개월 뒤 같은 날짜로 두 번 걸면…` · integration 중복 문구 |
| 계약서 `마감: … 24:00` 3개월 뒤 날짜 | `ContractContentTest` `3개월 뒤 날짜도…` |
| throwaway DB 실기동 | 아래 |

## 실기동 결과 (throwaway DB)

`postgres:16-alpine` 컨테이너(포트 55432) + `app.jar` 를 18080 포트로 기동했다(배치 off). 끝난 뒤 컨테이너와 프로세스 모두 제거.

- Flyway: `Successfully applied 13 migrations … now at version v14`, `ddl-auto=validate` 통과, `Started ChallengeServerApplicationKt in 5.724 seconds`
- 사용자 2명과 ACCEPTED 친구 관계를 SQL 로 시드하고, JWT 는 테스트 secret 으로 직접 서명
- 2026-11-16 기준 왕복 결과:

| 요청 | 응답 |
|---|---|
| 생성 `challengeDate=2027-02-16` (= 오늘+3개월) | `200 PENDING, challengeDate "2027-02-16", deadline "2027-02-17 00:00:00"` |
| 상대 `GET /challenges/received` | 1건 노출 (`challengeDate "2027-02-16"`) |
| 상대 수락 | `IN_PROGRESS`, contracts `is_finalized=t`, verifications 2건 |
| `2027-02-17` (+1일) | HTTP 200 · `700 오늘부터 3개월 안의 날짜를 골라주세요` |
| `2026-02-30` | HTTP 200 · `700 오늘부터 3개월 안의 날짜를 골라주세요` |
| 구 앱 본문 (`deadlineType":"TODAY"` 만) | HTTP 200 · `700 마감을 선택해주세요` |
| 같은 날짜 재신청 | HTTP 200 · `700 이 날짜에 이 친구와 이미 챌린지가 있어요` |

DB 실측: `challenges(1, IN_PROGRESS, 2027-02-16, 2027-02-17 00:00:00, created_at 2026-11-16 09:20:45)`.

## 미해결 이슈

1. ~~계약서 머리말 날짜가 거짓으로 박제된다~~ — ✅ **해소** (pm-lead 승인 → 구현 → 2차 실기동 확인, 위 §계약서 머리말).
2. **기권한 먼 날짜 챌린지가 보관함에서 최대 3개월 안 보인다** — pm-lead 가 spec 리스크에 등재하고 사용자에게 올렸다. 지시에 따라 이번 범위에서 보관함 코드·계약은 건드리지 않았다. 보관함은 `challengeDate` 월 기준이고 상한이 이번 달이라(`ChallengeHistoryService.kt:89`), 11/16 에 2/5 마감 챌린지를 기권하면 그 기록은 2월까지 어디에도 안 나온다. 이번 범위에서는 변경하지 않았다.
3. `V6` 컬럼 주석의 `TODAY 선택 시` 표현이 낡았다. 바꾸려면 `COMMENT ON` 마이그레이션이 하나 필요하다(계약상 마이그레이션 0 이라 보류).
4. spec grep 기준의 예외를 2줄에서 3줄로 늘려야 한다(위 §grep).
5. ~~계약 상태 negotiating~~ — ✅ `confirmed`. challenge-create 계약 §DeadlineType · §1 Request Body 예시(해당 JSON 줄 바로 앞 주석 포함)·표 · 에러 표 중복 문구에 인라인 폐기 표시를 달고 협의 이력에 기록했다.
6. 모바일 참고(수용됨): 기기 시계가 서버보다 늦은 기기는 "오늘" 을 재계산해도 같은 700 이 반복될 수 있다. 서버 시각을 받지 않으면 해결할 수 없다. 계약 협의 이력에 기록.

---

## 후속: 보관함 귀속 월 (2026-11-16, 사용자 결정 · pm-lead 배정)

- **레포 상태**: 앞 절의 작업은 사용자가 `ef48335 feat: 챌린지 기간을 최대 3개월까지 선택할 수 있도록 수정` 으로 커밋했다(착수 시 `git status` 실측, working tree clean). 이 후속은 그 위에서 🔴 **미커밋**이다.
- **해결 대상**: 앞 절 미해결 ② — 기권한 먼 날짜 챌린지가 아직 오지 않은 `challenge_date` 월에 갇혀 보관함에서 최대 3개월 동안 보이지 않던 문제.

### 규칙

**귀속 날짜 = `LEAST(challenge_date, completed_at 의 날짜)`** — 범위 필터, 정렬 1차 키, MIN 세 곳이 **같은 식**을 쓴다. 2차 키 `id DESC` 는 유지.

| 경우 | 귀속 | 이전과 비교 |
|---|---|---|
| 정상 판정 | `challenge_date` | 같다 |
| 월말 (10/31 → 11/1 00:05 판정) | 10월 | 같다 |
| 판정 지연 (11/4 판정) | 10월 | 같다 |
| 기권 (12/5 마감을 11/20 에 기권) | **11월** | 바뀜 (이전: 12월) |

JPQL 은 `LEAST(c.challengeDate, CAST(c.completedAt AS LocalDate))` 로 쓰고, Hibernate 6 이 `least(ce1_0.challenge_date, cast(ce1_0.completed_at as date))` 로 렌더한다(실기동 SQL 로그 실측).

### 변경 파일 (challenge-server, 미커밋)

| 파일 | 변경 |
|---|---|
| `infra/jpa/.../challenge/ChallengeJpaRepository.kt` | `findCompletedHistoryByUserInMonth` 의 범위·정렬을 귀속 식으로 변경. `findEarliestCompletedChallengeDate` → **`findEarliestArchivedDate`** 로 개명하고 `MIN(귀속 식)` 으로 변경. KDoc 재작성(규칙, `completed_at` 단독 기각 이력, 인덱스 판단) |
| `infra/repositoryimpl/.../ChallengeRepositoryImpl.kt` | 개명 반영 |
| `domain/repository/.../ChallengeRepository.kt` | 두 메서드 KDoc — 귀속 날짜 규칙, MIN 이 오늘을 넘지 않음, 드물게 내려감 |
| `service/.../ChallengeHistoryService.kt` | 쿼리 목록 KDoc. `firstArchivedMonth` 를 다시 정정(**미래 월 불가**, 드물게 내려감). `ChallengeHistoryView.challengeDate` 를 *"범위·정렬 키가 아니다"* 로 고치고 기권 카드 마감일 표시가 수용된 동작임을 기재 |
| `controller/.../ChallengeHistoryController.kt` | `@Operation` description 과 클래스 KDoc 의 정렬 축 |
| `controller/.../dto/ChallengeHistoryResponse.kt` | `@Schema` 3곳(`firstArchivedMonth`, `histories`, 클래스) + `challengeDate` KDoc |
| test `app/.../integration/ChallengeHistoryQueryIntegrationTest.kt` | **신규 7건** — Testcontainers Postgres 에서 domain `ChallengeRepository` 를 직접 호출 |
| test `service/.../ChallengeHistoryServiceTest.kt` | fake 를 같은 규칙(`minOf(challengeDate, completedAt 의 날짜)`)으로 변경 + KDoc |
| test fakes 6개 (`ActiveChallengeServiceTest`, `ChallengeCommandServiceTest`, `JudgementFakes`, `NotificationQueryServiceTest`, `WithdrawalServiceTest`, `VerificationServiceTest`) | 개명만 반영 |

코드 grep 결과: `challenge_date DESC` · `challengeDate DESC` · `범위 키이자` · `MIN(challenge_date)` · `과거로 밀리지 않` · `가장 오래된 \`COMPLETED\`` 의 잔여는 **0건**이다. `미래 월이` 1건은 *"개정 전에는 …미래 월이 됐다"* 라는 이력 문장이다.

### 테스트 — 두 축을 갈라놓는 시드 + 뮤테이션

시드는 모두 `challenge_date` 와 `completed_at` 이 **다른 달**에 놓이게 만들었다. 같은 달이면 식을 어느 한쪽으로 되돌려도 결과가 같아서 아무것도 증명하지 못한다.

| # | 테스트 | 시드 |
|---|---|---|
| a | 기권 → 이번 달 목록에 있고 다음 달엔 없다 | cd 12/5 · ca 11/20 |
| b | 월말 정상 → 말일의 달 | cd 10/31 · ca 11/1 00:05 |
| b' | 판정 지연 → 말일의 달 | cd 10/31 · ca 11/4 |
| c | 정렬: 기권 2건과 정상 2건이 섞이고, 귀속 날짜가 같은 건은 id DESC | 귀속 11/25 · 11/20 · 11/10 · 11/10 (기권 건의 cd 는 12/5, 1/15) |
| d | MIN — 기권 건이면 기권한 날 | cd 2/5 · ca 11/16 |
| e | MIN — 월말 정상 건이면 말일 | cd 10/31 · ca 11/1 |
| f | MIN — COMPLETED 가 없으면 null | IN_PROGRESS 만 |

**뮤테이션 5종 — 모두 검출됐고, 원복 후 통과:**

| 뮤테이션 | 깨진 테스트 |
|---|---|
| 범위·정렬을 `challenge_date` 단독으로 | a, c |
| 범위·정렬을 `completed_at` 단독으로 | b, b', c |
| 범위는 그대로, 정렬만 `challenge_date` | c |
| MIN 을 `challenge_date` 로 | d |
| MIN 을 `completed_at` 으로 | e |

**전체**: **740/740 passed, 0 skipped** (`--rerun-tasks`, colima env, `BUILD SUCCESSFUL`). baseline 은 HEAD `ef48335` 의 733/733 이다. 회귀 0, 신규 +7.

### 인덱스 — EXPLAIN ANALYZE 실측 (throwaway pg16, challenges 100,001건, 사용자 1명당 COMPLETED 약 100건)

| 쿼리 | 계획 | 실행 |
|---|---|---|
| 기존 월 조회 (`challenge_date` 범위) | BitmapOr(`idx_challenges_challenger_status`, `idx_challenges_opponent_status`) → Bitmap Heap Scan → **Filter** `challenge_date` 범위 (84행 제거) → Sort | 1.846 ms |
| 새 월 조회 (`LEAST` 범위) | **같은 계획**. Filter 만 `LEAST(…)` 범위 (84행 제거) | 1.879 ms |
| 기존 MIN / 새 MIN | 같은 BitmapOr 계획 | 0.688 ms / 1.672 ms |

**판단: 식 인덱스를 추가하지 않는다. 마이그레이션 0.** 날짜 범위는 처음부터 인덱스 조건이 아니라 사용자 인덱스 뒤의 Filter 였다(`challenge_date` 인덱스는 원래 없다). 그래서 식으로 바꿔도 잃는 인덱스가 없다. 스캔 범위는 한 사용자의 COMPLETED 건수이고, 하루 한 판 상한이면 한 사람당 연 수백 건 규모다.

### 실기동 (throwaway pg16 + app.jar, 2026-11-16)

| 순서 | 결과 |
|---|---|
| 기권 전 `GET /challenges/history` | `firstArchivedMonth: null, histories: []` |
| `challengeDate=2027-02-16` 으로 생성 → 수락 → 챌린저 기권 | `COMPLETED, OPPONENT_WIN, completedAt 2026-11-16 13:52:34` |
| 챌린저 `GET /challenges/history` (이번 달) | `month 2026-11, firstArchivedMonth 2026-11`, 카드 1건 (`challengeDate 2027-02-16`, `myResult LOSE`) |
| 상대 `GET /challenges/history` | 같은 카드, `myResult WIN` |
| `?month=2027-02` | `700 아직 오지 않은 달이에요` (상한 규칙 그대로) |

개정 전 규칙이었다면 이 카드는 2027-02 에만 귀속되고, 그 달은 위처럼 열 수 없다.

### 계약 문서

- `docs/features/mypage/api-contract.md` §1 — 인라인 개정 6곳(상태 줄, §1 머리 블록, `firstArchivedMonth`·`histories` 필드 행, *"과거로 밀리지 않는다"*, *"`challengeDate` 는 항상 오늘 이하"*, 월 경계·정렬 키 행). `가입월` 절의 `{오늘, 내일}` 은 당시 사실로 표시했다. 협의 이력에 v5 행을 추가했다.
- `docs/features/mypage/change-log.md` — 2026-11-16 항목 추가(confirmed 이후 변경).
- `docs/features/notification-list/api-contract.md` — `firstArchivedMonth` 언급은 1곳이고, *"절대값을 택한 선례"* 라는 shape 논거라 귀속 규칙과 무관하다. **수정하지 않았다.**

### 기록 사항

- 기권 카드는 기권한 달 목록에 **마감일**을 단 채 나온다(예: 11월 목록의 카드에 `ChallengeCardHeader` 가 `2월 16일` 표시). pm 지시대로 수용하고 카드 표기는 바꾸지 않았다.
- `firstArchivedMonth` 는 **이번 달을 넘지 않는다.** 앞 절에서 *"미래 월 가능"* 으로 정정했던 서술은 이 개정으로 다시 거짓이 되어 재정정했다. 다만 *"내려가지 않는다"* 도 단정하지 않았다. 기권이 최소값을 만든 직후 판정 배치 전이던 더 이른 날짜의 챌린지가 확정되면 내려간다. 평소에는 자정~00:05 사이 몇 분이고, 서버가 멈추면 그만큼 길어진다.
- 미해결 없음.
