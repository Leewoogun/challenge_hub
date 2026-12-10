# API Contract — 포인트 배팅

- **feature-id**: point-bet
- **상태**: confirmed
- **최종 수정**: 2026-12-10 by backend-dev — P15 정산 문장 · P19 정수 검증 · P20(group-challenge G29) 반영
- **규칙 정본**: [spec.md](./spec.md) P1~P14 · 기반 계약: [group-challenge](../group-challenge/api-contract.md)

> **P1~P14(규칙)는 사용자 확정이라 협의 대상이 아니다** — 규칙과 어긋나는 제안은 pm 에 올린다.
> 🟡 표시는 backend 제안으로 **pm/사용자 결정이 필요한 항목**이다(§8).

## 0. 공통

### 0.1 호환 방침 — 하위 호환 없음
group-challenge 와 같다. 옛 필드를 남기지 않고 교체하고, **서버·앱 동시 배포**한다. 한쪽만 나가면 깨지는 것은 §0.6.

### 0.2 내기 표현 — 🔴 모든 엔드포인트에서 이 3필드, 이 이름
| 필드 | 타입 | null | 설명 |
|---|---|---|---|
| `betType` | String | ✗ | `TEXT` \| `POINT` |
| `betContent` | String | ✓ | `TEXT` 면 non-null(1~100자, 기존 규칙). `POINT` 면 **null** |
| `betPoint` | Long | ✓ | `POINT` 면 non-null(1 이상, 1인당 건 금액). `TEXT` 면 null |

- 🔴 지금 `bet` 이라는 이름을 쓰는 엔드포인트(`/active` · `/waiting` · `/history` · `/friends/{id}/record` · `/friends/{id}/challenges`)도 **`bet` 을 삭제하고 이 3필드로** 바꾼다. 이름이 `betContent` 하나로 통일된다(mobile 제안 A).
- 포인트 표시 문자열(`10,000 포인트`)은 앱이 만든다. 계약서 본문의 내기 행만 서버가 렌더한다(§3.3).

### 0.3 🔴 서버가 확정해 내리는 값 — 앱에 규칙 사본을 만들지 않는다
| 값 | 규칙 | 앱이 하지 말 것 |
|---|---|---|
| 참가자별 지급액 `payout` / `myPayout` | P8·P9 | `betPoint × N ÷ 승자 수` 계산, 나머지 수령자 추측 |
| 판돈 `pot` | `SIGNED` 수 × `betPoint` | 참가자 수로 곱하기 |
| 잔액 `points` | 원장 합계 | 화면 간 잔액을 로컬에서 더하고 빼기 — 변동 후엔 다시 조회(§1) |

### 0.4 null 의미 — 앱 매퍼가 이대로 분기한다 (mobile 제안 D 확정)
| 값 | null ⇔ | non-null 일 때 |
|---|---|---|
| `betContent` | `betType == POINT` | `TEXT` |
| `betPoint` | `betType == TEXT` | `POINT`, 1 이상 |
| `pot` (상세) | `betType == TEXT` | `POINT` 면 항상(0 포함 — 서명자 0명은 존재하지 않으므로 실제로는 1 이상) |
| `participants[].payout` (상세) | `TEXT` · 정산 전 · `response != SIGNED` | 🔴 정산된 판의 `SIGNED` 참가자 **전원 non-null**, 받은 게 없으면 **0**. 전원 소멸 판도 전원 0 |
| `myPayout` (`/active` · `/history`) | `TEXT` · 정산 전 | 정산 후 non-null(0 포함). `/history` 는 항상 정산 후라 `POINT` 면 non-null |

- 🔴 **진행 중 그룹의 기권자 `payout` 은 종료 전까지 null 이다.** 기권 즉시 확정되는 것은 `outcome`(`LOSE`)뿐이고, 포인트는 챌린지 종료 때 한 번 정산한다(P12). 종료 후 기권자는 항상 0(P10).
- 서버는 `betType`/`betContent`/`betPoint` 조합이 어긋난 행을 만들지 않는다 — DB `CHECK` 로 막는다(§9). 앱의 "어긋난 항목 제외/상세 에러" 처리는 방어선으로만 둔다.

