# API Contract — 마이페이지 (mypage)

- **feature-id**: mypage
- **상태**: ✅ **`confirmed`** — §1 은 2026-08-28 **v4 (2차 개정: 과거 하한 폐기)** + 🔴 **2026-11-16 v5 (귀속 월 개정: 월 경계·정렬 키 = `LEAST(challengeDate, completedAt 의 날짜)`, wire shape 무변경)** 가 현행.
  🔴 **wire shape 은 v3 와 동일하다** — 하한이 애초에 서버가 아니라 **앱이 걸던 규칙**이라
  서버 코드 변경이 0이고, `firstArchivedMonth` 의 **용도만 경계 → 빈 상태 판별로 좁아졌다**
- **소유**: backend-dev (archive-month-backend, 1차는 mypage-backend)
- **작성**: 2026-08-26 pm-lead (초안) → 2026-08-26 backend 구체화 → **2026-08-28 §1 전면 개정**
- **상위 spec**: [spec.md](./spec.md) — 🔴 맨 위 §후속 개정이 정본
- **변경 이력**: [change-log.md](./change-log.md)

## 요약 — 신규 2건 + 기존 1건 연동

| # | Method | Path | 인증 | 설명 | 상태 |
|---|---|---|---|---|---|
| 1 | GET | `/api/v1/challenges/history` | Bearer | 계약서 보관함 — **한 달치** 조회 | ✅ **v4** (2차 개정, shape 무변경) |
| 2 | DELETE | `/api/v1/users/me` | Bearer | 회원탈퇴 — 익명화+기록 보존+사진 삭제 | ✅ 확정 |
| 3 | DELETE | `/api/v1/auth/logout` | Bearer | 로그아웃 — 서버 구현·검증 완료, 앱 연동만 | ✅ 확정(기존) |

🔴 **§1 은 `confirmed` 계약의 개정이다.** 사용자 확정 사항(월 1칸 이동 · 빈 달 통과 · 첫 진입
이번 달 · 미래 달 금지)은 협상 대상이 아니었고, 그 위의 형태는 3자 협의로 정해졌다:
backend v2 초안(불리언 2개)을 design(§2.1.2·§7.1)·mobile 이 **같은 반례**로 기각 →
**절대값 `firstArchivedMonth: String?`** 으로 수렴. 양쪽이 요구한 shape 이 필드명까지 동일했고
그대로 구현·검증했다 ([backend-report.md](./backend-report.md)).

프로필 카드는 기존 `GET /record` + `GET /users/me` 재사용 — **계약 변경 0.**

시간 포맷은 프로젝트 규약 그대로 `yyyy-MM-dd HH:mm:ss`(날짜 전용 `yyyy-MM-dd`), 전부 KST
([ADR-0010](../../decisions/0010-datetime-model-localdatetime.md)). `T`·`Z`·offset·밀리초 없음.

---

## 1. 보관함 — `GET /api/v1/challenges/history` 🔴 **2026-08-28 월 단위 개정 (v2)**

> 🔴 **1차 확정(`전체 최신순 반환 + 클라 월 그룹핑`)을 폐기하고 월 단위 조회로 바꾼다.**
> 사용자 확정(2026-08-28, spec §후속 개정): **월 1칸씩 순차 이동, 빈 달도 건너뛰지 않는다,
> 첫 진입은 항상 이번 달, 미래 달로 가지 않는다.** 협상 대상이 아니다.
> 이력은 [change-log.md](./change-log.md) 참조.

> 🔴 **v5 귀속 월 개정 (2026-11-16, [challenge-deadline-date backend-report §후속](../challenge-deadline-date/backend-report.md))** — 한 챌린지가 어느 달 목록에 들어가는가(= **귀속 날짜**)는
> **`LEAST(challengeDate, completedAt 의 날짜)`** 다(KST 벽시계 그대로 — ADR-0010). 정상 판정은 `completedAt` 이 항상
> 마감 이후라 **`challengeDate` 의 달 그대로**(v4 와 같다), **기권은 기권한 달**이다. 계기: 마감을 3개월 뒤까지
> 고르게 되자 먼 날짜 챌린지를 기권한 기록이 **아직 오지 않은 마감 월**에 갇혀 최대 3개월 동안 보관함 어디에도
> 안 보였다. 🔴 **`completedAt` 단독이 아니다** — 월말(7/31 → 8/1 00:05 판정)이 8월로 새는 반례가 그대로 남는다.
> 응답 shape·필드·타입 변경 0. 기권 카드는 기권한 달 목록에 **마감일 `challengeDate`** 를 단 채 나온다(예: 11월 목록에
> `2027-02-05`) — 카드가 보여주는 것은 그 챌린지의 마감일이라 수용된 동작이다.

### 요청

```
GET /api/v1/challenges/history?month=2026-08
Authorization: Bearer {accessToken}
```

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| `month` | string `yyyy-MM` | ✗ | **서버 KST 이번 달** | 조회할 월. zero-padding 필수(`2026-8` 은 거부) |

🔴 **생략 가능한 것이 설계다 — 앱의 첫 진입은 파라미터 없이 부른다.** *"첫 진입은 항상 이번 달"*이
**기기 시계 계산 없이** 성립한다. 앱이 이번 달을 직접 만들어 보내면 상한(이번 달)과 하한이
**서로 다른 시계**에서 나오게 된다. 이 프로젝트는 이미 `DeadlineType`(챌린지 생성)에서
*"기기 시계 조작·타임존 불일치를 차단하고 마감 기준을 서버로 일원화"* 를 규약으로 정했고
(`KstDeadlineCalculator` KDoc), 같은 판단이 여기 걸린다.

`?month=` (빈 문자열)도 미지정과 같이 다룬다.

> 🔴 **폐기 (2026-11-18, group-challenge — 하위 호환 없음)**: 카드의 `opponentNickname`·`opponentMission` 은 **`others: [{nickname, mission}]`**(서명한 나머지, 1:1 = 1개)로 바뀌었다 — 카드 6필드. 현행 정본은 [group-challenge 계약 §11](../group-challenge/api-contract.md). 아래는 이력이다.

### 응답 — 성공

```json
{
  "error": false, "code": 200, "message": "",
  "data": {
    "month": "2026-08",
    "firstArchivedMonth": "2026-08",
    "histories": [
      {
        "challengeId": 42,
        "challengeDate": "2026-08-14",
        "opponentNickname": "준혁",
        "myMission": "헬스장 가기",
        "opponentMission": "금주",
        "bet": "치킨 한 마리",
        "myResult": "WIN"
      }
    ]
  }
}
```

| 필드 | 타입 | null | 설명 |
|---|---|---|---|
| `month` | string `yyyy-MM` | non-null | 실제로 조회한 월. 요청 값의 **에코** |
| `firstArchivedMonth` | string `yyyy-MM` | 🔴 **nullable** | 🔴 *(v5 개정)* **가장 이른 귀속 월** — `histories` 와 같은 식 `LEAST(challengeDate, completedAt 의 날짜)` 의 MIN 의 월(구: ~~가장 오래된 `COMPLETED` 기록의 `challengeDate` 월~~). **이번 달보다 뒤일 수 없다.** **기록 0건이면 `null`**. 🔴 **경계가 아니라 빈 상태 2종 판별 + 빈 달 고지 기준** |
| `histories` | array | non-null (**빌 수 있다**) | 그 달에 **귀속된** 카드 (v5 — 귀속 날짜 DESC, 같은 날 `id DESC`) |

