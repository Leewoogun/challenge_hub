# API Contract — 친구와의 전적 (friend-record)

- **feature-id**: friend-record
- **상태**: confirmed
- **최종 수정**: 2026-11-16 by backend-dev (fr-backend) — confirmed (fr-mobile·fr-design 합의)
- **상위 spec**: [spec.md](./spec.md)

## 엔드포인트 요약

| # | Method | Path | 설명 | 인증 |
|---|--------|------|------|------|
| 1 | GET | `/api/v1/friends/{friendId}/record` | 이 친구와의 스코어 + 진행 중 챌린지 | Bearer JWT |
| 2 | GET | `/api/v1/friends/{friendId}/challenges` | 이 친구와의 지난(`COMPLETED`) 챌린지 — 커서 목록 | Bearer JWT |

> **두 엔드포인트 분리 — 유지 (backend 확정)**. 스코어·진행 중은 화면 진입 시 1회, 지난 목록은 페이지마다 반복된다. 한 응답에 섞으면 2페이지부터 스코어를 매번 다시 싣거나 *"첫 페이지에만 있는 필드"* 가 생긴다 — 후자는 nullable 필드의 null 이 *"없음"* 인지 *"2페이지라 안 실음"* 인지 앱이 구분해야 하는 표면이다.
>
> ⚠️ 두 요청 사이에 판정이 끼면 스코어와 목록이 한 순간 1건 어긋날 수 있다(자정 직후 몇 분). 당겨서 새로고침이면 둘 다 다시 부르면 된다 — 서버가 따로 맞추지 않는다.

공통: BaseResponse · 항상 HTTP 200 · `message` 는 그대로 UI 문장 · 시간 `yyyy-MM-dd HH:mm:ss` KST / 날짜 `yyyy-MM-dd` (ADR-0010) · ID `Long` · null 이어도 키는 항상 실린다(`@JsonInclude(NON_NULL)` 없음).

### 접근 규칙 (§1·§2 공통)

`friendId` 가 **ACTIVE 사용자이고 나와 `ACCEPTED` 친구**일 때만 응답한다. 아래는 전부 **같은 code 705(단일 버튼 다이얼로그 — 확인 → 뒤로) + 같은 문구** — 존재 여부를 새지 않는다(챌린지 생성의 상대 검증·friends 검색과 같은 방침):

- 존재하지 않는 id / 숫자가 아닌 path 값 / 내 id 자신
- 친구 아님(요청 대기·거절 포함)
- 탈퇴(`DELETED` — 탈퇴는 friendships 를 지우므로 "친구 아님" 으로도 걸린다)·정지(`SUSPENDED`)

---

## 1. GET `/api/v1/friends/{friendId}/record`

### Path Parameters
| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `friendId` | Long | ✓ | 친구의 user id |

### 성공 Response (HTTP 200)
```json
{
  "error": false,
  "code": 200,
  "message": "",
  "data": {
    "friend": { "userId": 42, "nickname": "수아", "profileImageUrl": null },
    "score": { "myWins": 2, "friendWins": 1, "draws": 1, "bothLose": 1 },
    "ongoing": [
      {
        "challengeId": 31,
        "status": "IN_PROGRESS",
        "sentByMe": true,
        "deadline": "2026-11-21 00:00:00",
        "myMission": "책 한 권 읽기",
        "friendMission": "러닝 5km",
        "bet": "커피 사기"
      },
      {
        "challengeId": 33,
        "status": "PENDING",
        "sentByMe": false,
        "deadline": "2026-11-23 00:00:00",
        "myMission": null,
        "friendMission": "물 2L 마시기",
        "bet": "밥 사기"
      }
    ]
  }
}
```

| 필드 | 타입 | null | 설명 |
|---|---|---|---|
| `friend.profileImageUrl` | String | ✓ | 프로필 없으면 null |
| `score.myWins` | Int | ✗ | 내 관점 결과가 `WIN` 인 건수 |
| `score.friendWins` | Int | ✗ | **친구 관점** 결과가 `WIN` 인 건수 |
| `score.draws` | Int | ✗ | `DRAW` 건수 |
| `score.bothLose` | Int | ✗ | `BOTH_LOSE` 건수 |
| `ongoing` | List | ✗ (빈 배열 가능) | `PENDING`(마감 미경과, `deadline > now`) + `IN_PROGRESS`. 정렬 `deadline ASC`(홈 진행 중과 동일 — 급한 순) |
| `ongoing[].status` | enum | ✗ | `PENDING` \| `IN_PROGRESS` — **닫힌 2값**(서버 쿼리가 이 두 상태만 싣는다). 앱이 enum 으로 받아도 된다. 다른 상태를 싣게 되면 그건 계약 변경이다 |
> 🔴 **폐기 (2026-11-18, group-challenge — 하위 호환 없음)**: `ongoing[]` 에 `participantCount`·**`myResponse`**(SIGNED|WAITING)가 추가됐고, 🔴 탭 목적지는 `sentByMe` 가 아니라 **`myResponse == WAITING` → 맹세, 그 외 상세**다(G27). 그룹에선 신청자가 아니어도 이미 서명했을 수 있다. 현행 정본은 [group-challenge 계약 §12](../group-challenge/api-contract.md). 아래는 이력이다.

