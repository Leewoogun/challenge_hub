# API Contract — 챌린지 마감 날짜 선택 (challenge-deadline-date)

- **feature-id**: challenge-deadline-date
- **상태**: confirmed (2026-11-16 — backend-dev 확정 · ddl-mobile 동의)
- **최종 수정**: 2026-11-16 by backend-dev (v3 confirmed — 형식 오류 경로 B, 에러 문구 확정)
- **상위 spec**: [spec.md](./spec.md)
- **개정 대상**: [challenge-create §1](../challenge-create/api-contract.md) `POST /api/v1/challenges` 의 **요청 바디만.** 응답 shape 변경 없음. 이 계약이 `confirmed` 되면 challenge-create 계약 §1 요청 표·§DeadlineType 에 **인라인 폐기 표시 + 이 문서 링크**를 단다(메모리 *"폐기 표시는 명령문 바로 앞줄에"*).

## 엔드포인트 요약

| Method | Path | 설명 | 인증 |
|--------|------|------|------|
| POST | `/api/v1/challenges` | 챌린지 신청 — 🔴 **`deadlineType` 삭제, `challengeDate` 필수** | Bearer JWT |

공통 규약(BaseResponse · 항상 HTTP 200 · `message` 는 그대로 UI 문장 · 모바일은 생성 실패를 `code` 로 분기하지 않음)은 challenge-create 계약 §공통을 그대로 따른다.

> 🔴 **breaking change 다 — 구버전 호환을 두지 않는다** (2026-11-16 사용자 결정, spec D5). 프로젝트 규약상 breaking 은 `/api/v2` 가 원칙이지만, 사용자가 친구들 한정 배포라 **같은 경로에서 교체**하기로 했다. 서버 배포 후 구 빌드는 **생성만** `마감을 선택해주세요` 로 실패한다.

---

## POST `/api/v1/challenges`

### 설명
친구에게 챌린지를 신청한다. 마감을 **날짜**로 받는다 — 그 날짜가 끝나는 순간(익일 00:00 KST)이 마감이다.

### 인증
- 방식: `Bearer JWT`. 인증 주체가 `challenger`.

### Request Body (JSON)

```json
{
  "opponentId": 42,
  "myMission": "이번 주 책 한 권 읽기",
  "betContent": "커피 사기",
  "challengeDate": "2026-11-20",
  "signature": "{\"v\":1,\"g\":1000,\"s\":[[123,456,130,460]]}"
}
```

> 🔴 **폐기 (2026-11-18, group-challenge — 하위 호환 없음)**: 요청의 `opponentId`(단일) → **`opponentIds: Long[]`**(1~4) + `rejectRule`. `challengeDate` 규칙은 그대로다. 현행 정본은 [group-challenge 계약 §1](../group-challenge/api-contract.md). 아래는 이력이다.

| 이름 | 타입 | 필수 | 검증 |
|------|------|-----|------|
| `opponentId` | Long | ✓ | 변경 없음 |
| `myMission` | String | ✓ | 변경 없음 (trim 후 1~100자) |
| `betContent` | String | ✓ | 변경 없음 (trim 후 1~100자) |
| `signature` | String | ✓ | 변경 없음 (soul-oath 계약) |
| **`challengeDate`** | String `yyyy-MM-dd` | ✓ | **신규.** KST 날짜. `서버 KST 오늘 ≤ challengeDate ≤ 오늘.plusMonths(3)` (양끝 포함). 서버는 **문자열로 받아 직접 파싱**한다(§백엔드측 주의사항 ①) — 형식 오류도 범위 밖과 같은 700 문구 |
| ~~`deadlineType`~~ | — | — | 🔴 **삭제.** 보내도 무시된다(Jackson 미지 필드 무시) — 그러면 `challengeDate` 누락으로 700 |

**서버 환산** (계산식 변경 없음, 입력만 날짜로):
- `challenges.challenge_date` = `challengeDate`
- `challenges.deadline` = `KstDeadlineCalculator.endOfDay(challengeDate)` = **`challengeDate + 1일 00:00:00`**

> 예: KST 2026-11-16 14:00 에 `"challengeDate": "2026-11-20"` → `challengeDate` = `2026-11-20`, `deadline` = `2026-11-21 00:00:00`.

**범위 예** (`now` = KST 2026-11-30 10:00):

| 입력 | 결과 |
|---|---|
| `2026-11-29` | 700 (과거) |
| `2026-11-30` | ✅ (오늘) |
| `2027-02-28` | ✅ (`plusMonths(3)` 이 말일로 clamp) |
| `2027-03-01` | 700 (범위 밖) |

> **클라이언트는 여전히 timestamp 를 보내지 않는다.** 날짜만 보내고 마감 순간은 서버가 만든다 — challenge-create 의 *"마감 기준 서버 일원화"* 원칙 유지.

### 성공 Response (HTTP 200)