⚠️ **`firstArchivedMonth` 가 `null` 이어도 키는 항상 실린다** — 이 프로젝트 Jackson 에
`@JsonInclude(NON_NULL)` 설정이 없다(실측, `WireShapeContractTest` KDoc). 원문 확인:
`{"data":{"month":"2026-08","firstArchivedMonth":null,"histories":[]},...}`.
`WireShapeContractTest` 가 이 원문을 고정한다 — 나중에 누가 전역 `NON_NULL` 을 켜면 키가 조용히
사라지고 **앱이 "기록 전무" 를 판정할 신호를 잃는데, 목록은 멀쩡히 `[]` 라 다른 단언은 못 잡는다.**

⚠️ SpringDoc 은 OpenAPI **3.1** 로 낸다 — nullable 은 `required` 배열에서 빠지는 것으로 표현된다
(실측: `required: ["histories", "month"]` — `firstArchivedMonth` 만 빠진다).

### 🔴 앱이 쓰는 두 경계 — **둘 다 서버 값이다. 앱은 기기 시계를 읽지 않는다**

| | 어디서 오나 | 앱의 계산 |
|---|---|---|
| **상한** (= 이번 달) | 🔴 **파라미터 없이 부른 첫 응답의 `month` 에코** | `canNext = 선택월 < 이번달` |
| **하한** | 🔴 **없다** | `canPrev` 는 **항상 true** — `<` 가 비활성되지 않는다 |

**왜 앱이 이번 달을 직접 계산하면 안 되나**: 기기 타임존이 KST 가 아니면 서버와 한 달 어긋나고,
하필 어긋나는 순간이 월말·월초 자정 근처다. 증상은 **`>` 가 잠긴 채 이번 달 기록이 안 보이는**
형태다. ADR-0010 이 프로젝트 전체를 KST 로 고정했지만 **사용자 기기 시계는 그 규약 밖**이다.
`DeadlineType` 이 *"기기 시계 조작·타임존 불일치를 차단하고 마감 기준을 서버로 일원화"* 한 것과
같은 판단이며, `month` 를 optional 로 둔 것이 그 실행 수단이다.

**`month` 에코의 두 번째 일 — 응답 경합 방어**: 빈 달을 건너뛰지 않는 확정 때문에 **화살표
연타가 정상 사용**이고 따라서 요청 겹침도 정상이다. 늦게 도착한 옛 응답이 현재 월 표시 아래
다른 달 카드를 그리는 것을 앱이 이 값으로 막는다(`flatMapLatest` + 에코 대조). 1차(1회 조회)에는
없던 표면이다.

### 🔴 하한이 **절대값**인 것이 결정이다 — `hasPrevious`/`hasNext` 불리언은 기각됐다

> 🔴 **[폐기 2026-08-28(2차) — 이 절의 "하한 = 최초 기록월"을 따르지 마라. 🔴 하한 자체가 없다.]**
> 아래 **불리언 기각 논거는 그대로 유효**하다(절대값이어야 한다는 것 — 그리고 `firstArchivedMonth`
> 가 살아남은 이유이기도 하다). 무효가 된 것은 *`<` 를 막는다*는 것뿐이다 — 살아남은 것과 죽은
> 것이 한 절에 섞여 있으므로 둘 다 표시한다.

~~**하한 자체는 "최초 `COMPLETED` 기록의 월"** 이다~~ (후보 ① 무한 ② 가입월 ③ 최초 기록월 중 ③):

- ~~하한의 목적은 *"확정적으로 빈 달의 사막으로 걸어 들어가지 않게 한다"* 이다. ③ 아래의 모든
  달은 **0건인 것이 보장**된다. ②(가입월)는 가입~첫 기록 사이의 빈 달을 열어 두는데 그것도
  보장된 사막이라 목적을 절반만 이룬다.~~
- ~~①(무한)은 화살표가 영원히 살아 있어 사용자가 *"더 뒤에 있나"* 를 확인할 방법이 없다.
  🔴 **보관함은 *"이게 네 기록 전부다"* 라고 주장하는 화면**인데(design §2.5.4.2), 하한이 없으면
  **화면이 그 주장을 할 수 없다.**~~
  → 🔴 **이 논거가 2차 개정의 직접 대상이다.** 사용자가 그 주장보다 **"화면이 반응한다"** 를
  우선했다 — 실기에서 기록이 전부 이번 달이라 **하한 = 상한 = 이번 달**이 되어 양쪽 화살표가
  동시에 죽었고, 카드는 보이는데 아무것도 안 움직여 **"고장"으로 읽혔다.** 설계도 계약도 정확히
  동작했지만 **그 정확함이 신규 사용자에게 고장으로 보였다.**
- 🔴 **정정 (2026-11-16, [challenge-deadline-date backend-report §후속](../challenge-deadline-date/backend-report.md))**: 아래 *"과거로 밀리지 않는다"* 는 **더는 단정할 수 없다.** v5 이후 이 값은 귀속 날짜의 MIN 이라 **오늘을
  넘지는 않지만**, 기권이 최소값을 만든 직후 판정 배치 전이던 이른 날짜 챌린지가 확정되면 **드물게 내려간다**(평소 자정~00:05,
  서버 정지 시 그만큼). 빈 달 고지가 그때 한 번 바뀔 수 있다.
- ~~✅ **살아남음**: `challengeDate` 가 소급 생성되지 않아 **값이 과거로 밀리지 않는다**는 성질은
  그대로다.~~ 이제 경계가 아니라 **빈 달 고지 기준**의 안정성을 보장한다 — 고지 문구가 세션 중에
  흔들리면 안 된다.
- ✅ **살아남음(용도만 이동)**: `firstArchivedMonth` 가 **`COMPLETED` 만** 세고 남의 챌린지를
  세지 않는다는 규칙은 그대로다 — 이제 하한이 아니라 **빈 상태 2종 판별**에 쓰인다.

### 🔴 과거 하한 **폐기** — `<` 는 항상 활성 (2026-08-28 2차 확정)

```
canPrev = 항상 true      // 어느 과거 달이든 열린다
canNext = 선택월 < 이번달  // 상한만 남는다
```

🔴 **서버 코드 변경이 0이다.** 이 엔드포인트는 **애초에 하한을 강제한 적이 없다** — 거부하는
것은 **미래 달 하나뿐**이고 과거는 어느 달이든 빈 목록으로 정상 응답해 왔다(v3 계약 문면:
*"하한보다 이전 달은 에러가 아니다"*). 하한은 처음부터 **앱이 `firstArchivedMonth` 로 스스로
걸던 규칙**이라, 그 규칙을 앱에서 걷어내는 것으로 개정이 끝난다.

**`가입월` 안은 검토 후 폐기됐다** (pm-lead 초기 선호 → 철회). 논리는 참이었다 — 챌린지 생성엔
인증이 필요하고 `challengeDate` ∈ {오늘, 내일}(*당시 사실 — 2026-11-16 이후 오늘~3개월*)이라 `challengeDate >= created_at` 이 구조적으로
성립하므로, 가입월은 상한과 **같은 구조의 데이터 사실**이다. 🔴 **그런데 이번 사고를 못 고친다:**

| 계정 (실기 DB 실측) | 가입월 | 기록 | 가입월 안 | 무제한 안 |
|---|---|---|---|---|
| 이우건 | 2026-05 | 2026-08 전부 | ✅ | ✅ |
| 테스터1·2·3 | **2026-08** | 2026-08 전부 | 🔴 **양쪽 비활성 유지** | ✅ |

가입 첫 달 사용자는 정의상 `가입월 = 이번 달` 이라 **하한 = 상한**이 되어 신고된 증상이 그대로
재현된다. **가입월 안은 계정이 오래됐을수록 잘 듣고 신규일수록 안 듣는데**, spec 이 이 문제를
*"신규 서비스에서 가장 흔한 초기 상태"* 로 규정했다 — **문제가 가장 자주 나는 집합에서 해법이
가장 약하다.** backend·mobile·design 이 독립적으로 같은 실측에 도달했다.