| `ongoing[].sentByMe` | Boolean | ✗ **(항상 실림, 앱 DTO 기본값 금지)** | 내가 신청자(challenger)인가. 앱 탭 목적지: `PENDING && !sentByMe` → 수락 화면(Oath), 그 외 → 상세 (spec D5). `PENDING` 에서 *"보낸 도전장(친구 수락 대기)"* vs *"받은 도전장(내가 수락할 차례)"* 를 가른다 — 아래 미션 null 로 방향을 역산하지 않게 하려는 필드 |
| `ongoing[].deadline` | datetime | ✗ | 마감 시각. 카드는 이 값 기준 남은 시간만 그린다(홈 진행 중 카드와 동일). `challengeDate` 는 싣지 않는다(design: 화면 미사용) |
| `ongoing[].myMission` | String | ✓ | `PENDING` 이고 **내가 받은 쪽**(`sentByMe=false`)이면 내 미션은 수락 때 쓰므로 아직 null |
| `ongoing[].friendMission` | String | ✓ | `PENDING` 이고 **내가 보낸 쪽**(`sentByMe=true`)이면 친구 미션이 아직 null. `IN_PROGRESS` 면 두 미션 모두 non-null |

> 🔴 **스코어 4값은 서버 확정이다.** 앱은 이 값들로 다른 값(예: *"내 패"*, 합계, 승률)을 파생하지 않는다 — 필요하면 필드를 요청하라.
>
> 🔴 **불변식**: `myWins + friendWins + draws + bothLose == §2 목록의 전체 건수` (= 이 친구와의 `COMPLETED` 수, 기권 포함). 서버 테스트로 고정한다. `REJECTED`·`EXPIRED`·취소(물리 삭제)는 어느 쪽에도 없다.
>
> 🔴 **D3 표기와의 관계**: 큰 숫자 `myWins : friendWins`, 보조 줄 `draws`·`bothLose`. `BOTH_LOSE` 는 내 패이지만 친구 승이 아니라서 `friendWins` 에 들어가지 않는다.

> 🔴 **폐기 (2026-11-18, group-challenge — 하위 호환 없음)**: 스코어와 지난 목록 `myResult` 는 **쌍 결과**(G6 — 두 사람만 놓고 `decideAll` 재적용, 2명 판은 저장값)다. 대상은 둘 다 서명한 판. 지난 목록에 `participantCount` 추가. 현행 정본은 [group-challenge 계약 §12](../group-challenge/api-contract.md). 아래는 이력이다.

### 스코어 출처 (backend 결정 — 근거)

> 🔴 **⬇ 다음 문단의 `(challenger_id, result)` 표기 정정 (2026-11-17, V15)** — 두 컬럼이 사라졌다. 지금은 **신청자 참가자 행의 `(user_id, outcome)`** 으로 GROUP BY 하고 `ChallengeVerdict.resultOf` 로 역할 기준 결과를 되돌린 뒤 같은 `outcomeFor` 투영을 탄다. 스코어 값·불변식·wire 무변경(바이트 비교 동일, [group-challenge-schema](../group-challenge-schema/api-contract.md)).

**`challenges` 직접 집계**(`friend_records` 미사용). 이 친구와의 `COMPLETED` 를 `(challenger_id, result)` 로 GROUP BY 한 뒤, 각 그룹을 **`ChallengeVerdict.outcomeFor`** 로 내 관점·친구 관점에 투영해 센다. 판정·환산 규칙이 `ChallengeVerdict` 밖에 새로 생기지 않는다.