### 0.5 숫자 타입 (mobile 제안 G 확정 · P19)
`betPoint` · `pot` · `payout` · `myPayout` · `points` 는 전부 **JSON number**(문자열 아님), 정수. 앱은 `Long` 으로 받는다. 🔴 **요청의 `betPoint` 도 정수 JSON number 만 받는다(P19)** — `1.5`·`10000.0`·`"10000"`(문자열)·`true`·Long 범위 밖은 700 으로 거부하고 조용히 변환하지 않는다(§2). 서버 범위: 잔액 최대 = 전체 사용자 지급 총액이라 `Long` 을 넘지 않는다.

### 0.6 🔴 한쪽만 배포되면 깨지는 것
| 서버만 새 것 | 앱만 새 것 |
|---|---|
| 옛 앱 DTO 는 `betContent`/`bet` 을 non-null(기본값 `""`)로 선언했고 `coerceInputValues` 가 꺼져 있다(앱 `KtorfitModule.provideJson` 실측). **`POINT` 항목이 하나라도 섞이면 명시적 null 때문에 그 응답 전체가 파싱 실패**한다 — 홈·보관함·받은 도전장·시작 대기·친구 전적 목록 전체가 빈 화면/에러 | 새 앱이 옛 서버의 `bet` 을 모른다 → `betType` 없음 → 매퍼가 항목 제외/에러. 텍스트 내기 판까지 전부 |
| `/active` · `/waiting` · `/history` · 친구 전적의 `bet` 삭제 → 옛 앱은 기본값 `""` 로 **내기 칸이 빈 카드**(POINT 가 없어도) | — |
| 옛 앱 생성 요청엔 `betType` 이 없다 → **700 `내기 종류를 선택해주세요`** — 챌린지를 못 건다 | 새 앱의 `betType`/`betPoint` 를 옛 서버가 무시 → `POINT` 생성이 `betContent` null 로 700 |
| `/users/me` 의 `points` 추가 — 필드 추가라 옛 앱 무관 | 옛 서버엔 `points` 없음 → 새 앱 잔액 표시 실패 |
| 🆕 (P20/G29) 상세·받은 도전장·시작 대기의 `rejectRule` **삭제** → 옛 앱 DTO 가 필수로 선언했다면 파싱 실패, 기본값이면 `CANCEL_ALL` 로 읽혀 **없는 거절 확인 다이얼로그**를 띄운다 | 새 앱이 `rejectRule` 을 안 보낸다 → 옛 서버는 기본 `CANCEL_ALL` 로 저장 → 그룹에서 한 명 거절로 **판 전체가 파기**된다(새 앱은 그 규칙을 설명하지 않는다) |
| 🆕 (P20/G29) 옛 앱이 생성에 `rejectRule` 을 보내도 새 서버는 **무시**(에러 아님) — `CANCEL_ALL` 을 골라도 남은 사람끼리 진행된다 | 옛 서버 상세엔 `settlementSentence` 없음 → 새 앱은 정산 행을 그리지 않을 뿐(nullable) |
| 🆕 (P15) 상세 `settlementSentence` 추가 — 필드 추가라 옛 앱 무관 | — |

---

## 엔드포인트 요약

| # | Method | Path | 변경 | 인증 |
|---|---|---|---|---|
| 1 | GET | `/api/v1/users/me` | `points` 추가 | JWT |
| 2 | POST | `/api/v1/challenges` | `betType` · `betPoint` 추가, `betContent` 조건부, 신청자 차감 | JWT |
| 3 | GET | `/api/v1/challenges/{id}` | §0.2 3필드 + `pot` + `participants[].payout`, 계약서 내기 행 | JWT |
| 4 | POST | `/api/v1/challenges/{id}/accept` | 수락자 차감 + 잔액 부족 705 | JWT |
| 5 | POST/DELETE | `/reject` · `/start` · DELETE `/{id}` · 만료 배치 · 탈퇴 | 환불(P13) — shape 무변경 | JWT |
| 6 | POST | `/api/v1/challenges/{id}/forfeit` | 남은 사람 1명이면 즉시 정산(P12) — shape 무변경 | JWT |
| 7 | GET | `/challenges/received` · `/waiting` · `/active` · `/history` | §0.2 3필드 (`bet` 삭제), `/active` · `/history` 에 `myPayout` | JWT |
| 8 | GET | `/friends/{id}/record` · `/friends/{id}/challenges` | §0.2 3필드 (`bet` 삭제). 지급액 없음 | JWT |
| — | 배치 | 자정 판정 | 판정 트랜잭션에서 정산 | — |

