# API Contract — 그룹 챌린지 (group-challenge)

- **feature-id**: group-challenge
- **상태**: **confirmed** (2026-11-18 — gc-backend 제안 · gc-mobile 리뷰 반영 · pm 판정 G24~G28). ⚠️ §15 그룹 알림 **문구만** 사용자 확인 중(초안) — 바뀌면 협의 이력에 기록한다
- **최종 수정**: 2026-12-10 by backend-dev — G29(거절 규칙 고정) 반영, point-bet P20 과 같은 배포
- **상위 spec**: [spec.md](./spec.md) (G1~G23) · 화면 [design.md](./design.md) · 선행 ① [group-challenge-schema](../group-challenge-schema/api-contract.md)

## 0. 공통

### 0.1 🔴 호환 방침 — 하위 호환 없음 (2026-11-18 사용자 확정)
옛 필드를 남기지 않고 **교체**한다. **서버·앱 동시 배포 필수.** 한쪽만 나가면 깨지는 것은 §0.6 에 전부 적었다.

### 0.2 용어 — 참가자 응답(`response`)
| 값 | 뜻 | 서버 판정 |
|---|---|---|
| `SIGNED` | 수락 = 서명 완료. 신청자는 항상 `SIGNED` | `signed_at IS NOT NULL` |
| `WAITING` | 아직 응답 안 함 | 서명도 거절도 아님 |
| `REJECTED` | 거절했거나 "지금 시작"(G9)으로 빠졌다 | 거절 표지 |

- **계약 당사자 = `SIGNED` 인 사람**이다. 판정·인증·기권·전적·결과 화면은 `SIGNED` 만 센다. `REJECTED` 는 응답에 남되(참가 현황 아래 한 줄) 당사자가 아니다.
- `WAITING` 은 시작 전(`PENDING`)에만 존재한다. 시작하는 순간 `WAITING` 은 0명이다(자동 시작은 전원 응답 후, 지금 시작은 남은 `WAITING` 을 `REJECTED` 로 바꾼다).

### 0.3 용어 — 거절 규칙(G29)
> 🔴 **⬇ G29 폐기 (2026-12-10)** — 아래 G3 선택지(`rejectRule`)는 없어졌다. 거절 규칙은 **항상 "남은 사람끼리 진행(최소 2명)"** 이고, wire 에서 `rejectRule` 필드는 요청·응답 모두 **삭제**한다(값이 하나뿐이라 실을 정보가 없다).
~~`CANCEL_ALL`(한 명이라도 거절하면 파기, 기본) | `CONTINUE`(남은 사람끼리 진행, 최소 2명).~~

### 0.4 🔴 서버가 확정해 내리는 값 — 앱에 규칙 사본을 만들지 않는다
| 값 | 규칙 | 앱이 하지 말 것 |
|---|---|---|
| 참가자별 `outcome` | G1·G4·G16 (`ChallengeVerdict.decideAll`) | 인증 상태로 승패 재구성 |
| `canStartNow` | G9 + G23① (G29 로 규칙 항목 삭제) | 신청자·서명 수로 조건식 세우기 |
| 참가자 **순서** | 나 → 신청자 → 나머지(초대 순 = 생성 요청의 `opponentIds` 순서). 내가 신청자면 나 → 나머지 | 정렬 |
| 시작 여부 | 응답(수락·거절)이 마지막이면 그 요청에서 시작/파기된다 — 응답의 `status` | 남은 인원으로 추측 |
| 친구 전적의 결과 | **쌍 결과**(G6) | 그룹 결과로 대체 |

### 0.5 상태 전이 (서버 내부 — 앱은 응답의 `status` 만 본다)
응답(수락·거절·지금 시작)이 들어올 때마다 서버가 한 곳에서 정리한다:
> 🔴 **⬇ G29 폐기 (2026-12-10)** — 첫 줄(`CANCEL_ALL` 파기)이 없어졌다. 3행 괄호의 "CONTINUE 에서" 도 항상 참이라 뜻이 같다.
```
~~CANCEL_ALL + 누가 거절           → REJECTED (파기)~~
WAITING 0명 + SIGNED ≥ 2         → IN_PROGRESS (자동 시작 — 수락이든 거절이든 마지막 응답이 트리거)
WAITING 0명 + SIGNED < 2         → REJECTED (CONTINUE 에서 신청자 빼고 전원 거절)
그 외                            → PENDING 유지
지금 시작(G9)                     → WAITING 전원 REJECTED → IN_PROGRESS
```
> 🔴 **⬇ G29 폐기 (2026-12-10)** — 다음 문장의 "`CANCEL_ALL` 로 저장" 은 없어졌다(규칙 컬럼 자체가 V18 에서 삭제).
- 2명(1:1)에서 이 표는 **현행과 같은 결과**다 — 수락 = 시작, 거절 = `REJECTED`(서명 1명 < 2). ~~그래서 2명은 `rejectRule` 이 무엇이든 결과가 같고, 서버는 2명을 `CANCEL_ALL` 로 저장한다(§1).~~
- 🔴 응답·시작·취소·기권은 **챌린지 행을 잠그고** 처리한다 — 두 사람이 동시에 마지막 응답을 보내도 시작이 한 번만 일어난다.
- 시작 시: 계약서 `isFinalized=true` + 본문 최종 렌더(§2.3) + **`SIGNED` 전원**의 인증 행 `PENDING` 생성.