`friend_records` 를 쓰지 않는 이유:
1. **`losses` 가 `LOSE` 와 `BOTH_LOSE` 를 합쳐 센다** (`FriendRecord.applying` — 계약 challenge-result §3.4). `friendWins`/`bothLose` 를 갈라 내려면 `bothLose = (A→B).losses − (B→A).wins` 라는 **판정 규칙 밖의 파생식**이 필요하다 — spec T-B1 이 금지한 바로 그것.
2. **challenge-result(2026-08-25) 이전 판정분이 없다** — 그 전 `COMPLETED` 가 있으면 §2 목록(challenges 출처)과 합이 어긋나 불변식이 실데이터에서 깨진다.
3. 목록과 **같은 테이블·같은 술어**라 불변식이 구조로 성립하고, 테스트는 그 구조를 고정한다.

> 🔴 **⬇ 다음 줄 폐기 (2026-11-17, 결정 G14)** — `friend_records` 는 적재 중단 + 테이블 삭제(V15). 소비처는 원래 0 이었다([group-challenge-schema](../group-challenge-schema/api-contract.md)).
`friend_records` 는 그대로 쌓인다(랭킹 등 기존 소비처 무변경).

### 에러 Response
| code | 상황 | message |
|---|---|---|
| 705 | 접근 규칙 위반 (위 §접근 규칙 전부) | `친구를 찾을 수 없어요` |

> 705 인 이유(design 제안 채택): 화면 진입의 첫 조회가 실패하면 그릴 것이 없고 재시도해도 같다 — 스낵바(700)면 빈 화면에 스낵바만 남는다. 챌린지 상세의 *"챌린지를 찾을 수 없어요"* (`OneButtonDialogException`, 705)와 같은 성격이다.

---

## 2. GET `/api/v1/friends/{friendId}/challenges`

### Query Parameters
| 이름 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `nextChallengeId` | Long | (없음) | 직전 응답의 `nextChallengeId` 그대로. 없거나 빈 문자열이면 첫 페이지. **포함 경계** `id <= :nextChallengeId` |
| `size` | Int | 20 | 1~50. **범위 밖은 깎지 않고 거부**(700) — 알림 목록과 동일 |

### 성공 Response (HTTP 200)
```json
{
  "error": false,
  "code": 200,
  "message": "",
  "data": {
    "challenges": [
      {
        "challengeId": 19,
        "challengeDate": "2026-11-02",
        "myMission": "운동 1시간",
        "friendMission": "책 30페이지",
        "bet": "커피 사기",
        "myResult": "WIN"
      }
    ],
    "nextChallengeId": 12,
    "isPageEnd": false
  }
}
```

| 필드 | 타입 | null | 설명 |
|---|---|---|---|
| `challenges` | List | ✗ | `COMPLETED` 만. 정렬·커서 키 **`id DESC`** (ADR-0014 — `challengeDate`/`completedAt` 아님). 빈 배열 가능 |
| `challengeDate` | date | ✗ | 챌린지 날짜(= 마감일). **표시용이지 정렬 키가 아니다** — 목록이 이 값 순서가 아닐 수 있다(먼 날짜를 고르고 먼저 만든 챌린지, 기권) |
| `myMission` / `friendMission` | String | ✗ | `COMPLETED` 는 수락을 거쳤으므로 둘 다 non-null |
| `myResult` | enum | ✗ | 내 관점 결과 `WIN` \| `LOSE` \| `DRAW` \| `BOTH_LOSE` — 보관함·홈과 같은 `Outcome`. 🔴 `BOTH_LOSE` 와 `LOSE` 가 **별개 값**이라 화면이 구분할 수 있다(스코어 D3 와 같은 축). `LOSE` 로 접히지 않는다 |
| `nextChallengeId` | Long | ✓ | **다음 페이지 첫 항목의 id.** 끝이면 null |
| `isPageEnd` | Boolean | ✗ | 🔴 `isPageEnd == (nextChallengeId == null)` — 서버가 한 출처에서 만들고 테스트로 고정 |

**카드 DTO 결정**: 보관함 `ChallengeHistoryDto` 를 재사용하지 않고 **전용 DTO**. 보관함 카드에서 `opponentNickname` 을 뺀 6필드이고, 상대 미션 키 이름은 이 API 의 다른 필드(`friend`, `friendWins`)와 맞춰 `friendMission`. 값 산출 규칙(내 관점 분기·`outcomeFor`)은 보관함과 동일하다. 재사용하면 이 화면에서 매 카드 같은 닉네임이 실리는 의미 없는 필드가 계약에 남는다.

**`forfeited` 필드 — 삭제** (fr-design 확정: 지난 카드는 보관함 카드와 같은 문법이라 기권 표시가 없고, 기권 여부는 상세가 말한다). 기권 건도 `myResult` 는 정상 4값 중 하나로 나간다.