---

## 1. GET `/api/v1/users/me`
기존 응답 `data` 에 추가:
| 필드 | 타입 | null | 설명 |
|---|---|---|---|
| `points` | Long | ✗ | 현재 잔액. 묶인 포인트는 이미 빠져 있다 |

### 앱의 재조회 시점 (mobile 제안 E 확정)
- 생성 화면·맹세 화면 **진입 시**.
- 생성 · 수락 · 신청 취소(DELETE) · 기권 요청 **뒤 — 성공과 실패 모두**. 실패 때도 조회하는 이유: 잔액 부족 에러는 다른 기기에서 잔액이 바뀌었다는 뜻이라 화면 잔액이 낡았다.
- 잔액 부족 전용 에러 코드는 두지 않는다. 앱은 서버 `message` 를 그대로 띄운다. 문구는 생성·수락 모두 **`포인트가 부족해요`** 로 같다(§2·§4).

## 2. POST `/api/v1/challenges`

### Request Body
```json
{
  "opponentIds": [42, 43],
  "myMission": "오늘 운동 1시간 하기",
  "betType": "POINT",
  "betContent": null,
  "betPoint": 10000,
  "challengeDate": "2026-12-05",
  "signature": "{\"v\":1,\"g\":1000,\"s\":[[123,456,130,460]]}"
}
```
| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `betType` | String | ✓ | `TEXT` \| `POINT` |
| `betContent` | String | 조건부 | `TEXT` 면 필수(trim 후 1~100자, 기존 검증). `POINT` 면 null 이어야 한다 |
| `betPoint` | Long | 조건부 | `POINT` 면 필수, 1 이상. `TEXT` 면 null 이어야 한다 |
| 나머지 | — | — | group-challenge §1 그대로 — 단 `rejectRule` 은 P20/G29 로 삭제(보내면 무시) |

- 🔴 **키 누락과 명시적 `null` 은 같다**(mobile 제안 F). 앱은 `encodeDefaults=true` 라 `TEXT` 면 `"betPoint": null`, `POINT` 면 `"betContent": null` 을 키째 보낸다.
- `POINT` 에서 `betContent` 가 빈 문자열 `""` 이면 null 로 보지 않고 조합 불일치(700)다 — 앱은 null 을 보낸다.

### 성공 Response — 무변경
`{ challengeId, status: "PENDING", challengeDate, deadline }`

### 효과
- `POINT` 면 같은 트랜잭션에서 **신청자 잔액 차감 + 원장 `BET_LOCK`**(P6 — 신청 = 신청자 서명). 실패하면 챌린지·계약서·알림 모두 생기지 않고 잔액도 그대로다.

### 에러 (HTTP 200) — group-challenge §1 표에 끼워 넣는다, 검사 순서대로
| code | 상황 | message |
|---|---|---|
| 700 | 🆕 (P19) `betPoint` 가 정수 JSON number 가 아님(`1.5`·`10000.0`·`"10000"`·`true`·Long 범위 밖) — **본문 형식 검사라 아래 모든 검사보다 먼저**(다른 본문 형식 오류와 같은 단계) | `걸 포인트는 정수로 입력해주세요` |
| 700 | `opponentIds` 없음·빈 배열 / 5개 이상 / 중복 / 나 자신 포함 | 기존 그대로 |
| ~~700~~ | ~~`rejectRule` 이 두 값 밖~~ — P20/G29 로 삭제(받는 필드가 없다) | ~~기존 그대로~~ |
| 700 | 🆕 `betType` 없음·두 값 밖 | `내기 종류를 선택해주세요` |
| 700 | 🆕 `betType` 과 필드 조합 불일치(`TEXT` 인데 `betPoint` 있음, `POINT` 인데 `betContent` 있음) | `내기 내용을 다시 확인해주세요` |
| 700 | 미션 길이 / `TEXT` 의 내기 길이 | 기존 그대로 |
| 700 | 🆕 `POINT` 인데 `betPoint` 없음·1 미만 | `걸 포인트를 1 이상 입력해주세요` |
| 700 | 서명 / 날짜 | 기존 그대로 |
| 700 | 없는·비활성 사용자 / 친구 아님 | 기존 그대로 |
| 700 | 🆕 잔액 < `betPoint` | `포인트가 부족해요` |