### 0.6 🔴 한쪽만 배포되면 깨지는 것
| 서버만 새 것 | 앱만 새 것 |
|---|---|
| 생성: 옛 앱의 `opponentId` → `opponentIds` 없음 → **700 "함께할 친구를 골라주세요"** — 챌린지를 못 건다 | 생성: 옛 서버가 `opponentIds` 를 모른다 → `opponentId` null → **700 "상대를 찾을 수 없어요"** |
| 상세: `me`/`opponent`/`forfeitedBy`/`myResult` 없음 → 옛 앱 DTO 기본값으로 **빈 화면·잘못된 결과**(필수 필드면 파싱 실패) | 상세: `participants` 없음 → 새 앱 파싱 실패/빈 화면 |
| 인증 현황 `GET /challenges/{id}/verifications` **삭제**(§6) → 옛 앱 상세의 인증 카드 실패 | 새 앱이 부르지 않음 — 무관 |
| 사진 경로 `/photos/{party}` → `/photos/{userId}` 로 바뀜. 옛 앱은 서버가 준 경로를 그대로 열 뿐이라 **영향 없음** | 옛 서버 상세엔 photoUrl 이 없음(인증 현황 API 에만 있다) |
| 홈 진행 중 `opponent` → `others[]` → 옛 앱 카드 상대 칸 깨짐 | 반대로 새 앱 `others` 없음 |
| 보관함 `opponentNickname`/`opponentMission` → `others[]` | 〃 |
| 기권 응답 `result` 삭제, `completedAt` nullable | 〃 |
| 새 알림 타입 `CHALLENGE_STARTED` — 옛 앱 목록은 `type: String` 이라 파싱은 되지만 푸시 탭이 아무 데도 안 간다 | — |
| 1:1 의 받은 도전장·친구 전적·랭킹·전적은 **필드 추가만**이라 옛 앱도 동작 | — |

---

## 엔드포인트 요약

| # | Method | Path | 변경 | 인증 |
|---|---|---|---|---|
| 1 | POST | `/api/v1/challenges` | `opponentId` → **`opponentIds`** ~~+ `rejectRule`~~ (G29 삭제) | JWT |
| 2 | GET | `/api/v1/challenges/{id}` | `me`/`opponent`/`myResult`/`forfeitedBy` → **`participants[]`**(인증 포함) ~~+ `rejectRule`~~(G29 삭제) + **`ruleSentence`**(G24) + `canStartNow`. 계약서 서명 필드는 참가자로 | JWT |
| 3 | POST | `/api/v1/challenges/{id}/accept` | 마지막 응답이면 자동 시작. 응답 `status` = `PENDING` \| `IN_PROGRESS` | JWT |
| 4 | POST | `/api/v1/challenges/{id}/reject` | 응답 `status` = `REJECTED` \| `PENDING` \| `IN_PROGRESS` | JWT |
| 5 | POST | `/api/v1/challenges/{id}/start` | **신규** — 지금 시작(G9) | JWT |
| 6 | POST | `/api/v1/challenges/{id}/forfeit` | N≥3 이면 기권자만 확정, 진행 계속. `result` 삭제, `completedAt` nullable | JWT |
| 7 | DELETE | `/api/v1/challenges/{id}` | 무변경(신청자 취소, 그룹도 통째 삭제) | JWT |
| 8 | GET | `/api/v1/challenges/waiting` | **신규** — 시작 대기(G19·G20) | JWT |
| 9 | GET | `/api/v1/challenges/received` | 항목에 `participantCount` ~~· `rejectRule`~~(G29 삭제) · `members[]` | JWT |
| 10 | GET | `/api/v1/challenges/active` | `opponent` → **`others[]`** | JWT |
| 11 | GET | `/api/v1/challenges/history` | `opponentNickname`/`opponentMission` → **`others[]`** | JWT |
| 12 | GET | `/api/v1/friends/{id}/record` · `/friends/{id}/challenges` | `myResult`·스코어 = **쌍 결과**(G6), 항목에 `participantCount` | JWT |
| 13 | POST | `/api/v1/challenges/{id}/verification` | 기권자 제출 거부 1행 추가 | JWT |
| 14 | GET | `/api/v1/challenges/{id}/photos/{userId}` | `{party}` → **`{userId}`** | JWT |
| 15 | GET | `/api/v1/challenges/{id}/verifications` | 🔴 **삭제** — 상세 `participants[].verification` 로 합침 | — |
| — | 알림 | — | 수신자 N명(G11), 그룹 문구, 신규 타입 `CHALLENGE_STARTED` | — |

---

## 1. POST `/api/v1/challenges`

### Request Body
```json
{
  "opponentIds": [42, 43, 44],
  "myMission": "오늘 운동 1시간 하기",
  "betContent": "치킨 사기",
  "challengeDate": "2026-11-20",
  "signature": "{\"v\":1,\"g\":1000,\"s\":[[123,456,130,460]]}"
}
```
| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `opponentIds` | Long[] | ✓ | 초대할 친구 1~4명(G7, 본인 포함 5). **순서 = 초대 순**(계약서·상세 참가자 순서). 🔴 `opponentId`(단일)는 **삭제** |
| 🔴 **⬇ G29 폐기 (2026-12-10)** | | | 다음 행 `rejectRule` 은 **삭제**. 보내도 서버가 무시한다(알 수 없는 키 — 에러 아님) |
| ~~`rejectRule`~~ | ~~String~~ | ✗ | ~~`CANCEL_ALL`(기본) \| `CONTINUE`. 생략·null = `CANCEL_ALL`. **초대 1명(2명 챌린지)이면 무엇을 보내도 `CANCEL_ALL` 로 저장**한다 — 두 규칙의 결과가 같고(§0.5) 계약서에 규칙 문장도 없다. 앱은 2명일 때 기억해 둔 값을 그대로 보내도 된다 |
| 나머지 | — | — | 무변경([challenge-create](../challenge-create/api-contract.md) · [challenge-deadline-date](../challenge-deadline-date/api-contract.md)) |