### 에러 Response
| code | 상황 | message |
|---|---|---|
| 705 | 접근 규칙 위반 | `친구를 찾을 수 없어요` |
| 700 | `nextChallengeId` 가 숫자가 아님 | `목록 위치가 올바르지 않아요` |
| 700 | `size` 가 숫자가 아니거나 1~50 밖 | `한 번에 받을 개수가 올바르지 않아요` |

### 모바일측 주의사항
- 멈춤 판단은 `isPageEnd`, 다음 요청엔 응답의 `nextChallengeId` 를 **그대로** — 목록 마지막 항목 id 를 꺼내 쓰지 않는다(값이 다르고, 쓰면 마지막 항목이 중복된다) (CLAUDE.md / ADR-0014).
- 스코어 표기 `myWins : friendWins` + 보조 줄(`draws`, `bothLose`). 앱이 4값으로 다른 값을 계산하지 않는다.
- 진행 중 카드의 방향은 `sentByMe` 로 — 미션 null 여부로 역산하지 않는다.
- 🔴 **앱은 error code 로 분기하지 않는다**(error 채널이 `onError: (String)` 뿐 — challenge-create 계약 선례). 그래서 화면 동작은 code 가 아니라 **실패한 시점**으로 정한다: §1·§2 **첫 조회 실패**는 code(705·700)·네트워크 오류와 무관하게 기존 Error 화면(메시지 그대로 + 다시 시도), §2 **다음 페이지 실패**는 스낵바. 서버가 705 를 보내는 것은 의미 보존이라 그대로 둔다 — 705 다이얼로그를 code 로 구분해 그리지 않는다.
- 빈 상태(D6) 판별 — ✅ **합의(fr-mobile 2026-11-16)**: *"§2 첫 페이지 `challenges` 가 빈 배열 **그리고** §1 `ongoing` 이 빈 배열"*. 스코어 4값을 더해 0 인지 보는 방식은 쓰지 않는다(앱의 파생 계산이 된다). 불변식상 두 판별은 같은 답이지만 목록 쪽이 화면에 실제로 그릴 것 기준이다.

### 백엔드측 주의사항
- 친구 상대 조회(스코어 집계·진행 중·목록)는 전용 읽기 포트 `FriendChallengeRepository` 뒤에 둔다 — 목록은 메서드 하나다. #4 그룹 챌린지 스키마 변경 시 구현만 바꾼다(`ChallengeRepository` 의 테스트 fake 7곳도 흔들리지 않는다).
- 정렬 검증 시드는 **id 순서와 `challengeDate` 순서를 갈라놓는다.**

---

## 협의 이력
| 일시 | 작성자 | 변경 |
|------|-------|------|
| 2026-11-16 | pm-lead | 초안. 사용자 협의 D1~D7(spec) 반영 |
| 2026-11-16 | backend-dev | negotiating 전환. (a) 엔드포인트 2개 유지 (b) 스코어 출처 = `challenges` 직접 집계 + `outcomeFor` 투영, `friend_records` 미사용 근거 3개 (c) 카드 전용 DTO 6필드, `myResult` = `Outcome` 4값 (d) `forfeited` 디자인 확인 중 (e) 에러 문구 확정. 접근 규칙 절 신설(정지 포함, 숫자 아닌 path 포함). 🔴 초안 버그 정정: `ongoing[].myMission` 도 nullable(내가 받은 `PENDING`) → `sentByMe` 추가. `size` 1~50 거부 규칙 명시 |
| 2026-11-16 | backend-dev | fr-design 회신 반영: `forfeited` 삭제 · §1 `ongoing[].challengeDate` 삭제(카드는 deadline 만) · 접근 규칙 위반 700 → **705**(진입 조회 실패는 그릴 것이 없다, 상세 *"챌린지를 찾을 수 없어요"* 선례). 진행 중 인증 pill 없음 확인(필드 추가 없음). fr-mobile 리뷰 반영: `sentByMe` non-null·앱 기본값 금지, `status` 닫힌 2값, D6 빈 상태 판별 합의. 705·challengeDate 삭제는 다음 행에서 fr-mobile 동의 |
| 2026-11-16 | backend-dev | **confirmed.** fr-mobile 이 705·`ongoing[].challengeDate` 삭제에 동의, fr-design 이 진행 중 필드·`forfeited` 삭제 확정. 모바일측 주의사항에 *"앱은 code 로 분기하지 않는다 — 첫 조회 실패 = Error 화면, 다음 페이지 실패 = 스낵바"* 한 줄 추가(pm 판정) |