- 잔액 검사가 마지막인 이유: 입력·권한 문제로 거부될 요청이 사용자 행을 잠그지 않게 한다. 잔액 검사와 차감은 **한 문장**이다(§9 — 검사 후 차감 사이에 다른 요청이 끼지 못한다).

## 3. GET `/api/v1/challenges/{id}` — 상세
기존 `data` 에서 `betContent` 를 §0.2 3필드로 바꾸고 추가:
| 필드 | 타입 | null | 설명 |
|---|---|---|---|
| `betType` · `betContent` · `betPoint` | §0.2 | | |
| `pot` | Long | ✓ | `POINT` 면 현재 판돈 = `SIGNED` 수 × `betPoint`. 그룹 대기 중엔 서명할수록 커진다. `TEXT` 면 null |
| `participants[].payout` | Long | ✓ | 🔴 정산 후 그 참가자가 받은 포인트. null 의미는 §0.4. 앱은 이 값만 그린다(§0.3) |
| `settlementSentence` | String | ✓ | 🆕 (P15) **계약서 본문에 실린 정산 규칙 문장 — 본문과 같은 서버 함수의 같은 문자열**(G24 방식, group-challenge `ruleSentence` 와 같은 원칙). `POINT` ⟺ non-null, `TEXT` 면 null(계약서 없는 옛 행도 null). 앱은 non-null 일 때만 맹세·상세 계약서 카드의 `거절 시` 행 아래에 `정산` 행으로 그린다(design §3.1 맹세 계약서 카드 · §4.1 상세 계약서 카드) — 본문 파싱·문장 상수 금지 |

### 3.3 계약서 본문 — 내기 행 · 정산 문장
- `TEXT`: 현행 그대로 `· 내기: 치킨 사기` — 🔴 **바이트 동일**(기존 `ContractContentTest` 회귀 유지).
- `POINT`: `· 내기: 10,000 포인트`(1인당 금액, 천 단위 쉼표). 문장은 서버 한 곳(`ContractContent`)에서 렌더한다.
- ✅ **정산 문장 (P15, 2026-12-10 사용자 확정)** — `POINT` 면 본문에 넣는다. 확정 문장:
  > `판돈은 이기거나 비긴 사람이 나눠 갖고, 그런 사람이 없으면 사라진다. 기권하면 건 포인트를 돌려받지 못한다.`
  - 위치: 규칙 문장(G3/G29, 3명 이상일 때만) 바로 다음 줄, 맺음말 `서명한 맹세는 무를 수 없다.` 바로 앞. 규칙 문장이 없는 2명 POINT 는 빈 줄 다음 첫 줄.
  - 초안 대비 수정: `기권하면 돌려받지 못한다` → `기권하면 건 포인트를 돌려받지 못한다` — 무엇을 돌려받지 못하는지 목적어를 밝혔다(앞 문장의 주어가 "판돈" 이라 초안은 "판돈을 못 받는다" 로도 읽힌다). 조사 처리 불필요(고정 문장).
  - 렌더는 서버 한 곳(`ContractContent`) — 상세 `settlementSentence` 와 같은 함수·같은 문자열(§3).
  - `TEXT` 본문은 🔴 **바이트 동일**(문장 없음).
  - POINT 3명 예:
    ```
    · 내기: 10,000 포인트
    · 마감: 2026년 12월 5일 24:00

    거절하거나 시작 전까지 응답하지 않은 사람은 빠지고, 남은 사람끼리 맹세를 지킨다.
    판돈은 이기거나 비긴 사람이 나눠 갖고, 그런 사람이 없으면 사라진다. 기권하면 건 포인트를 돌려받지 못한다.
    서명한 맹세는 무를 수 없다.
    ```

## 4. POST `/api/v1/challenges/{id}/accept`
- Request·Response shape 무변경.
- 효과: `POINT` 면 같은 트랜잭션에서 **수락자 잔액 차감 + 원장 `BET_LOCK`**. 수락이 마지막 응답이라 시작되는 경우도 차감은 같다. 시작 자체는 포인트를 움직이지 않는다.
- 에러(검사 순서): group-challenge §3 표 그대로 → 길이·서명 700 → 🆕 **705 `포인트가 부족해요`**(서명 미기록, 잔액 불변). 생성의 700 과 문구가 같다(§1).
- 동시성: 챌린지 행 잠금(기존 `findByIdForUpdate`) 뒤 사용자 잔액을 조건부 차감한다(§9). 같은 사람이 두 기기에서 서로 다른 챌린지를 동시에 수락해도 잔액이 음수가 되지 않는다.