### 성공 Response — 무변경
`{ challengeId, status: "PENDING", challengeDate, deadline }`

### 에러 (HTTP 200) — 검사 순서대로
| code | 상황 | message |
|---|---|---|
| 700 | `opponentIds` 없음·빈 배열 | `함께할 친구를 골라주세요` (신규) |
| 700 | 5개 이상 | `최대 4명까지 함께할 수 있어요` (신규) |
| 700 | 같은 id 중복 | `같은 친구를 두 번 고를 수 없어요` (신규) |
| 700 | 나 자신 포함 | `자기 자신에게는 챌린지를 걸 수 없어요` (기존) |
| 🔴 **⬇ G29 폐기 (2026-12-10)** | | 다음 행 삭제 — 받는 필드가 없다 |
| ~~700~~ | ~~`rejectRule` 이 두 값 밖~~ | ~~`거절 규칙을 다시 선택해주세요` (신규)~~ |
| 700 | 미션·내기 길이 / 서명 / 날짜 | 기존 그대로 |
| 700 | 한 명이라도 없는·비활성 사용자 | `상대를 찾을 수 없어요` (기존) |
| 700 | 한 명이라도 친구 아님(G8 — **신청자와** 친구) | `친구에게만 챌린지를 걸 수 있어요` (기존) |

- 중복 제한 없음(G12, ①에서 제거 — 같은 친구 조합·같은 마감일 여러 판 가능).
- 알림: 초대받은 **각자**에게 `CHALLENGE_REQUEST`(§15).

## 2. GET `/api/v1/challenges/{id}` — 상세

### 성공 Response
```json
{
  "error": false, "code": 200, "message": "",
  "data": {
    "challengeId": 24,
    "status": "PENDING",
    "challengeDate": "2026-11-20",
    "deadline": "2026-11-21 00:00:00",
    "betContent": "치킨 사기",
    "ruleSentence": "거절하거나 시작 전까지 응답하지 않은 사람은 빠지고, 남은 사람끼리 맹세를 지킨다.",
    "canStartNow": true,
    "participants": [
      {
        "userId": 1, "nickname": "나", "profileImageUrl": null,
        "isMe": true, "isChallenger": true, "response": "SIGNED",
        "mission": "운동 1시간",
        "signature": "{\"v\":1,\"g\":1000,\"s\":[[1,2,3,4]]}",
        "signedAt": "2026-11-18 10:00:00",
        "forfeited": false, "outcome": null, "verification": null
      },
      {
        "userId": 42, "nickname": "민수", "profileImageUrl": "https://cdn/u/42.jpg",
        "isMe": false, "isChallenger": false, "response": "SIGNED",
        "mission": "책 30쪽", "signature": "{\"v\":1,\"g\":1000,\"s\":[[5,6,7,8]]}",
        "signedAt": "2026-11-18 11:00:00",
        "forfeited": false, "outcome": null, "verification": null
      },
      {
        "userId": 43, "nickname": "지연", "profileImageUrl": null,
        "isMe": false, "isChallenger": false, "response": "WAITING",
        "mission": null, "signature": null, "signedAt": null,
        "forfeited": false, "outcome": null, "verification": null
      },
      {
        "userId": 44, "nickname": "소영", "profileImageUrl": null,
        "isMe": false, "isChallenger": false, "response": "REJECTED",
        "mission": null, "signature": null, "signedAt": null,
        "forfeited": false, "outcome": null, "verification": null
      }
    ],
    "contract": { "content": "영혼의 맹세\n\n...", "isFinalized": false }
  }
}
```
진행·판정 후 참가자의 `verification` 예:
```json
"verification": {
  "status": "VERIFIED",
  "photoUrl": "/api/v1/challenges/24/photos/42",
  "verifiedAt": "2026-11-20 15:32:10",
  "photoDeleted": false,
  "aiReason": null
}
```