🔴 **여기서 배운 것**: *"대칭성은 **이 경계가 참인가**를 증명하지 **경계를 두는 것이 바람직한가**를
증명하지 않는다."* 가입월이 유효한 경계라는 것과 그 경계가 쓸모 있다는 것은 다른 명제다.

⚠️ **감수하는 것**: 이론상 끝없이 과거로 갈 수 있다. 실사용 유인이 없고 각 화면이 빈 달로
일관되므로 수용한다(spec 명시).

🔴 **형태를 정한 것은 연타다.** v2 초안은 `hasPrevious`/`hasNext` 불리언 2개였고,
archive-month-design(§2.1.2)·archive-month-mobile 이 **같은 반례**로 기각했다. 확정 사항 둘이
맞물려 상대 불리언을 구현 불가능하게 만든다 — 사용자 확정 *"빈 달도 건너뛰지 않는다"* 때문에
**연타가 정상 사용**이고, design §2.5.4.3-① 때문에 **월 전환 중에도 화살표는 계속 눌려야 한다**
(응답을 기다리며 입력을 잠그면 *"하나씩 지나간다"* 가 매 칸 네트워크 왕복만큼 느려져 사실상
불가능해진다). 불리언은 **그 달의 응답이 와야** 그 달의 경계를 안다:

```
하한 5월, 사용자는 6월
  탭 ①  →  5월 요청 (in flight). 5월이 하한인지 아직 모른다
  탭 ②  →  🔴 4월. 존재할 수 없는 달에 사용자가 서 있다
  (4월 응답) →  hasPrevious=false 로 그제서야 "여기가 끝"
```

**경계를 넘은 뒤에 경계를 통보받는다** — 하한을 만든 목적 자체를 한 탭 늦게 이행한다.
대칭으로 `>` 연타는 **미래 달 요청 → code 700** 을 만들어 **정상 조작이 오류 화면**이 된다.
절대값이면 `canPrev` 가 **왕복 없이 아무 달에서나** 계산돼 그 탭이 애초에 거부된다.

⚠️ **초안이 이걸 놓친 이유를 기록해 둔다** — backend 는 *"불리언이 신호가 하나라 더 적다"* 고
봤는데, `result`+`myResult` 처럼 **두 표현이 경쟁하는** 경우와 혼동한 것이다. 여기서 불리언은
절대값의 **손실 있는 투영**이지 더 적은 신호가 아니다. 절대값 하나만 주므로 경쟁하는 신호도
없다. (design 은 `earliestMonth` 를 **별도 필드로 추가하지 말라**고 명시했다 —
`firstArchivedMonth` 가 곧 그 값이다.)

#### 🔴 불리언을 **남겨 두는** 안(병존)도 검토했고 기각됐다 — 되살리려는 사람이 먼저 읽을 것

한때 *"이미 검증됐으니 불리언을 남기고 `firstArchivedMonth` 만 추가하자"* 는 안이 있었다.
근거는 *"안 읽는 필드의 비용은 0"* 이었는데 **그게 틀렸다. 비용이 네 종류다** (pm-lead 정리):

1. **계약 표면에 남는다** — 이 문서가 설명해야 할 필드가 는다.
2. **어긋남 고정 테스트가 필요해진다** — 같은 사실의 두 표현이라 기록 0건·하한 월 자신·경계 월에서
   갈리지 않는지 서버가 증명해야 한다.
3. **앱이 *"왜 이 필드를 버리는지"* 를 문서로 남겨야 한다** — 안 읽는 필드는 그 자체로 설명 부채다.
4. 🔴 **다음 사람이 되살릴 유혹을 받는다** — *"안 쓰는 필드가 있네"* 로 시작해서 위 연타 반례를
   다시 밟는다.

🔴 **이 논거는 합의와 무관하게 선다.** *"design·mobile 이 둘 다 반대했다"* 는 사실도 맞지만,
그건 사람이 바뀌면 약해진다. **안 읽는 필드에 네 종류의 비용이 있다**는 것이 더 오래 버티는 근거다.
그래서 이 절을 지우지 말고, `hasPrevious` 를 다시 넣고 싶어진 사람이 여기부터 읽게 하라.

> 🔴 **정정 (2026-11-16, [challenge-deadline-date backend-report §후속](../challenge-deadline-date/backend-report.md))** — 아래 근거 문장은 **거짓이 됐다**(마감 최대 3개월 + 기권은 마감 전 `COMPLETED` → `challengeDate` 가 미래인
> `COMPLETED` 가 생긴다). 결론(*"미래 달에는 카드가 존재할 수 없다"*)은 **v5 귀속 날짜로 다시 참이다** — 귀속 날짜 ≤ `completedAt` 의 날짜 ≤ 오늘.

🔴 **상한이 이번 달인 것은 UI 규칙이 아니라 데이터 사실이다.** ~~`challengeDate` 는 생성 시점의
오늘 또는 내일이고(`DeadlineType`), `deadline` 은 그 날의 끝이며, `COMPLETED` 는 마감이 지나야
되는 상태다 — 따라서 **`COMPLETED` 인 챌린지의 `challengeDate` 는 항상 오늘 이하**이고~~ 귀속 날짜는
`completedAt`(판정·기권 시각)의 날짜 이하라 **항상 오늘 이하**이고, 미래
달에는 카드가 **존재할 수 없다.**

### 빈 달 — `histories: []` 로 정상 응답

별도 표현(null · 전용 플래그)을 만들지 않는다. 이 feature 는 *"한 신호가 두 사건을 나른다"*
는 사고를 이미 세 번 겪었고(design §2.5.4.2 표), 새로 하나 만들 이유가 없다.

🔴 **다만 빈 배열 하나로는 두 사실이 구분되지 않는다 — `firstArchivedMonth` 가 그 구분자다:**

| 응답 | 뜻 | 화면 |
|---|---|---|
| `histories=[]` + `firstArchivedMonth == null` | **기록이 하나도 없다** | 기록 전무 (design §2.5.1) — *"챌린지 만들기"* CTA **있음** |
| `histories=[]` + `firstArchivedMonth != null` | **이 달만 비었다** | 빈 달 (design §2.5.1a) — CTA **없음** |

🔴 **이 판정이 `firstArchivedMonth` 의 유일한 용도다** — 경계로 쓰지 않는다(§하한 폐기 참조).

🔴 **후자에 CTA 를 띄우면 안 된다** — 기록을 찾는 중인 사용자를 **보관함 밖으로 내보낸다.**

### 실패 응답

| code | HTTP | 언제 | message |
|---|---|---|---|
| 700 | **200** | 미래 달 요청 (`?month=2026-09`, 오늘이 8월) | `"아직 오지 않은 달이에요"` |
| 700 | **200** | 형식 오류 (`2026-8` · `2026-08-24` · 임의 문자열) | `"조회할 월 형식이 올바르지 않아요"` |
| 401 | 401 | 토큰 없음/만료 | 기존 흐름 그대로 |

- **미래 달은 정상 경로에서 발생하지 않는다** — 앱은 첫 응답의 `month` 에코를 상한으로 삼아
  `>` 를 비활성화한다. 계약 위반에 대한 **안전망**이다. (v2 초안의 `hasNext` 였다면 연타 중에
  실제로 발생해 *"정상 조작이 오류 화면"* 이 됐다 — 절대값 채택 사유 중 하나다.)
- 🔴 **조용히 이번 달로 clamp 하지 않는다.** clamp 하면 응답의 `month` 에코가 요청과 달라져
  **앱 화면의 월 표시와 카드 내용이 어긋난다.**