## 5. 환불 경로 (P13) — shape 무변경
| 경로 | 환불 대상 |
|---|---|
| reject 로 파기(`CANCEL_ALL`) | `SIGNED` 전원 |
| reject 로 `CONTINUE` 에서 `SIGNED < 2` 파기 | `SIGNED` 전원(=신청자) |
| DELETE 신청 취소 | `SIGNED` 전원 |
| 만료 배치(`PENDING` → `EXPIRED`) | `SIGNED` 전원 |
| **탈퇴자가 보낸 `PENDING` 삭제**(기존 탈퇴 처리 — 신청 취소와 같은 동작) | `SIGNED` 전원 — spec P13 목록에 없던 4번째 파기 경로. §10 O1 확정 |
| 거절한 본인 / 지금 시작(G9)으로 빠지는 `WAITING` | 해당 없음 — 서명 안 했으니 묶인 게 없다 |

- 원장 `BET_REFUND`, 금액 = 그 사람의 `BET_LOCK` 금액. 상태 전이(또는 삭제)와 **같은 트랜잭션**.
- ⚠️ 만료는 lazy 다 — 마감(00:00)부터 판정 배치(00:05)까지는 `PENDING` 인 채 묶여 있다가 배치에서 환불된다. 그 사이 상세의 `pot` 은 그대로 보인다.

## 6. 정산 (P8·P9·P12)
- 위치: 챌린지가 `COMPLETED` 로 가는 **유일한 함수**(`ChallengeJudgementService.judge`) 안. 그래서 경로는 자동으로 셋 다 덮인다:
  - 자정 판정 배치
  - 1:1 기권(즉시 `COMPLETED`)
  - 그룹에서 기권으로 **남은 사람이 1명**이 되는 기권(즉시 `COMPLETED` — 남은 1명 `WIN`)
  - 진행 중 그룹에서 남은 사람이 2명 이상인 기권은 정산하지 않는다(`outcome` 만 확정).
- 입력: `SIGNED` 참가자의 판정값 `outcome`(§0.4 문서 순서 = 신청자 → 초대 순), `betPoint`. 🔴 **판정 규칙을 다시 구현하지 않는다** — 정산 함수는 `outcome ∈ {WIN, DRAW}` 인 사람을 받는 사람으로 셀 뿐이다.
- 출력:
  - 받는 사람별 원장 `BET_PAYOUT`(금액 > 0 인 사람만).
  - `SIGNED` 참가자 전원의 `payout` 저장(받는 사람 외 0).
  - 받는 사람이 없으면 원장 없음, 판돈 전체를 챌린지의 `burned_point` 로 기록(소멸 기록 방식 — backend 제안). 받는 사람이 있으면 `burned_point = 0`.
- P9 나머지: `floor(pot ÷ 받는 사람 수)`, 나머지는 받는 사람 중 문서 순서 첫 사람이 전부.
- 🔴 멱등: `judge` 의 기존 가드(`status == IN_PROGRESS` 일 때만)가 1차, 원장 `UNIQUE(challenge_id, user_id, reason)` 가 2차. 배치 재실행·기권 후 배치 실행에서 중복 지급 0.
- 🔴 불변식(테스트 고정): `Σ payout + burned_point = pot`, 사용자별 `points = Σ 원장 amount`.

## 7. 목록 — `/received` · `/waiting` · `/active` · `/history`
- 각 항목의 `betContent`(`/received`) 또는 `bet`(`/waiting` · `/active` · `/history`)를 **삭제하고 §0.2 3필드로**.
- `/active` · `/history` 항목에 `myPayout: Long?` — 내가 받은 포인트. null 의미 §0.4(mobile 제안 C — 홈 결과 카드도 보관함 이동 전에 "받은 포인트" 를 그린다).

## 8. 친구 전적 — `/friends/{id}/record`(`ongoing[]`·`past[]`) · `/friends/{id}/challenges`
- 각 항목의 `bet` 을 **삭제하고 §0.2 3필드로**(mobile 제안 B).
- 지급액은 내리지 않는다 — 친구 전적의 포인트 환산은 spec 비범위.