### 필드
| 필드 | 타입 | null | 설명 |
|---|---|---|---|
| 🔴 **⬇ G29 폐기 (2026-12-10)** | | | 다음 행 `rejectRule` 삭제 |
| ~~`rejectRule`~~ | ~~String~~ | ✗ | ~~§0.3. 2명은 항상 `CANCEL_ALL`~~ |
| `ruleSentence` | String | ✓ | 🔴 **계약서 본문에 실린 G3 규칙 문장 — 본문과 같은 서버 함수에서 만든 같은 문자열**(G24). 본문에 문장이 없으면 null: 2명 챌린지 · 계약서 없는 옛 행. **생성 시 3명 이상이었으면 사람이 빠져 2명이 돼도 non-null**(앱이 SIGNED 수로는 판별할 수 없는 칸이다). G29 이후 non-null 이면 문장은 항상 `CONTINUE` 문장 하나다. 앱은 **non-null 일 때만** 맹세·상세 카드에 "거절 시" 행을 그린다 — 본문 파싱·문장 상수 금지 |
| 🔴 **⬇ G29 폐기 (2026-12-10)** | | | 다음 행 조건식에서 `∧ CONTINUE` 항목 삭제(항상 참) |
| `canStartNow` | Boolean | ✗ | 🔴 **true ⟺ 나 = 신청자 ∧ ~~`CONTINUE` ∧~~ `PENDING` ∧ 마감 전 ∧ `SIGNED` ≥ 2(신청자 포함, G23①) ∧ `WAITING` ≥ 1.** 앱은 이 값으로만 "지금 시작" 바를 그린다 |
| `participants[]` | Array | ✗ | §0.4 순서. **거절자 포함 전원**. 최소 2, 최대 5 |
| `.userId` · `.nickname` · `.profileImageUrl` | Long · String · String? | 마지막만 ✓ | 탈퇴자 닉네임은 익명화 값 그대로 |
| `.isMe` · `.isChallenger` | Boolean | ✗ | `isMe=true` 는 정확히 1명, `isChallenger=true` 는 정확히 1명 |
| `.response` | String | ✗ | §0.2 |
| `.mission` | String | ✓ | `SIGNED` 면 non-null. `WAITING`·`REJECTED` 는 null |
| `.signature` · `.signedAt` | String · datetime | ✓ | `SIGNED` 면 non-null (벡터 스트로크 JSON — 형식 무변경) |
| `.forfeited` | Boolean | ✗ | 기권했는가 |
| `.outcome` | String | ✓ | `WIN`/`LOSE`/`DRAW`/`BOTH_LOSE`. 🔴 **서버 판정값**. 판정 전 null. **예외: 진행 중 그룹에서 기권한 사람은 기권 즉시 `LOSE`**(G4 "기권자만 즉시 확정"). `REJECTED`·`WAITING` 은 항상 null. 3명+ `BOTH_LOSE` 표시 "전원 패배"는 앱 문구(G23③) |
| `.verification` | Object | ✓ | **인증 행이 있는 참가자만**(= 시작된 챌린지의 `SIGNED`). 시작 전·`REJECTED` 는 null. 하위 5필드는 삭제된 인증 현황 API(§6)의 `me`/`opponent` 항목과 **같은 의미·같은 규칙**(photoDeleted·aiReason 게이트 그대로). `photoUrl` 만 경로가 `/photos/{userId}` 로 바뀐다 |
| `contract` | Object | ✓ | 계약서 없으면 null(soul-oath 이전 옛 행). `{ content, isFinalized }` — 🔴 `mySignature`/`mySignedAt`/`opponentSignature`/`opponentSignedAt` **삭제**(참가자로 이동) |

🔴 **삭제된 상위 필드**: `me`, `opponent`, `myResult`(→ `participants[isMe].outcome`), `forfeitedBy`(→ `participants[].forfeited`). 같은 사실을 두 군데 두지 않는다.

- 열람 권한: 참가자 행이 있는 사람(거절자 포함 — 1:1 에서 거절한 상대가 상세를 열 수 있던 것과 같다). 아니면 700 `내 챌린지가 아니에요`(기존).
- design §4.7 기권 다이얼로그의 "남은 사람 수" = `SIGNED` ∧ `!forfeited` ∧ `!isMe` 인 사람 수(design §4.7 문구 선택용 — 판정 아님).

### 2.3 계약서 본문 (`contract.content`)
- 🔴 **2명은 현행 본문과 바이트 동일** — `ContractContent` 회귀 테스트가 그대로 산다.
- 3명 이상(생성 시 초대 2명 이상):
  ```
  영혼의 맹세

  2026년 11월 18일, 민수, 지연, 현우는
  아래의 약속을 걸고 맹세한다.

  · 민수의 미션: 운동 1시간
  · 지연의 미션: (수락 시 기재)
  · 현우의 미션: (수락 시 기재)
  · 내기: 치킨 사기
  · 마감: 2026년 11월 20일 24:00

  거절하거나 시작 전까지 응답하지 않은 사람은 빠지고, 남은 사람끼리 맹세를 지킨다.
  서명한 맹세는 무를 수 없다.
  ```
  - 머리말 = `REJECTED` 를 뺀 참가자를 §0.4 의 **신청자 → 초대 순**(나 기준 아님 — 문서는 모두에게 같다)으로 `, ` 나열 + 마지막 이름에 `은/는`. 남은 사람이 2명이 되면 2명 형식(`A와 B는`)으로 돌아간다.
  - 미션 행도 같은 사람·같은 순서. 아직 `WAITING` 이면 `(수락 시 기재)`.
  > 🔴 **⬇ G29 폐기 (2026-12-10)** — 다음 줄의 `CANCEL_ALL` 문장은 없어졌다. 3명 이상이면 **항상 `CONTINUE` 문장**이 실린다.
  - 규칙 문장(design §3.2 G23②): ~~`CANCEL_ALL` = `한 명이라도 거절하면 이 맹세는 깨진다.` /~~ `CONTINUE` = 위. **생성 시 3명 이상이었으면** 사람이 빠져 2명이 돼도 남긴다(서명한 사람이 동의한 규칙이다).
- 렌더 시점: 생성 · **응답이 올 때마다**(수락·거절·지금 시작 — 서명한 미션이 채워지고 빠진 사람이 지워진다) · 시작 시 최종 → `isFinalized=true` 이후 다시 렌더하지 않는다(박제 원칙 유지). 1:1 은 지금처럼 생성·수락 두 번이다.
- 🔴 **파기(`REJECTED`)되면 본문을 건드리지 않는다** — 마지막으로 렌더된 모습 그대로 남는다(1:1 거절이 계약서를 보존하던 현행 동작. 파기 시 다시 렌더하면 남은 1명짜리 본문이 생긴다 — 서버 단위 테스트가 잡았다).
- 앱 맹세 화면의 미션 줄·서명자 명단은 본문을 파싱하지 말고 `participants` 로, 규칙 행은 **§2 `ruleSentence`** 로 그린다(non-null 일 때만). 생성 step 2(챌린지가 아직 없음)는 문장 대신 ~~`rejectRule`~~ 고정 규칙 표시 라벨 한 행이다(G29 — 선택지 없음, 3명 이상일 때) — G24, 미리보기용 서버 API 없음.