- 🔴 **어느 과거 달도 에러가 아니다** — `histories: []` 로 정상 응답하고 `firstArchivedMonth` 는
  평소와 같은 값이 실린다(사용자 전역 값이라 요청 월과 무관하다). 하한이 폐기되면서 이건
  **예외 경로가 아니라 정상 경로의 주력 동작**이 됐다 — 앱이 계속 뒤로 가면 서버는 매번 이 응답을 낸다.
  미래와 비대칭인 이유: **미래는 데이터가 존재할 수 없는 구간(좌표계 밖)** 이고,
  **과거는 존재할 수 있었지만 없는 구간(정상적인 빈 달)** 이다. 앱은 절대값 덕에 애초에
  여기까지 오지 않지만 안전망으로 유지한다.
- ⚠️ **형식 오류가 HTTP 500 이 아닌 것이 의도된 구현이다.** `@RequestParam month: YearMonth?` 로
  선언하면 Spring 이 `MethodArgumentTypeMismatchException` 을 던지는데
  `GlobalExceptionHandler` 에 그 핸들러가 **없어서** `handleUncaught` → **HTTP 500** 이 나간다.
  클라이언트가 잘못 보낸 쿼리 파라미터 하나가 서버 장애로 보고되는 것을 막으려고 문자열로
  받아 컨트롤러에서 파싱한다 (ADR-0002: 5xx 는 인프라 장애 전용). 전역 핸들러를 추가하면
  **다른 모든 엔드포인트의 타입 불일치 응답까지 바뀌므로** 이 개정이 열 범위가 아니다.

> 🔴 **폐기 (2026-11-18, group-challenge — 하위 호환 없음)**: 7필드 → **6필드**(`opponent*` 두 칸 → `others[]`). `myResult` 는 판정이 저장한 내 `outcome` 이다(`outcomeFor` 는 삭제됐다). 현행 정본은 [group-challenge 계약 §11](../group-challenge/api-contract.md). 아래는 이력이다.

### 카드 7필드 — **1차에서 하나도 바뀌지 않았다**

🔴 필드 7개가 전부이고 전부 non-null 이다 (design §7-④). 넣지 않은 것 둘:

- **역할 기준 `result` 원본을 넣지 않는다.** `/challenges/active` 는 `result` + `myResult` 를
  둘 다 주지만 여기는 `myResult` 뿐이다. 카드는 *"내가 이겼나"* 만 그리는데 **둘 다 내려가면
  앱이 어느 쪽을 믿을지 고르게 되고, 그 선택이 화면마다 갈린다.** `Outcome` 에 `BOTH_LOSE` 가
  이미 있어 "양쪽 다 졌다" 도 `myResult` 만으로 표현된다.
- **인증 상태 2필드를 넣지 않는다.** 판정 규칙상 4개 결과가 양측 인증 상태를 **유일하게
  결정**한다(승=나만 인증 / 패=상대만 / 무=양쪽 / 양패=양쪽 미인증). 즉 결과 하나가 인증
  상태 두 개의 정보를 전부 담고 있어 **정보량이 0**이다.
- **탈퇴 여부 플래그(`isWithdrawn`)도 없다** — design 이 명시적으로 거부했다(증거 보존 화면에서
  *"이 기록은 무효"* 로 읽힌다). 탈퇴자는 `opponentNickname = "탈퇴한 사용자"` 로 non-null 이다.

그 외 유지되는 것:

- 🔴 **v5 개정 (2026-11-16, [challenge-deadline-date backend-report §후속](../challenge-deadline-date/backend-report.md))**: 월 경계·정렬 키는 **귀속 날짜 `LEAST(challengeDate, completedAt 의 날짜)`** 다(구: ~~`challengeDate`~~).
  정상 판정에선 `challengeDate` 와 같으므로 아래 *"`completed_at` 이 아니다"* 의 반례는 그대로 유효하다 — 기권만 기권한 날로 간다.
  범위와 정렬이 **같은 식**이다(갈라지면 월 표시와 목록 순서가 다른 축을 따른다).
- ~~**월 경계·정렬 키는 `challengeDate`**~~ — `completed_at` (단독)이 아니다. 판정이 **자정 직후 배치**라
  7월 31일 챌린지의 `completed_at` 은 8월 1일 00:05 다. `completed_at` 으로 자르면 **7월 마지막
  날 챌린지가 8월 응답에 들어가서**, 카드에 적힌 날짜(7/31)와 화면 상단의 월 표시(8월)가
  한 화면에서 서로 다른 말을 한다. 홈 피드가 `completed_at DESC` 인 건 *"판정이 방금 났다"* 를
  보여주는 다른 목적이다.
- **2차 정렬 키 `id DESC`** — 같은 날 여러 건이 가능하고, 동률 순서가 흔들리면 같은 목록을 두 번
  불러올 때 카드 순서가 바뀐다.
- **대상 상태는 `COMPLETED` 만. `EXPIRED` 제외** (design §2.5.3). `EXPIRED` 는 *"성립조차 못 한
  신청"* 이라 계약서·서명·사진·결과가 **전부 없다** — 증거가 0인 카드다.
- **`myResult` 는 서버가 뒤집어 준다** (`ChallengeVerdict.outcomeFor`). 앱은 *"내가 challenger
  인가"* 를 알 필요가 없다. `BOTH_LOSE` 는 `LOSE` 로 접지 않고 그대로 내려간다.
- **월 범위는 반개구간** `[해당 월 1일, 다음 달 1일)`. 말일 계산이 없어 2월·윤년 분기가 생길
  자리가 아예 없다.
- 카드 탭 → 기존 `GET /challenges/{id}` 로 상세 진입. 기한 없이 열린다 — **신규 API 불필요.**

### 🔴 폐기 — 페이지네이션 논거 전체

> 🔴 **⬇ 아래 괄호의 상한 근거 폐기 (2026-11-17, 결정 G12)** — *"같은 상대와는 하루 한 판"* 이 더는 참이 아니다(같은 친구·같은 날짜로 여러 판 허용, [group-challenge-schema](../group-challenge-schema/api-contract.md)). 한 달치 카드 수는 이제 사용자 행동에만 묶인다. 월 단위 결론은 유지하되 규모 신호가 오면 재검토 — 서버 `ChallengeRepository.findCompletedHistoryByUserInMonth` KDoc 에 같은 경고가 있다.

1차는 *"보관함이 프로젝트 최초의 무한히 자라는 목록"* 이라 페이지네이션 도입 1순위로 백로그에
올렸다. **월 단위가 되면서 그 전제가 사라졌다** — 한 응답의 상한이 한 달치로 고정된다(같은
상대와는 하루 한 판이 상한이고, 한 달에 담기는 카드 수는 사실상 유계다).

다른 엔드포인트의 페이지네이션 통일 논의는 그대로 남지만 **보관함은 그 목록에서 빠진다.**
→ §5 백로그 항목 정정 대상.

### 🔴 함께 폐기되는 1차 근거 2개 (기록용)

1. *"월 이동 UI 는 빈 월을 계속 만나게 하는 UI다"* → **사용자가 그 동작을 선택했다.** 대신
   빈 달 화면이 자주 보이므로 **빈 달 표시의 완성도가 중요해진다**(design 소관).
2. *"최신순 전체 목록은 첫 화면 최상단이 가장 최근 종료 건이라 spec 수용 기준이 아무 조작 없이
   충족된다"* → **이번 달에 기록이 없으면 깨진다.** pm-lead 판정: 도달 경로가 존재하고 조작이
   1~2회면 충족으로 본다(spec §후속 개정).

---

## 2. 회원탈퇴 — `DELETE /api/v1/users/me` ✅ 확정

### 요청

```
DELETE /api/v1/users/me
Authorization: Bearer {accessToken}
```
body 없음.

### 응답 — 성공

```json
{ "error": false, "code": 200, "message": "" }
```

🔴 **`data` 키가 없다.** `DELETE /auth/logout`·`PUT /users/me/fcm-token` 과 같은 shape 이며
`WireShapeContractTest` 가 고정한다. non-nullable 로 선언하면 `MissingFieldException`.