---

## 9. 서버 내부 (앱 무관 — 구현 합의용)

### 스키마 (V17)
- `users.points BIGINT NOT NULL DEFAULT 0 CHECK (points >= 0)` — 기존 행 중 **탈퇴(`DELETED`)가 아닌 사용자**는 1,000,000 + 원장 `MIGRATION_GRANT`. 탈퇴 계정은 0, 원장 없음(로그인할 수 없는 계정이라 지급할 이유가 없다).
- `point_ledger(id, user_id → users, challenge_id BIGINT NULL, reason, amount BIGINT, created_at)`
  - `reason`: `SIGNUP_GRANT` / `MIGRATION_GRANT` / `BET_LOCK`(음수) / `BET_REFUND` / `BET_PAYOUT`.
  - 🔴 `challenge_id` 에 **FK 를 걸지 않는다** — 신청 취소·탈퇴 삭제가 챌린지 행을 물리 삭제하는데, 그 챌린지의 `BET_LOCK`/`BET_REFUND` 원장은 남아야 한다.
  - `UNIQUE (challenge_id, user_id, reason)` — 이중 차감·이중 환불·이중 지급의 DB 안전망.
  - 지급(`challenge_id` NULL)은 부분 유니크 `(user_id) WHERE challenge_id IS NULL` — 한 사람은 `SIGNUP_GRANT`·`MIGRATION_GRANT` 중 하나만 1회.
- `challenges.bet_type VARCHAR(10) NOT NULL DEFAULT 'TEXT'`, `bet_point BIGINT NULL`, `bet_content` nullable, `burned_point BIGINT NULL`. `CHECK`: `(TEXT ∧ content 有 ∧ point 無) ∨ (POINT ∧ content 無 ∧ point ≥ 1)`.
- `challenge_participants.payout BIGINT NULL`.
- 기존 챌린지는 전부 `TEXT`(spec 오픈 이슈 확인 항목 — 진행 중·대기 중도 텍스트로 남는다).

### 잔액 변경 = 조건부 UPDATE 한 문장
`UPDATE users SET points = points + :delta WHERE id = :id AND points + :delta >= 0` — 영향 행 0 이면 잔액 부족. 검사와 차감 사이에 틈이 없고 `SELECT … FOR UPDATE` 를 따로 두지 않는다. 같은 트랜잭션에서 원장 1행. 여러 사람을 움직일 때(환불·정산)는 `user_id` 오름차순으로 실행해 교착을 피한다. `CHECK (points >= 0)` 은 최후 안전망.

### 신규 가입
가입 트랜잭션에서 `points = 1,000,000` + 원장 `SIGNUP_GRANT`.

---

## 모바일측 주의사항
- `betContent`/`bet` non-null 선언을 전부 nullable 로 — 그리고 `bet` 이름은 사라진다(§0.2).
- 내기는 도메인에서 sealed 타입(`Text(content)` / `Point(amount)`)으로 받는 것을 권장.
- 금액 입력은 정수만. 잔액 초과는 버튼 비활성으로 막되 **서버 700/705 도 처리**(§1 재조회).
- 분배액·판돈을 계산하지 않는다(§0.3).

## 백엔드측 주의사항
- 차감·환불·정산은 모두 해당 상태 전이와 **같은 트랜잭션**.
- 🔴 "묶인 포인트 = 진행 중·대기 중 `POINT` 챌린지 서명자 몫 합계" — 경로가 하나라도 빠지면 조용히 묶인 채 남는다. 환불 5경로 + 정산 3경로를 각각 테스트로 고정.
- 시간 포맷·BaseResponse 규약은 프로젝트 공통 그대로.

---

## 10. ✅ 오픈 이슈 — 결정됨 (2026-12-01 사용자 확정: O1~O5 전부 backend 제안대로)

> O1 탈퇴 경로 환불은 구현 범위(테스트 포함). O5 는 실제 돈 정산 방식을 정할 때 다시 본다.