## 3. POST `/api/v1/challenges/{id}/accept`
- Request: 무변경 `{ myMission, signature }`.
- Response: 무변경 shape `{ challengeId, status }` — 🔴 `status` = **`PENDING`**(아직 다른 사람 대기) \| **`IN_PROGRESS`**(내 서명이 마지막 응답이라 시작됨).
- 에러(검사 순서): 없음 705 `챌린지를 찾을 수 없어요` · 초대받은 사람 아님 700 `내가 받은 도전장이 아니에요` · `PENDING` 아님 705 `이미 처리된 챌린지예요` · 내가 이미 `SIGNED` 705 `이미 맹세를 마친 챌린지예요` · 내가 `REJECTED` 705 `이미 처리된 챌린지예요` · 마감 경과 705 `마감이 지난 챌린지예요` · 길이·서명 700 기존.
- 알림 §15.

## 4. POST `/api/v1/challenges/{id}/reject`
- Request: 무변경(본문 없음). Response `{ challengeId, status }` — `REJECTED`(파기 — G29 이후엔 내 거절이 마지막 응답이고 남은 서명자가 2명 미만일 때뿐, 1:1 거절 포함) \| `PENDING`(나만 빠짐) \| `IN_PROGRESS`(내 거절이 마지막 응답이라 남은 서명자로 시작).
- 에러: accept 와 같은 표(이미 `SIGNED` 이면 705 `이미 맹세를 마친 챌린지예요` — 서명은 무를 수 없다).
> 🔴 **⬇ G29 폐기 (2026-12-10)** — 다음 줄의 거절 확인 다이얼로그는 앱에서 삭제한다(파기 규칙이 없다).
- ~~`CANCEL_ALL` 거절 확인 다이얼로그(design §5.1)는 앱 UI — 서버는 확인 여부를 받지 않는다.~~

## 5. POST `/api/v1/challenges/{id}/start` — 지금 시작 (신규, G9)
- Request: 본문 없음. Response `ChallengeStatusData` `{ challengeId, status: "IN_PROGRESS" }`.
- 효과: `WAITING` 전원 → `REJECTED`, 계약서 최종 렌더·확정, `SIGNED` 전원 인증 행 생성, 알림 §15.
- 에러(검사 순서):
  | code | 상황 | message |
  |---|---|---|
  | 705 | 없음 | `챌린지를 찾을 수 없어요` |
  | 700 | 참가자 아님 | `내 챌린지가 아니에요` |
  | 700 | 신청자 아님 | `신청자만 시작할 수 있어요` (신규) |
  | 705 | `PENDING` 아님(이미 시작·파기·만료) | `이미 처리된 챌린지예요` |
  | 705 | 마감 경과 | `마감이 지난 챌린지예요` |
  | 705 | 그 외 `canStartNow` 거짓(~~`CANCEL_ALL` ·~~ 서명 2명 미만 · 대기자 0 — G29 로 규칙 항목 삭제) | `지금 시작할 수 없는 챌린지예요` (신규) — 화면이 낡았다는 신호 |

## 6. 인증 현황 `GET /challenges/{id}/verifications` — 🔴 삭제
상세 `participants[].verification` 이 같은 값을 N명으로 준다. 상세와 인증 현황을 앱이 userId 로 합치는 규칙을 없애기 위함이다. 제출 `POST /challenges/{id}/verification` 은 남는다(§13).

## 7. POST `/api/v1/challenges/{id}/forfeit`
### Response
```json
{ "data": { "challengeId": 24, "status": "IN_PROGRESS", "myResult": "LOSE", "completedAt": null } }
```
| 필드 | null | 설명 |
|---|---|---|
| `status` | ✗ | `COMPLETED`(남은 사람 1명 → 그 사람 즉시 WIN, G4 — 1:1 은 항상 이것) \| `IN_PROGRESS`(남은 2명+, 진행 계속) |
| `myResult` | ✗ | 항상 `LOSE`(판정 함수를 태운 값) |
| `completedAt` | ✓ | `COMPLETED` 일 때만 non-null |
| ~~`result`~~ | — | 🔴 **삭제** — 역할 기준 결과(`CHALLENGER_WIN` 등)는 N명에서 정의되지 않는다 |

- 에러(검사 순서): 없음 705 → 참가자 아님 700 `내 챌린지가 아니에요` → `IN_PROGRESS` 아님 705 `진행 중인 챌린지만 기권할 수 있어요` → 🆕 마감 지남(`deadline <= now`, 2026-12-14 challenge-detail-ux D2) 705 `마감이 지나 기권할 수 없어요` → 서명 안 한 참가자(그룹에서 거절·제외) 700 `내 챌린지가 아니에요` → 이미 기권 705 `이미 기권한 챌린지예요`(신규) → 이미 인증 705(기존). 🔴 상태 검사가 서명 검사보다 **앞**이다 — 1:1 에서 수락 전 상대가 부르면 지금처럼 705 "진행 중인 챌린지만…" 이 나간다.
- 전적(`user_stats`)은 **챌린지가 끝날 때 한 번에** 반영된다 — 진행 중 그룹의 기권자는 `outcome=LOSE` 가 즉시 보이지만 전적·랭킹 반영은 마감 판정 때다(G28). 1:1 은 지금처럼 즉시.
- 남은 2명+의 판정(G16): 마감 배치에서 기권자 빼고 G1.