### 응답 — 실패

| code | HTTP | 언제 | 앱 처리 |
|---|---|---|---|
| 701 | 200 | 카카오 연결 해제(unlink) 실패 | 다이얼로그. *"일시적인 문제로 탈퇴하지 못했어요. 잠시 후 다시 시도해주세요"* — **재시도 가능** |
| 401 | 401 | 토큰 없음/만료 | 기존 흐름 그대로 |

🔴 **탈퇴는 로그아웃과 달리 "언제나 성공" 이 아니다.** 로그아웃은 실패해도 클라이언트를
로그인 상태에 가두면 안 되므로 멱등 성공이지만, 탈퇴는 **카카오 연결 해제가 이행되지
않았는데 성공이라고 답하면 안 된다.**

### 멱등성

이미 탈퇴한 계정으로 다시 호출하면 **아무 것도 하지 않고 200**. (아래 토큰 항목 때문에
실제로 발생 가능한 경로다.)

### 서버가 하는 일 — 실행 순서

```
1. 카카오 unlink            ← 🔴 DB 보다 먼저
2. [한 트랜잭션] 사진 key 수집 → verifications.photo_url NULL
                            → friendships 물리 삭제 → users 익명화
3. [커밋 후] 인증 사진 파일 삭제
```

**왜 unlink 가 먼저인가**: DB 를 먼저 하고 unlink 가 실패하면 계정은 이미 되돌릴 수 없게
익명화됐는데 카카오 연결은 살아 있고, `kakao_id` 를 지워서 **재시도할 대상조차 잃는다**.
반대 순서면 카카오 연결만 끊기고 row 는 ACTIVE 로 남아, 재로그인 시 같은 row 로 돌아와
**다시 탈퇴를 누르면 된다.** 복구 가능한 쪽을 택했다.

### 익명화 범위 (spec 정책표 이행)

| 컬럼 | 값 |
|---|---|
| `kakao_id` | NULL |
| `nickname` | **"탈퇴한 사용자"** |
| `profile_image_url` / `phone_number` / `fcm_token` / `refresh_token_hash` | NULL |
| `phone_verified` | false |
| `status` | `DELETED` |

> 🔴 **⬇ 다음 목록의 `friend_records` 폐기 (2026-11-17, 결정 G14)** — 테이블째 삭제됐다(V15). 그리고 *"보낸 `PENDING` 삭제"* 는 이제 그 챌린지의 **계약서·참가자 행까지 함께** 지운다 — 이전에는 계약서 FK 에 걸려 탈퇴가 HTTP 500 이었다([group-challenge-schema](../group-challenge-schema/api-contract.md) §2).
보존: `challenges`(`PENDING` 제외 — 아래), `contracts`, `verifications` **row**, `user_stats`,
`friend_records`, `taunt_messages`.
삭제: `friendships` 전부 · **`notifications`(수신함) 전부** · 탈퇴자가 **보낸 `PENDING` 챌린지** ·
인증 사진 **파일** + `verifications.photo_url`(=key).

### 🔴 탈퇴자가 상대 화면에 어떻게 보이는가 — 타 응답 계약 변경 **0**

`nickname` 이 **non-null 을 유지**하므로 기존 응답이 하나도 깨지지 않는다. 실측 확인:

| 응답 | 탈퇴자 표현 | 계약 변경 |
|---|---|---|
| `GET /challenges/active` | `opponentNickname = "탈퇴한 사용자"` | 없음 |
| `GET /challenges/{id}` | `challenger/opponent.nickname = "탈퇴한 사용자"` | 없음 |
| `GET /challenges/history` | `opponentNickname = "탈퇴한 사용자"` | 없음 |
| `GET /rankings/losers` | **목록에서 사라짐** — 랭킹은 `friendships` JOIN 이고 그게 삭제된다 | 없음 |
| `GET /friends` | **목록에서 사라짐** — 같은 이유 | 없음 |

> 🔴 **폐기 (2026-11-18, group-challenge — 하위 호환 없음)**: `/verifications` 는 삭제됐다 — `photoDeleted` 는 상세 `participants[].verification.photoDeleted` 로 그대로 나간다. 현행 정본은 [group-challenge 계약 §2 · §6](../group-challenge/api-contract.md). 아래는 이력이다.

### 🔴 신규 계약 사실 — `GET /challenges/{id}/verifications` 에 필드 1개 추가

탈퇴자 쪽은 **`status = "VERIFIED"` 인데 `photoUrl = null`** 인 조합이 나온다.
row 는 보존하되(그 사람이 그날 인증했다는 사실은 상대의 기록이다) 사진 파일과 key 만 지우기
때문이다. 지금까지 서버가 만들지 않던 조합이다.

**`photoUrl == null` 만으로는 부족하다** — 그 자리는 앱에서 이미 *"인증은 됐는데 URL 이 없는
비정상"* 이라는 **다른 뜻**으로 쓰이고 있다(`VerificationPhoto.kt` 실측:
`photoUrl == null -> PhotoMessage(LOAD_FAILED_TEXT)`). 삭제된 사진이 그 문구를 빌려 쓰면
(1) 영구 상태를 *"불러오지 못했어요"* 라는 일시적 실패의 어휘로 말하고,
(2) 🔴 **진짜 데이터 이상이 탈퇴자 뒤에 숨는다.**

→ **`photoDeleted: Boolean` 을 party 객체에 추가한다** (additive, non-null, 기본 false).
design §7-⑤ 요구이며 backend 가 실측 정정 후 채택했다.

```json
"challenger": {
  "userId": 7, "status": "VERIFIED", "photoUrl": null,
  "photoDeleted": true,
  "verifiedAt": "2026-08-12 21:30:00"
}
```

서버 판정: `status == VERIFIED && photoUrl == null && 그 사람이 탈퇴 상태`.

| status | photoUrl | photoDeleted | 앱 표시 |
|---|---|---|---|
| VERIFIED | non-null | false | 사진 |
| VERIFIED | null | **true** | **"탈퇴한 사용자의 사진은 삭제됐어요"** — 재시도 버튼 없음 |
| VERIFIED | null | false | 기존 그대로 (진짜 데이터 이상) |
| PENDING / FAILED | null | false | 기존 그대로 |

🔴 **`isWithdrawn` 이 아니라 `photoDeleted` 인 것이 의도다.** 앱이 *"왜"* 가 아니라
*"뭘 그릴지"* 만 받게 한다 — design 이 보관함 카드에서 `isWithdrawn` 을 **명시적으로 거부**한
이유(받으면 특별 표시를 넣게 되고, 증거 보존 화면에서 그건 *"이 기록은 무효"* 로 읽힌다)가
여기도 그대로 걸린다. `photoDeleted` 는 사진 자리 하나만 바꾸고 다른 데 쓸 수 없다.

⚠️ **challenge-verification 의 confirmed 계약 변경(additive)** — 그쪽 `change-log.md` 등재 대상.

사진 직접 요청 `GET /challenges/{id}/photos/{party}` 는 **HTTP 404** 다.
기존 404(아직 인증 안 함 / 챌린지 없음)와 **구분되지 않는다** — 구분할 필요가 없다는 것이
결정이다. 앱은 위 `photoDeleted` 로 이미 알 수 있으므로 사진 요청 자체를 하지 않는 것이
정상 경로이고, 404 는 그 뒤의 안전망이다.

### 🔴 `GET /users/me` — shape 은 그대로, **동작이 바뀐다**

**탈퇴한 계정이 부르면 401 이다.**

탈퇴 시 `kakao_id` 를 NULL 로 만드는데 `UserInfoData.kakaoId` 는 non-null 계약이다.
nullable 로 바꾸면 모바일 wire 계약이 깨지고(kotlinx.serialization 이 터진다), `0L` 로 채우면
거짓말이므로 **탈퇴자를 401 로 답한다.**