| # | 이슈 | backend 제안 | 이유 |
|---|---|---|---|
| O1 | 탈퇴자가 **보낸** `PENDING` (포인트 묶임) | 기존대로 물리 삭제 + **서명자 전원 환불**(§5 4번째 경로) | 탈퇴의 보낸 `PENDING` 삭제는 "신청 취소와 정확히 같은 처리"(WithdrawalService KDoc). 환불을 빼면 다른 서명자의 포인트가 사라진 챌린지에 영원히 묶인다 |
| O2 | 탈퇴자가 **받아서 서명한** 그룹 `PENDING` | 손대지 않는다 — 이후 파기·취소·만료·시작이 규칙대로 처리 | 현행 탈퇴 정책("받은 `PENDING` 은 자연 만료")과 같다. 시작되면 탈퇴자는 인증을 못 해 판정값대로 진다 |
| O3 | **진행 중** 챌린지에서 탈퇴 | 자동 기권하지 않는다 — 현행처럼 미인증으로 판정, 탈퇴자 몫은 판돈에 남아 P8 대로 분배 | P10(기권자 몫 몰수)과 결과가 같은 방향이고 새 경로가 생기지 않는다. 자동 기권을 넣으면 1:1 은 탈퇴 즉시 상대 승리라 탈퇴 흐름이 정산을 부르게 된다 |
| O4 | 탈퇴자가 **받는 사람**(`WIN`/`DRAW`) 또는 나머지 수령자 | **판정값대로 지급한다**(탈퇴 계정 잔액에 쌓이고 아무도 못 쓴다 = 사실상 소멸) | 정산 입력을 `outcome` 하나로 유지한다 — 탈퇴 여부로 수령자를 빼면 정산이 판정 외 입력을 보게 되고 "같은 판정 → 같은 분배" 가 깨진다. 탈퇴자가 이기려면 탈퇴 전에 인증했어야 하므로 드물다 |
| O5 | ⚠️ **탈퇴 후 재가입하면 1,000,000 을 다시 받는다** (spec 에 없던 이슈) | 이번 범위에서는 막지 않는 것을 제안 — 탈퇴가 카카오 연결을 끊어 재가입은 새 사용자다 | 막으려면 카카오 id 해시 보존 등 탈퇴 정책(개인정보 삭제)을 바꿔야 한다. 실제 돈 정산 방식(spec 오픈 이슈)이 정해질 때 함께 결정 |

---

## 협의 이력
| 일시 | 작성자 | 변경 |
|------|-------|------|
| 2026-12-01 | pm-lead | 초안 — 이슈 #5 + 사용자 확정 P1~P14 기준 |
| 2026-12-01 | backend-dev | draft → negotiating. mobile 제안 A~G 전부 수용(`bet` → 3필드 통일, 친구 전적 추가, `/active` `myPayout`, null 의미 §0.4, 재조회 시점, 명시적 null, 숫자 타입). 에러 검사 순서·문구 확정(잔액 부족 문구 통일 `포인트가 부족해요`). §0.6 배포 깨짐 표 작성. 정산 위치를 `judge` 단일 함수로 고정(그룹 1명 남는 기권 포함). 탈퇴 경로 환불 추가 제안. 스키마·잔액 변경 방식(§9). 오픈 이슈 제안 O1~O5 |
| 2026-12-01 | backend-dev | negotiating → **confirmed** (mobile challenge-app-18 OK). §10 O1~O5 는 pm/사용자 결정 대기 — 확정을 막지 않는다 |
| 2026-12-01 | backend-dev | §10 O1~O5 결정됨 표기 (pm 통지: 사용자가 전부 backend 제안대로 확정). §5 탈퇴 환불 확정. §3.3 정산 문장은 사용자 판정 대기 |
| 2026-12-10 | backend-dev | pm 추가 배정(사용자 확정 P15·P19·P20): §3 **`settlementSentence: String?`** 추가 + §3.3 정산 문장 확정(`판돈은 이기거나 비긴 사람이 나눠 갖고, 그런 사람이 없으면 사라진다. 기권하면 건 포인트를 돌려받지 못한다.`). §0.5·§2 **`betPoint` 비정수 700 `걸 포인트는 정수로 입력해주세요`**(본문 형식 검사 — 모든 검사보다 먼저). §2 `rejectRule` 에러 행 삭제(G29). §0.6 에 G29·P15 행 추가. group-challenge 계약 G29 반영 동시 진행 |
| 2026-12-10 | backend-dev | 문서 정정(pm 적발): §3 `settlementSentence` 행의 design 참조 `§3.2` → `§3.1`(맹세)·`§4.1`(상세). §3.2 는 잔액 충분 CTA 행이다. wire 영향 없음 |