## 8. GET `/api/v1/challenges/waiting` — 시작 대기 (신규, G19·G20)
내가 `SIGNED`(신청자 포함)인 `PENDING` ∧ 마감 전 챌린지. **1:1 보낸 도전장 포함.** `id DESC`. 페이지네이션 없음 — 대상이 마감 전 `PENDING` 뿐(마감 최대 3개월)이라 상한이 있고, 전체 반환이라 offset 문제가 없다(ADR-0012/0014 의 대상인 "자라는 목록" 이 아니다).
```json
{
  "data": {
    "challenges": [
      {
        "challengeId": 24,
        "sentByMe": true,
        "canStartNow": true,
        "myMission": "운동 1시간",
        "bet": "치킨 사기",
        "deadline": "2026-11-21 00:00:00",
        "members": [
          { "userId": 42, "nickname": "민수", "profileImageUrl": null, "isChallenger": false, "response": "SIGNED" },
          { "userId": 43, "nickname": "지연", "profileImageUrl": null, "isChallenger": false, "response": "WAITING" },
          { "userId": 44, "nickname": "소영", "profileImageUrl": null, "isChallenger": false, "response": "REJECTED" }
        ]
      }
    ]
  }
}
```
- `members` = **나를 뺀 전원**(거절자 포함), §0.4 순서(신청자가 남이면 맨 앞). 카드의 `{서명}/{전체}명 · {k}명 거절` 은 `members` + 나(항상 SIGNED)로 센다.
> 🔴 **⬇ G29 폐기 (2026-12-10)** — 위 예시에서 항목의 `rejectRule` 키를 뺐다(삭제).
- `canStartNow` 는 상세와 **같은 함수**의 값.

## 9. GET `/api/v1/challenges/received`
항목 shape 기존 + 2필드(G29 로 `rejectRule` 삭제 — 원래 3필드):
| 필드 | 타입 | 설명 |
|---|---|---|
| `participantCount` | Int | 나 포함, `REJECTED` 제외 인원. 1:1 = 2 |
| 🔴 **⬇ G29 폐기 (2026-12-10)** | | 다음 행 `rejectRule` 삭제 — 거절 확인 다이얼로그도 삭제 |
| ~~`rejectRule`~~ | ~~String~~ | ~~`CANCEL_ALL` 이면 거절 확인 다이얼로그(design §5.1)~~ |
| `members[]` | Array | 신청자·나·`REJECTED` 를 뺀 다른 초대자 `{ userId, nickname, profileImageUrl, isChallenger, response }` — §8 과 **같은 MemberDto**, 키 전부 non-null(`profileImageUrl` 만 nullable). 여기선 `isChallenger` 가 항상 `false`(신청자는 `opponent` 로 따로 나간다), `response` 는 `SIGNED`\|`WAITING`. 1:1 = `[]` |
- `opponent` 는 그대로 **신청자**다(이름 유지).
- 대상: 내가 **`WAITING`** 인 초대 + `PENDING` + 마감 전. 서명하면 이 목록에서 빠지고 §8 로 간다.
- 알림 목록의 `referencePending` 도 **같은 술어**(내가 `WAITING`)로 바뀐다.

## 10. GET `/api/v1/challenges/active`
```json
{
  "challengeId": 24, "status": "IN_PROGRESS", "myResult": null,
  "deadline": "2026-11-21 00:00:00", "bet": "치킨 사기",
  "me": { "mission": "운동 1시간", "verificationStatus": "PENDING" },
  "others": [
    { "userId": 42, "nickname": "민수", "profileImageUrl": "https://cdn/u/42.jpg", "mission": "책 30쪽", "verificationStatus": "VERIFIED", "forfeited": false },
    { "userId": 43, "nickname": "지연", "profileImageUrl": null, "mission": "물 2L", "verificationStatus": "PENDING", "forfeited": true }
  ]
}
```
- 🔴 `opponent` → **`others[]`** — `SIGNED` 인 나머지 전원, §0.4 순서. **1:1 도 같은 모양**(원소 1개). 3명+ 카드 분기는 `others.size`.
- `others[]` 항목: `userId` · `nickname` · **`profileImageUrl`**(nullable — 카카오 프로필 없으면 null, 3명+ 카드 미니 아바타 스택용, design §5.3) · `mission` · `verificationStatus` · `forfeited`. `profileImageUrl` 외 전부 non-null.
- 진행 중 부분 = 내가 인증할 수 있는 것(design §5.3) — 🔴 **내가 기권한 진행 중 그룹은 빠진다**(챌린지가 끝나면 최근 결과로 다시 나온다, G25).
- `myResult` 규칙 무변경(`IN_PROGRESS` 면 null).

## 11. GET `/api/v1/challenges/history` (보관함)
카드: `opponentNickname` · `opponentMission` → **`others: [{ nickname, mission }]`**(`SIGNED` 인 나머지, §0.4 순서, 1:1 = 1개). 나머지(`challengeId`·`challengeDate`·`myMission`·`bet`·`myResult`) 무변경. `myResult` = 내 `outcome`.

## 12. 친구 전적 `GET /friends/{id}/record` · `GET /friends/{id}/challenges`
- 대상: 나와 친구가 **둘 다 `SIGNED`** 인 챌린지(그룹 포함). 한쪽이 거절·제외된 판은 그 둘의 판이 아니다.
- 🔴 **스코어와 지난 목록 `myResult` = 쌍 결과(G6)** — 그 판에서 나와 친구 둘만 놓고 `decideAll` 을 다시 태운 값(입력: 각자의 인증 여부·기권 여부). 예 A·B 인증, C 미인증 → A-B `DRAW`, A-C A `WIN`. 2명 판은 쌍 = 그룹이라 저장된 `outcome` 그대로다.
  - 쌍 안에서 **둘 다 기권**(N≥3 에서만 가능) → `BOTH_LOSE`(G26).