이건 새 규칙이 아니라 **원래 문서화돼 있던 동작의 유지**다 — `UserService.getMe` 의 KDoc 이
원래 *"토큰의 userId 가 DB 에 없으면(회원탈퇴/삭제) 401"* 이었다. **탈퇴가 row 를 지운다는
전제**였고 이번에 그 전제가 바뀌었으므로(row 를 남긴다) status 검사를 더해야 같은 답이 나온다.

부수 효과로 아래 "access token 1시간 잔존" 구멍이 **이 엔드포인트 하나에서는 닫힌다.**

### 토큰 처리 — ⚠️ 정직하게 적는다

- **`refresh_token_hash` 는 즉시 NULL** → 재발급 불가. `POST /auth/refresh` 는 401.
- ⚠️ **access token 은 남은 유효기간(최대 1시간, `jwt.access-token-expiration-ms=3600000`)
  동안 형식상 유효하다.** `JwtAuthenticationFilter` 가 요청마다 계정 상태를 다시 조회하지
  않기 때문이다 (그렇게 하려면 **모든 인증 요청에 DB 조회가 1회씩 붙는다** — 전역 성능·회귀
  비용이 커서 이번 범위에 넣지 않았다).
  - 예외: **`GET /users/me` 는 401 이다** (위 항목). `DELETE /users/me`(탈퇴 재호출)는
    멱등 200 이다. 그 외 엔드포인트는 열려 있다.
- 따라서 **앱은 탈퇴 성공 즉시 로컬 토큰·캐시를 삭제하고 로그인 화면으로 보낸다.**
  실사용 경로에서 그 1시간이 노출되지 않는 것은 **앱의 이 동작이 보장**한다.
- 백로그 등재 대상 (§5 참조).

### 진행 중 챌린지 — **막지 않는다. 자연 판정.** ✅ 확정

탈퇴자는 로그인이 불가능하므로 인증을 올릴 수 없고, 자정 배치가 **기존 판정 규칙 그대로**
처리한다(상대만 인증 → 상대 승 / 양쪽 미인증 → 양패). 탈퇴 시점에 즉시 포기 처리하면
**판정 규칙의 사본이 하나 더 생긴다** — 그게 나중에 본 규칙과 갈린다.

### ✅ `PENDING` 챌린지 — **보낸 것은 삭제, 받은 것은 방치** (pm-lead 확정)

탈퇴자가 **보낸 채 아직 수락되지 않은** 도전장이 남으면, 상대가 그걸 수락해 **탈퇴자와의
챌린지를 새로 시작**할 수 있다. 시작하자마자 탈퇴자는 인증 불가라 **결과가 이미 정해진**
챌린지다.

- 탈퇴자가 **challenger** 인 `PENDING` → **물리 삭제.** `PENDING` 에는 계약서·서명·사진·결과가
  하나도 없어 **보존할 증거가 0** 이고, 처리가 **챌린저가 직접 취소한 것과 정확히 같다**
  (`ChallengeRepository.deleteById` 가 이미 그 용도다).
- 탈퇴자가 **opponent** 인 `PENDING` → **그대로 둔다.** 수락될 수 없으므로 자연 만료된다.

🔴 **`IN_PROGRESS` / `COMPLETED` 는 삭제 대상이 아니다.** 그건 증거가 있는 챌린지이고
"자연 판정" 정책이 적용된다.

⚠️ **모바일에 걸리는 지점**: 상대에게 이미 발송된 `CHALLENGE_REQUEST` 알림 row 는 **상대
것이라 보존**되는데 그 챌린지는 사라진다. 즉 **상대가 그 알림을 탭하면 없는 챌린지로
딥링크한다.** 서버는 `GET /challenges/{id}` 에 **code=705 `"챌린지를 찾을 수 없어요"`** 로
답한다 — 이미 설계된 정상 경로라 서버가 새로 할 일은 없다. push-deeplink 쪽에서 그 코드를
무난히 그리는지만 확인 대상.

### ✅ `notifications` — **삭제** (pm-lead 확정)

수신함은 **본인 전용 개인 데이터**라 *"양자 기록 보존"* 원칙의 대상이 아니고 **개인정보 삭제
축**에 속한다. 아무도 읽을 수 없는 채로 *"누가 나에게 무엇을 했는지"* 를 담은 row 를 남길
이유가 없다.

(backend 는 *"남기는 쪽이 되돌릴 수 있다"* 를 근거로 보류를 제안했으나, pm-lead 판정은
**가역성 문제가 아니라 분류 문제**라는 것이었고 그쪽이 맞다.)

🔴 **상대의 `notifications` 는 건드리지 않는다** — 탈퇴자가 보낸 알림이라도 그건 **받은
사람의 데이터**다.

### ⚠️ 운영 전제 — `KAKAO_ADMIN_KEY`

카카오 unlink 는 **서비스 앱 어드민 키** 방식이다
(`POST https://kapi.kakao.com/v1/user/unlink`, `Authorization: KakaoAK {키}`,
body `target_id_type=user_id&target_id={kakaoId}` — 공식 문서 확인 완료).

사용자 access token 방식을 쓰지 않은 이유: **서버는 카카오 access token 을 저장하지 않는다**
(로그인 때 `/v2/user/me` 한 번 쓰고 버린다). 토큰 방식이면 앱이 탈퇴 시점에 카카오 토큰을
새로 받아 보내야 하고, 기기의 카카오 세션이 만료돼 있으면 **탈퇴 자체가 불가능**해진다.
admin key 는 `users.kakao_id` 만으로 동작한다.

🔴 **`KAKAO_ADMIN_KEY` 가 미설정이면 unlink 를 건너뛰고 DB 익명화만 수행한다**(WARN 로그
2회 — 기동 시 + 호출 시). 로컬 개발에서 탈퇴 플로우를 테스트할 수 있게 하기 위한 것이며
(`NotificationSenderConfig` 의 FCM 키 선례와 같은 판단), **운영 배포 전 필수 설정 항목이다.**
사용자가 카카오 콘솔에서 발급해야 한다 — 서버가 만들 수 없는 값이다.

---

## 3. 로그아웃 — `DELETE /api/v1/auth/logout` ✅ 확정 (기존)

서버 구현·검증 완료. 앱 연동만 남았다.

- **Bearer 필수.** `SecurityConfig` 의 `permitAll` 목록에 없고 `.anyRequest().authenticated()`
  에 걸린다. → `sendWithoutRequest` 술어를 줄일 때 **`/auth/kakao`·`/auth/refresh` 는 공개,
  `/auth/logout` 만 인증 필수**로 갈라야 한다.
- 응답: `BaseResponse` 3필드. **`data` 없음.**
- 서버 동작: `refresh_token_hash = NULL` + `fcm_token = NULL` 을 한 트랜잭션에.
  둘을 묶는 것이 설계 의도다 — 하나만 끊으면 *"로그아웃했는데 알림은 계속 온다"* 또는
  *"알림은 끊겼는데 세션은 살아 있다"* 가 남는다.
- **멱등.** 이미 로그아웃된 상태도, 해당 row 가 없어도 200. 재시도를 자유롭게 넣어도 된다.
- 호출 순서: `clearTokens` **앞**에 서버 호출.

### 🔴 `WWW-Authenticate` 실측 결과 (2026-08-26, 로컬 :8080) — **헤더 없음**

```
GET    /api/v1/challenges/active   -> HTTP 401 | WWW-Authenticate: (absent)
DELETE /api/v1/auth/logout         -> HTTP 401 | WWW-Authenticate: (absent)
GET    /api/v1/users/me            -> HTTP 401 | WWW-Authenticate: (absent)
```

토큰 미첨부와 쓰레기 토큰(`Bearer not.a.jwt`)의 응답이 **바이트 단위로 동일**하다.
401 body 는 `{"error":true,"code":401,"message":"토큰이 만료되었거나 유효하지 않습니다"}`.