**변경 없음** — challenge-create 계약 §1 그대로.

```json
{
  "error": false,
  "code": 200,
  "message": "",
  "data": {
    "challengeId": 7,
    "status": "PENDING",
    "challengeDate": "2026-11-20",
    "deadline": "2026-11-21 00:00:00"
  }
}
```

### 에러 Response (HTTP 200, body의 code로 구분)

기존 표(challenge-create §1)에 대해 **추가 1 · 문구 변경 1 · 의미 변경 1**. `message` 는 **확정**이다(v3, backend-dev) — 서버 상수와 글자 그대로 같고 슬라이스 테스트가 응답 JSON 으로 고정한다.

| code | 상황 | message (확정) | 비고 |
|------|------|-----------|---|
| 700 | `challengeDate` 누락 | `마감을 선택해주세요` | 기존 문구 재사용. 🔴 **구 앱 요청이 이 경로로 떨어진다** |
| 700 | `challengeDate` 가 과거 / 범위 밖 / 형식 오류(`"2026/11/20"`, `"2026-11-20 00:00:00"`, `""` — 배열·객체 JSON 값은 제외, 아래) / 존재하지 않는 날짜(`2026-02-30`) | `오늘부터 3개월 안의 날짜를 골라주세요` | **신규.** 한 문구로 묶는다 — 모바일이 분기하지 않고, 자정 경계로 *방금 고른 "오늘"* 이 과거가 된 경우에도 읽히는 문장이어야 한다 |
| 🔴 | **⬇ 다음 행 폐기 (2026-11-17, 결정 G12)** — 중복 제한이 사라져 이 문구는 더 나가지 않는다. 정본: [group-challenge-schema 계약 §1](../group-challenge-schema/api-contract.md) | | |
| 700 | 중복 — **내가** 건 챌린지가 같은 날짜에 이미 있음 | `이 날짜에 이 친구와 이미 챌린지가 있어요` | **문구 변경** (구: `오늘은 이 친구와 이미 챌린지가 있어요`) |
| 700 | 그 외 | 기존 표 그대로 | |

> ✅ 형식 오류 경로는 **B 로 확정**(백엔드측 주의사항 ①). 어느 경로로도 **HTTP 400 은 나가지 않는다.**
>
> 참고: `challengeDate` 에 **JSON 문자열이 아닌 값**을 보내면 — 숫자(`20261120`)는 Jackson 이 문자열로 강제 변환해 위 신규 문구로, 배열·객체(`[2026,11,20]`, `{}`)는 바인딩 실패 → 기존 `handleNotReadable` 700 `요청 형식이 올바르지 않습니다` 로 나간다. 둘 다 HTTP 200. 모바일은 항상 문자열을 보내므로 정상 경로가 아니다 — 문구 분기를 기대하지 마라.

### 모바일측 주의사항
- `challengeDate` 는 `LocalDate.toString()` 결과(`yyyy-MM-dd`)를 **String** 으로 싣는다. 시각·`T`·offset 을 붙이지 않는다(ADR-0010).
- `deadlineType` 은 Domain(`DeadlineType`)·Remote DTO·Mapper·테스트에서 **전부 삭제**한다.
- 범위(오늘 ~ +3개월)는 캘린더 `boundary` 로 막지만 **기준 "오늘" 은 기기 시계**다. 서버와 어긋날 수 있으므로 서버 700 을 정상 경로로 취급한다(spec 수용 기준: 실패 시 "오늘" 재계산).
- 응답 `deadline` 은 표시 전용 — 변경 없음.

### 백엔드측 주의사항
1. **형식 오류의 경로 — 🔴 B 확정 (2026-11-16 backend-dev).** `CreateChallengeBody.challengeDate: String?` 으로 받아 **service 가 `LocalDate.parse`(ISO_LOCAL_DATE, ResolverStyle STRICT)** 로 파싱한다. 형식 오류·존재하지 않는 날짜·범위 밖이 전부 `오늘부터 3개월 안의 날짜를 골라주세요` 한 문구로 나간다.
   - **A 를 기각한 결정적 근거 — A 는 `2026-02-30` 을 거부하지 않는다.** `@JsonFormat(pattern = WIRE_DATE)` 는 Jackson 이 `DateTimeFormatter.ofPattern("yyyy-MM-dd")` 를 쓰는데, 이 포매터의 기본 ResolverStyle 은 **SMART** 라 말일 초과를 **조용히 말일로 clamp** 한다. 실측 2건: ① jshell(JDK 17) `LocalDate.parse("2026-02-30", ofPattern("yyyy-MM-dd"))` → `2026-02-28`, `LocalDate.parse("2026-02-30")` → `DateTimeParseException`. ② **Jackson 경유도 동일** — 프로젝트 `@JsonTest` ObjectMapper 로 `@JsonFormat(pattern="yyyy-MM-dd") LocalDate` 에 `"2026-02-30"` 역직렬화 → 예외 없이 `2026-02-28`(일회성 probe, 커밋 대상 아님). 즉 A 는 *"없는 날짜를 골랐는데 다른 날짜로 챌린지가 걸리는"* 경로를 연다 — 문구가 하나 다른 정도의 문제가 아니다.
   - 부차 근거: 문구가 하나로 통일되고(모바일은 code·문구로 분기하지 않는다), `signature` 의 *"문자열로 받아 검증은 우리가"* 선례와 같은 방향.
   - 응답 JSON 을 assert 하는 슬라이스 테스트(`ChallengeCommandControllerTest`)와 service 단위 테스트(STRICT 파싱이 실제로 `2026-02-30` 을 거부함)로 고정한다.