- 불변식 유지: `myWins + friendWins + draws + bothLose == 지난 목록 전체 건수`.
- 지난 목록 항목 + `participantCount: Int`(그 판의 `SIGNED` 인원 — 3 이상이면 카드에 `{n}명 챌린지` 라벨, design §6.2).
- 진행 중(`ongoing[]`) 항목 + `participantCount`(나 포함·거절자 제외) + **`myResponse`**(`SIGNED`|`WAITING`, non-null — G27). 대상은 둘 다 `REJECTED` 아닌 `PENDING`(마감 전)·`IN_PROGRESS`. 🔴 탭 목적지: **`myResponse == WAITING` → 맹세 화면, 그 외 → 상세**. 그룹에선 `sentByMe=false`(신청자 아님)여도 이미 서명했을 수 있어 `sentByMe` 로 정하지 않는다. 카드 라벨은 design 결정.

## 13. 인증 제출 `POST /challenges/{id}/verification`
검사 순서: 없음 705 → 참가자 아님 700 → `IN_PROGRESS` 아님 705(기존, 1:1 수락 전 상대도 여기) → 서명 안 한 참가자(그룹에서 거절·제외) 700 `내 챌린지가 아니에요` → **기권한 사람 705 `기권해서 인증할 수 없어요`(신규)** → 마감 이후 705(기존). 최초 인증 알림 → §15.

## 14. 사진 `GET /challenges/{id}/photos/{userId}`
`{party}`(challenger/opponent) → **`{userId}`**. HTTP status 규약 무변경: 400 = 숫자 아님, 403 = 요청자가 참가자 아님, 404 = 대상이 참가자 아님/사진 없음. 앱은 서버가 준 `photoUrl` 을 그대로 연다(경로를 조립하지 않는다 — 앱 실측 0건).

## 15. 알림 (G11)
수신자: **행동한 사람을 뺀 나머지 참가자 중 `REJECTED` 가 아닌 사람 전원**(요청은 초대받은 각자). 🔴 **2명 문구는 현행과 바이트 동일.** 아래 그룹 문구는 🟡 **초안(사용자 확정 대상)** — 기존 톤(계약 은유·합니다체) 승계.

| 타입 | 언제 | 2명 | 3명+ |
|---|---|---|---|
| `CHALLENGE_REQUEST` | 생성 | `영혼의 맹세` / `{신청자}과 계약을 하시렵니까?`(현행 그대로) | `영혼의 맹세` / `{신청자}님이 {n}명의 계약에 초대했습니다` (n = 나 포함 인원) |
| `CHALLENGE_ACCEPTED` | 수락 | `계약 완료.` / `{닉}님이 수락했습니다` | 아직 대기: `서명 도착` / `{닉}님이 서명했습니다` · 이 수락으로 시작: `계약 완료.` / `{닉}님이 서명해 {k}명의 맹세가 시작됐습니다` |
| `CHALLENGE_REJECTED` | 거절 | `ㅠㅠ` / `{닉}님이 도망쳤습니다` | 파기: `ㅠㅠ` / `{닉}님이 도망쳐 맹세가 깨졌습니다` · 나만 빠짐: 2명 문구 · 이 거절로 시작: `계약 완료.` / `{닉}님이 빠지고 {k}명의 맹세가 시작됐습니다` |
| `CHALLENGE_STARTED` 🆕 | 지금 시작 | — | 서명자: `계약 완료.` / `{신청자}님이 {k}명으로 맹세를 시작했습니다` · 빠진 사람: `늦었다.` / `응답하지 않아 {신청자}님의 맹세에서 빠졌습니다` |
| `OPPONENT_VERIFIED` | 최초 인증 | 현행 | 같은 문구, 수신자 N명 |
| `CHALLENGE_FORFEITED` | 기권 | 현행 | 같은 문구, 수신자 N명 |
- `referenceId` = challengeId(모든 타입). `CHALLENGE_STARTED` 딥링크는 상세(빠진 사람도 상세를 열 수 있다 — §2 열람 권한).
- 🔴 `CHALLENGE_STARTED` 는 **앱 `PushEvent` 매핑이 들어간 뒤에** 서버 문구를 연다(NotificationMessages 의 "문구 = 발송 스위치" 절차) — 동시 배포이므로 같은 릴리스에서 둘 다 들어가면 된다.
- 판정 배치는 여전히 알림을 보내지 않는다.

## 모바일측 주의사항
- 상세 1회 호출로 인증까지 받는다 — `GetChallengeDetailDataUseCase` 의 인증 현황 병합을 걷어낸다(§6).
- 서명자 명단(G17)·참가 현황·그룹 결과 카드는 **`participants` 의 `response`/`outcome` 만** 본다. 결과 칸 나누기 = `outcome`(design §4.6).
- `BOTH_LOSE` 2명 "양측 패배" / 3명+ "전원 패배" 분기 인원 = `SIGNED` 수.
- 시간 필드 전부 `yyyy-MM-dd HH:mm:ss` KST(ADR-0010). 신규 datetime: `participants[].signedAt`, `verification.verifiedAt` — 둘 다 nullable.