코드 근거: `UnauthorizedEntryPoint` 가 status + JSON body 만 쓰고, `SecurityConfig` 가
`httpBasic` 을 disable 해서 Spring Security 쪽에도 그 헤더를 붙일 진입점이 없다.
**우연이 아니라 구조적으로 없다.**

#### ✅ 판정 — **헤더를 추가하지 않는다. 서버 변경 0건**

mobile 이 Ktor `MockEngine` 으로 프로덕션 인증 설정을 그대로 태운 특성화 테스트 9건
(Android/iOS 각각 9 tests / 0 failures)으로 답을 냈다. 결정적인 것:

> `401 에 WWW-Authenticate 헤더가 없어도 갱신이 시도된다` → **pass**

즉 지금 서버가 보내는 그 응답(헤더 없음)에도 `/auth/refresh` 가 나가고 토큰이 갱신된다.
코드 근거도 일치한다 — `ktor-client-auth 3.3.1` 의 `Auth.kt` `findProvider` 에
`authHeaders.isEmpty() && candidateProviders.size == 1 -> candidateProviders.first() to null`
분기가 있고, 이 앱은 프로바이더가 `bearer` **하나뿐**이라 이 분기를 탄다.

🔴 **다만 그 전제를 계약으로 기억해 둔다: 앱의 인증 프로바이더가 1개인 동안만 성립한다.**
프로바이더가 하나 더 붙으면 이 분기가 깨지고 그때는 서버가 헤더를 보내야 한다.
mobile 이 위 테스트 2건을 그 순간 빨갛게 터지도록 박제해 뒀다.

⚠️ RFC 9110 §15.5.2 는 401 에 `WWW-Authenticate` 를 MUST 로 요구하므로 **현재 서버는 규격
위반 상태로 남는다.** 지금 고치면 얻는 것 없이 모든 401 이 바뀌므로 백로그로 넘긴다.

#### ⚠️ 만료된 access token 으로 `/auth/logout` 을 부르면 — **401, 그리고 루프는 없다**

토큰 미첨부 · 쓰레기 토큰 · 만료 토큰의 응답이 **바이트 단위로 동일**하다(위 401 전문).
컨트롤러에 **도달조차 하지 않는다.**

루프가 안 생기는 이유: `/auth/refresh` 의 401 은 **결정적이고 영구적**이다 —
`refresh_token_hash` 가 NULL 이거나 불일치면 몇 번을 불러도 같은 401 이고, **서버가 나중에
성공시킬 여지가 0** 이라 "재시도하면 될지도" 가 성립하지 않는다.

🔴 **그리고 세션 만료 경로에서는 서버 logout 호출이 실패해도 안전하다.** logout 이 끊는 서버
상태는 `refresh_token_hash` 와 `fcm_token` 둘인데,
- 세션 만료 = `refresh_token_hash` 는 **이미 무효** — 첫 목적은 달성돼 있다.
- 남는 `fcm_token` 은 그대로여도 **그 계정 본인에게 가던 푸시가 계속 갈 뿐**이고, 재로그인하면
  같은 토큰이 재등록된다. **그 기기에서 다른 계정으로 로그인하는 경우**만 위험한데 그건
  `clearFcmTokenOwnedByOthers` 가 **등록 시점에** 막는다 (push-fcm 계약 §0.2 가 정확히
  *"logout 이 아예 호출되지 않는 경로"* 를 위해 만든 장치다).

→ 앱은 세션 만료 경로에서 서버 호출을 **건너뛰거나 실패를 삼켜도 된다.**

---

## 4. 인증 요약

| Path | 인증 |
|---|---|
| `GET /api/v1/challenges/history` | Bearer 필수 |
| `DELETE /api/v1/users/me` | Bearer 필수 |
| `DELETE /api/v1/auth/logout` | Bearer 필수 |

공개 엔드포인트 추가 **0건**.

## 5. 백로그로 넘기는 것

- **탈퇴 후 access token 1시간 잔존** — 요청마다 계정 상태를 확인하려면 전역 DB 조회가
  붙는다. 별도 결정 사안.
- ~~**페이지네이션 부재** — 보관함이 프로젝트에서 처음으로 "무한히 자라는 목록" 이 된다.~~
  🔴 **2026-08-28 철회.** 월 단위 조회가 되면서 보관함은 무한히 자라는 목록이 아니게 됐다
  (한 응답의 상한 = 한 달치). 전 엔드포인트 페이지네이션 통일 논의는 남지만 **보관함은 그
  1순위에서 빠진다.** §1 "폐기 — 페이지네이션 논거 전체" 참조.
- **`KAKAO_ADMIN_KEY` 운영 설정** — 배포 체크리스트.
- **`PhotoStorage.delete()` 호출부 0건 해소** — 이 feature 가 첫 호출부다. 백로그 항목 갱신.
- 🔴 **`MethodArgumentTypeMismatchException` 전역 핸들러 부재** — 지금은 타입 불일치가
  `handleUncaught` 로 떨어져 **HTTP 500 + code=500** 이 된다. 보관함은 문자열로 받아 우회했지만
  **다른 엔드포인트가 타입 있는 `@RequestParam`/`@PathVariable` 을 쓰면 같은 구멍이 열린다.**
  전역 핸들러 추가는 기존 모든 응답을 바꾸므로 별도 결정 사안이다.

## 협의 이력