2. 범위 판정의 `now` 는 **`nowKst()` 한 번 읽은 값**을 환산·~~중복 검사~~(2026-11-17 G12 로 삭제)·`createdAt` 이 함께 쓴다(현행 `create` 구조 유지). 숨은 `now()` 를 추가하지 않는다.
3. 🔴 **⬇ 이 항목 폐기 (2026-11-17, 결정 G12)** — 중복 판정과 `uq_challenges_active_pair_date` 는 V15 에서 **삭제됐다.** 정본: [group-challenge-schema 계약 §1](../group-challenge-schema/api-contract.md)
   🔴 **중복 판정·unique index 는 손대지 않는다** — `uq_challenges_active_pair_date` 가 이미 `challenge_date` 기준이다. 마이그레이션 0.
4. 응답 `ChallengeCreateData.deadline` 의 `@Schema` description *"TODAY 선택 시 challengeDate 익일 00:00"* → *"challengeDate 익일 00:00"* 으로 정정.
5. `GlobalExceptionHandler.kt:67` · `GlobalExceptionHandlerTest.kt:39` 의 `{"deadlineType":"YESTERDAY"} → HTTP 500` 은 **2026-07-31 실측 이력**이다(테스트 입력 아님). 남겨 둔다.

---

## 협의 이력
| 일시 | 작성자 | 변경 |
|------|-------|------|
| 2026-11-16 | pm-lead | 초안 v1. 사용자 협의 결정 D1~D7(spec §확정된 결정) 반영. 수락 기한(`acceptDeadline`) 제안은 사용자 결정으로 철회 — 이 계약에 없음 |
| 2026-11-16 | pm-lead | 초안 v2. 🔴 **하위 호환 제거** — v1 은 `deadlineType` 을 deprecated 로 계속 받고 `challengeDate` 를 우선하는 △ 판정표를 두었으나, 사용자 결정(*"친구들끼리만 쓰는 앱이니까 구 버전 대응 굳이 하지 말고 깔끔하게 제거"*)으로 `deadlineType` 삭제 · `challengeDate` 필수로 교체. 기각된 v1 안의 근거(배포 빌드가 `deadlineType` 을 보낸다)는 사실이지만, 영향이 *생성 실패* 하나이고 대상이 친구 몇 명이라 호환 계층의 유지 비용이 더 크다고 판단 |
| 2026-11-16 | backend-dev | **v3 — `negotiating` 전환.** ① 형식 오류 경로 **B 확정**: A(`@JsonFormat` 패턴)는 SMART resolver 가 `2026-02-30` → `2026-02-28` 로 조용히 바꿔 수용 기준(*존재하지 않는 날짜 700*)을 깬다(jshell 실측). ② 에러 문구 3건 초안 → **확정**(글자 변경 없음). ③ 형식 오류 예시에 `""` 추가, 문자열 아닌 JSON 값은 기존 `요청 형식이 올바르지 않습니다` 경로라는 점 명시(문서 누락 보완 — 계약 내용 변경 아님) |
| 2026-11-16 | backend-dev | 🔴 **`confirmed`.** ddl-mobile 동의 회신(v3 본문 파일 실측 — 요청 `challengeDate` String 단일 / `deadlineType` 삭제 / 700 문구 3건 / 응답 불변). 모바일 의견: 범위 판정 `오늘 ≤ d ≤ 오늘.plusMonths(3)` 양끝 포함 고정 요청 → 서버 경계 4건 + clamp 테스트로 고정됨(backend-report). 기기 시계가 서버보다 늦은 기기는 재계산해도 같은 700 이 반복될 수 있음 — 서버 시각을 받지 않는 한 앱에서 해소 불가, 이번 범위에서 수용(모바일 판단, pm 참고). 이 시점 이후 변경은 `change-log.md` 에 기록 |
| 2026-11-17 | backend-dev (gcs-backend) | 🔴 에러 표 중복 행 · 백엔드측 주의사항 3 **바로 앞줄에 인라인 폐기 표시** — [group-challenge-schema 계약 §1](../group-challenge-schema/api-contract.md) confirmed 반영(결정 G12). 본문 삭제 없음. change-log.md 기록 |