## 백엔드측 주의사항
- DB V16: `challenges.reject_rule VARCHAR(20) NOT NULL DEFAULT 'CANCEL_ALL'`, `challenge_participants.rejected BOOLEAN NOT NULL DEFAULT FALSE`(+ 기존 `REJECTED` 1:1 의 상대 행 백필, `signed_at` 과 동시 성립 금지 CHECK). 거절 시각 컬럼은 두지 않는다(쓰는 곳 0).
- 초대 순서 = 참가자 행 id 순(생성 시 신청자 → `opponentIds` 순서로 INSERT).
- 응답·시작·취소는 `findByIdForUpdate` 로 시작(동시 마지막 응답 직렬화).

## 결정 — pm 판정 (2026-11-18, spec G24~G28)
| # | 칸 | 결정 |
|---|---|---|
| G24 | 계약서 규칙 문장의 출처 | 서버 한 곳 — 본문과 §2 `ruleSentence` 가 같은 함수. 생성 미리보기는 `rejectRule` 표시 라벨 |
| G25 (Q1) | 진행 중 그룹 기권자의 홈 | 진행 중 목록에서 뺀다 |
| G26 (Q2) | 친구 전적 쌍에서 둘 다 기권 | `BOTH_LOSE` |
| G27 (Q3) | 친구 전적 진행 중 카드의 그룹 PENDING | `myResponse` — `WAITING` 이면 맹세, 그 외 상세 |
| G28 (Q4) | 진행 중 그룹 기권자의 전적 반영 | 결과는 즉시, `user_stats` 는 종료 판정 때 |
| Q5 | §15 그룹 알림 문구 | 🟡 **사용자 확인 중** — 문구만 바뀔 수 있다(타입·수신자·변형 구조는 확정) |

## 협의 이력
| 일시 | 작성자 | 변경 |
|------|-------|------|
| 2026-11-18 | pm-lead | 초안 |
| 2026-11-18 | backend-dev (gc-backend) | `draft` → **`negotiating`**. 구체화 전부: 응답 3값·전이표(§0.5, 거절도 마지막 응답이면 시작)·한쪽 배포 시 깨지는 것(§0.6)·상세 `participants[]`(인증 병합, 상위 `me`/`opponent`/`myResult`/`forfeitedBy`·계약서 서명 4필드 삭제)·**인증 현황 API 삭제**·사진 경로 `{userId}`·`/start`·`/waiting` 신설·홈 `others[]`·보관함 `others[]`·기권 `result` 삭제·친구 전적 쌍 판정·계약서 N명 본문·알림 수신자·문구 초안·`CHALLENGE_STARTED`. 2명 `rejectRule` 은 서버가 `CANCEL_ALL` 로 정규화. pm 확인 Q1~Q5 |
| 2026-11-18 | backend-dev (gc-backend) | 구현 중 반영(negotiating 유지): §2.3 파기 시 계약서 무변경(1:1 거절 현행 동작 — 단위 테스트가 잡음) · §7·§13 에러 검사 순서 명시(상태 → 서명 — 1:1 수락 전 상대의 705 유지). 서버 구현·실기동 완료([backend-report](./backend-report.md)) |
| 2026-11-18 | backend-dev (gc-backend) | gc-mobile 리뷰 반영: 🔴 §2 **`ruleSentence: String?`** 추가(G24 — 본문과 같은 함수, 3명 생성 후 2명으로 줄어도 non-null, 2명·옛 행 null) · 요약표 `me.forfeited` 삭제(정의 없던 항목 — 앱 미사용) · §12 **`myResponse`** 추가(G27) · pm 판정 G25~G28 반영. 서버 반영·테스트 완료(WireShape 키 · 통합 테스트 · 뮤테이션). gc-mobile "ruleSentence 반영되면 동의" 조건 충족 → 상태 `negotiating` → **`confirmed`**. §15 문구만 사용자 확인 중 |
| 2026-11-18 | backend-dev (gc-backend) | **confirmed 후 문서 정정**(gc-mobile 적발): §9 받은 도전장 `members[]` 정의에 `isChallenger` 누락 — 서버 `MemberDto` 는 처음부터 실어 보냈고(WireShapeContractTest `memberKeys` 가 받은 도전장·시작 대기 둘 다에서 고정) §8 과 같은 DTO 다. 계약을 실제 wire 에 맞췄다. 받은 도전장에선 항상 `false`. wire 변경 0 |
| 2026-11-18 | backend-dev (gc-backend) | **confirmed 후 추가**(gc-mobile 요청, T-M5): §10 진행 중 `others[]` 에 **`profileImageUrl: String?`** — 3명+ 카드 미니 아바타 스택(design §5.3)에 그릴 값이 없었다. 키 추가만이라 옛 앱 파싱 영향 0. 서버 반영·테스트(815/815) 완료. change-log 기록 |
| 2026-12-10 | backend-dev | **confirmed 후 변경 — G29**(사용자 확정, point-bet P20 과 같은 배포): 거절 규칙 고정 "남은 사람끼리 진행". `rejectRule` **요청·응답 모두 삭제**(상세·받은 도전장·시작 대기), `CANCEL_ALL` 파기·생성 700 `거절 규칙을 다시 선택해주세요`·거절 확인 다이얼로그 삭제, `canStartNow` 조건에서 규칙 항목 삭제, 3명+ 계약서 규칙 문장은 항상 CONTINUE 문장(2명 본문 바이트 동일). 스키마: V18 이 `challenges.reject_rule` 컬럼 삭제(V16 무수정). 수정 절: §0.3·§0.4·§0.5·§1·§2·§2.3·§4·§5·§8·§9. change-log 2026-12-10 |