| 일시 | 작성자 | 변경 |
|---|---|---|
| 2026-08-26 | pm-lead | 초안 — 신규 2 + 기존 1, 쟁점 골격 |
| 2026-08-26 | backend-dev | §2 탈퇴 전면 구체화(경로·shape·실행 순서·익명화 범위·타 응답 영향 실측·토큰 잔존 명시·오픈이슈 2건). §3 로그아웃 확정 + `WWW-Authenticate` 실측 등재(헤더 없음). §1 은 `challengeDate` 기준·페이지네이션 없음·`EXPIRED` 제외를 확정하고 조회 단위만 design 대기. 상태 `draft` → `negotiating` |
| 2026-08-26 | backend-dev | design.md §7 회신 반영 → **`confirmed`**. ① 조회 단위 = 전체+클라 월 그룹핑 확정 ④ 카드 필드 7개로 축소 — **역할 기준 `result` 제거**(둘 다 주면 앱이 어느 쪽을 믿을지 고르게 되고 화면마다 갈린다), 인증 상태 2필드 제외 ⑤ **`photoDeleted: Boolean` 신규**(design 요구를 backend 실측 정정 후 채택 — "재시도 버튼 영구 노출"은 발생하지 않으나 *진짜 데이터 이상이 탈퇴자 뒤에 숨는* 문제가 남아 채택). ⑥⑦⑧ 원안 유지. 구현 중 발생한 `GET /users/me` 동작 변화(탈퇴자 401) 등재 |
| **2026-08-28** | **backend-dev (archive-month-backend)** | 🔴 **§1 전면 개정 (v2) — `confirmed` → `negotiating`.** 사용자 확정으로 조회 단위가 **월 파라미터**로 뒤집혔다(spec §후속 개정). ① 요청 `?month=yyyy-MM`, **optional — 생략 시 서버 KST 이번 달**(앱이 기기 시계로 첫 달을 만들지 않게 하는 것이 목적. `DeadlineType` 선례) ② 응답에 `month` 에코 + `hasPrevious`/`hasNext` **3필드 신규** — 에코는 `<`/`>` 연타 시 **stale 응답 폐기용**(1차에 없던 표면) ③ **하한 = 최초 `COMPLETED` 기록의 월, 기록 0건이면 이번 달**(→ 양쪽 화살표 사망). 무한·가입월을 기각한 근거는 §1 참조 ④ **상한 = 이번 달은 데이터 사실**(`COMPLETED` 의 `challengeDate` 는 구조상 오늘 이하) ⑤ 미래 달·형식 오류 = **code 700, HTTP 200** — clamp 하지 않는다(에코와 요청이 어긋난다). 하한 아래는 **에러가 아니라 빈 달** ⑥ 빈 달 = `histories: []`, 전용 플래그 없음 — "이 달만 비었다" vs "기록 전무"는 화살표 2필드로 구분 ⑦ **카드 7필드는 하나도 안 바뀌었다**. `challengeDate` 축·`id DESC`·`EXPIRED` 제외·`myResult` 뒤집기 전부 유지 ⑧ 🔴 **페이지네이션 논거 전체 폐기** — 월 단위라 무한히 자라는 목록이 아니다. §5 백로그 항목 철회. 구현·실구동 검증 완료, design/mobile 회신 대기 |
| **2026-08-28** | **backend-dev (archive-month-backend)** | 🔴 **§1 v3 — 경계 신호를 불리언 2개 → 절대값 1개로. `negotiating` → `confirmed`.** archive-month-design(§2.1.2·§7.1)과 archive-month-mobile 이 **독립적으로 같은 반례**를 들고 v2 의 `hasPrevious`/`hasNext` 를 기각했고 **그쪽이 옳다**: 사용자 확정(*"빈 달도 건너뛰지 않는다"*) + design §2.5.4.3-①(*"월 전환 중에도 화살표는 계속 눌린다"*) 때문에 **연타가 정상 사용**인데, 상대 불리언은 **그 달의 응답이 와야** 그 달의 경계를 알려줘 **사용자가 하한을 넘어간 뒤에 하한을 통보받는다.** `>` 쪽은 한술 더 떠 **미래 달 요청 → code 700 → 정상 조작이 오류 화면**이 된다. ⚠️ **backend 초안의 오류를 기록해 둔다** — *"불리언이 신호가 하나라 더 적다"* 며 `result`+`myResult` 유추를 걸었는데, 불리언은 절대값의 **손실 있는 투영**이지 경쟁하는 두 표현이 아니다. 변경: `hasPrevious`/`hasNext` **삭제**, **`firstArchivedMonth: String? (yyyy-MM)` 신규** — 가장 오래된 `COMPLETED` 의 `challengeDate` 월, **사용자 전역**이라 요청 월과 무관하게 매 응답 동일, **기록 0건이면 `null`**(그게 곧 "기록 전무" 신호이자 CTA 유무를 가른다). 상한은 **첫 응답의 `month` 에코**로 앱이 알며 **앱은 기기 시계를 아예 읽지 않는다.** 하한 계산 규칙(`COMPLETED` 만·남의 챌린지 무시·과거로 안 밀림)과 나머지(`month` 에코, 반개구간, `id DESC`, `EXPIRED` 제외, 카드 7필드, 미래 달 700 안전망, 하한 아래는 빈 달)는 v2 그대로. design 은 별도 `earliestMonth` 필드를 **명시적으로 금지**했다(`firstArchivedMonth` 가 곧 그 값). ✅ design 이 자기 근거 하나(*"불리언은 빈 달 2종을 구분 못 한다"*)를 backend 지적으로 정정했고, 형태 판정은 연타 논거만으로 유지된다 |
| **2026-08-28** | **backend-dev (archive-month-backend)** | 🔴 **§1 v4 — 2차 개정: 과거 하한 폐기. wire shape 무변경.** 사용자 실기 확인 후 재확정(spec §후속 개정 "범위 경계" 행이 정본): **기록이 없어도 과거로 갈 수 있고 빈 달 화면을 보여준다.** 계기 — 실기에서 종료 기록이 전부 이번 달이라 **하한(최초 기록월) = 상한(이번 달)** 이 되어 양쪽 화살표가 동시에 죽었고, 카드는 보이는데 아무것도 안 움직여 **사용자가 "고장"으로 읽었다.** 🔴 설계도 계약도 정확히 동작했지만 **그 정확함이 신규 사용자에게 고장으로 보인 것**이다. 🔴 **서버 코드 변경 0** — 이 엔드포인트는 애초에 하한을 강제한 적이 없다(거부는 미래 달 하나뿐). 하한은 처음부터 **앱이 `firstArchivedMonth` 로 스스로 걸던 규칙**이라 앱에서 걷어내면 끝난다. ⚠️ **`가입월` 안은 검토 후 폐기** — pm-lead 초기 선호였고 논리는 참이었으나(`challengeDate >= created_at` 이 구조적으로 성립해 상한과 같은 데이터 사실) **이번 사고를 못 고친다**: 가입 첫 달 사용자는 `가입월 = 이번 달` 이라 하한 = 상한이 되어 증상이 재현된다. 실기 4계정 중 **3개**(테스터1·2·3)가 그 집합이고 backend·mobile·design 이 **독립적으로 같은 실측**에 도달했다. 🔴 여기서 배운 것: *"대칭성은 **이 경계가 참인가**를 증명하지 **경계를 두는 것이 바람직한가**를 증명하지 않는다."* 🔴 **`firstArchivedMonth` 존치** — pm-lead 가 *"안 읽는 필드 네 종류 비용"* 적용을 지시했으나 **적용 대상이 아니다: 여전히 읽힌다.** 하한 역할만 잃고 ① **빈 상태 2종 판별**(CTA 유무) ② design §2.5.1a-⑤ 의 **빈 달 고지**(*"첫 기록은 YYYY년 M월이에요"*) 두 용도가 남는다. 계약·KDoc 에 🔴 *"이 값으로 `<` 를 막지 마라"* 를 박고, 컨트롤러 테스트에 **하한 필드가 wire 에 되살아나면 실패**하는 단언을 넣었다. ⚠️ **1차 하한 논거는 폐기가 아니라 수단 변경이다** — *"보관함은 '이게 네 기록 전부다'라고 주장하는 화면"* 의 요구는 **차단이 아니라 주장할 수단**이었고 design 이 **차단 → 고지**로 옮겼다. 살아남은 것(불리언 기각·값이 과거로 안 밀림)과 죽은 것을 한 절에서 각각 표시했다. 감수: 이론상 무한 과거 — 실사용 유인이 없고 빈 달로 일관되므로 수용(spec 명시) |
| **2026-11-16** | **backend-dev (ddl-backend)** | 🔴 **§1 v5 — 귀속 월 개정. wire shape 무변경, `confirmed` 유지.** 사용자 결정(2026-11-16): 보관함 월 = **`LEAST(challenge_date, completed_at::date)`**. 계기 — challenge-deadline-date 로 마감이 최대 3개월이 되자 기권한 먼 날짜 챌린지가 아직 오지 않은 `challengeDate` 월에 갇혀 최대 3개월 동안 안 보였다(backend-dev 적발). 정상 판정은 결과가 v4 와 같고(월말 00:05 판정도 말일의 달), 기권은 기권한 달. 🔴 `completed_at` 단독은 월말 반례로 기각(pm 이 처음 그렇게 안내했다가 정정). 범위·정렬·`firstArchivedMonth`(MIN) 가 같은 식. 인라인 정정 6곳: 상태 줄 · §1 머리 · `firstArchivedMonth`/`histories` 필드 행 · *"과거로 밀리지 않는다"*(→ 드물게 내려감) · *"`challengeDate` 는 항상 오늘 이하"*(→ 귀속 날짜로 결론 재성립) · 월 경계·정렬 키 행. `가입월` 절의 `{오늘, 내일}` 은 당시 사실로 표시. 앱 영향 0(pm 확인: 응답 그대로 그리고 날짜로 그룹핑하지 않음). 고정: `ChallengeHistoryQueryIntegrationTest` 7건(두 축 분리 시드, 뮤테이션 5종 전부 검출) |
