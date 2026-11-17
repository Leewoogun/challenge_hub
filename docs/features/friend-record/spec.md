# 친구와의 전적 (friend-record)

- **feature-id**: friend-record
- **owner**: pm-lead
- **상태**: implemented (2026-11-17 — [summary.md](./summary.md))
- **생성**: 2026-11-16
- **이슈**: challenge-app #3

## 배경 / 문제

친구 목록은 이름만 보여 주고 누를 수 없다. *"이 친구한테 내가 몇 번 이겼지"* 는 이 앱이 쌓는 가장 자연스러운 이야깃거리인데 볼 곳이 없다. 데이터는 이미 있다 — `friend_records` 가 판정 때마다 **양방향으로** 쌓이고 있다(`ChallengeJudgementService.kt:180`, challenge-result 이후). 이번 feature 는 그것을 **읽는 첫 화면**이다.

## 확정된 결정 (2026-11-16 사용자 협의)

| # | 항목 | 결정 |
|---|---|---|
| D1 | 화면 형태 | **별도 화면** (바텀시트 아님) |
| D2 | 지난 챌린지 목록 | **포함** — 판정이 끝난(`COMPLETED`) 챌린지 |
| D3 | 전적 표기 | **큰 숫자 = `내 승 : 친구 승`**(맞대결 스코어). 무승부·둘 다 패배는 아래 작은 글씨로 **따로** — 예 `2 : 1` / `무 1 · 양측 패배 1`. (🔄 2026-11-16 사용자 확정: 문구는 앱 공용 `RESULT_BOTH_LOSE_TEXT` = **"양측 패배"** — 초안의 "둘 다 패배"는 pm 예시였다) 🔴 *"내 승 : 내 패"* 가 아니다 — `BOTH_LOSE` 는 내 패이지만 친구 승이 아니라서 두 표기가 갈린다 |
| D4 | 진행 중 | 목록 위에 **진행 중·수락 대기 건을 따로** 노출 |
| D5 | 카드 탭 | 기존 **챌린지 상세**로 이동. 단 진행 중 섹션의 **친구가 나에게 보낸(받은) `PENDING`** 은 홈과 같이 **`Route.Challenge.Oath`(수락 화면)** — 상세엔 PENDING 수락 CTA 가 없어서(`ChallengeDetailState.kt:72`) 상세로 보내면 이 화면에서 수락할 길이 없다. 홈(`HomeRoute.kt:38`)과 같은 동작이라 pm 해석 범위로 판단(2026-11-16, fr-mobile 적발). 서버는 방향 필드를 제공 |
| D6 | 기록 없는 친구 | 빈 상태 *"아직 붙어본 적 없어요"* + **도전장 보내기** CTA(그 친구가 선택된 채 생성 화면 진입) |
| D7 | 디자인 | **Lovable 디자인 레포에도 화면 추가** (사용자 지시) |
| D8 | 재대결 진입점 | **기록이 있는 친구에게도 `도전장 보내기`** — 스코어 영역 아래. 동작은 D6 CTA 와 같다(그 친구 선택된 채 생성 화면). 2026-11-16 사용자 확정(fr-design 제안). 서버 변경 0 |

### pm 규칙 적용 (사용자 확인 불필요)
- **목록은 커서 페이지네이션** (ADR-0012/0014) — 새 결과가 머리에 쌓이는 목록이라 규모 신호를 기다리지 않는다. `?nextChallengeId=&size=` → `nextChallengeId` + `isPageEnd`, 정렬·커서 키 **`id DESC`**.
- **승률을 표시한다면** 분모 = 총 챌린지 수(무·둘 다 패배 포함), HALF_UP (CLAUDE.md).

## 사용자 시나리오

1. 친구 목록 → 친구 행 탭 → 친구 전적 화면
2. 상단: 친구 프로필 + **`2 : 1`** + `무 1 · 둘 다 패배 1`
3. 진행 중 섹션: 이 친구와 진행 중·수락 대기 챌린지 카드 (없으면 섹션 숨김)
4. 지난 챌린지: 최신순 카드, 스크롤하면 이어서 로드. 카드 탭 → 챌린지 상세
5. 기록이 전혀 없으면 빈 상태 + `도전장 보내기` → 생성 화면(상대 = 이 친구, 친구 선택 단계 건너뜀)

## 수용 기준 (Acceptance Criteria)

### 서버
- [ ] 친구가 아닌 `friendId`(존재하지 않음·친구 아님·탈퇴)는 **같은 700 문구**로 거부 — 존재 여부를 새지 않는다(friends 검색 방침과 동일)
- [ ] 스코어 4값(`myWins` / `friendWins` / `draws` / `bothLose`)을 **서버가 확정해 내려준다** — 앱이 뺄셈으로 파생하지 않는다(파생식이 앱에 생기면 판정 규칙의 사본이다)
- [ ] 🔴 **불변식: `myWins + friendWins + draws + bothLose == 이 친구와의 COMPLETED 챌린지 수`** — 스코어와 목록의 출처가 다를 수 있으므로 테스트로 고정한다. 기권 건 포함(기권도 `COMPLETED` + 판정), `REJECTED`·`EXPIRED`·취소 미포함
- [ ] 방향: 내가 challenger 인 건과 opponent 인 건이 **모두** 잡히고 각각 내 관점으로 집계된다 — 두 방향을 섞은 시드로 테스트
- [ ] 목록: `COMPLETED` 만, `id DESC`, 커서 포함 경계, 불변식 `isPageEnd == (nextChallengeId == null)` 테스트 고정. 정렬 검증 시드는 **id 순서와 날짜 순서를 갈라놓는다**(ADR-0014 §차등 검증)
- [ ] 진행 중: `PENDING`(마감 미경과) + `IN_PROGRESS` 만
- [ ] throwaway DB 실기동 — 양방향 챌린지 시드 → 스코어·목록·페이지 넘김 왕복

### 모바일
- [ ] 친구 목록 행 탭 → 친구 전적 화면
- [ ] 스코어 `myWins : friendWins` + 보조 줄. 0인 보조 항목 표기 방식은 design.md 따름
- [ ] 진행 중 섹션 / 지난 챌린지 목록(무한 스크롤 — 멈춤은 `isPageEnd`, 다음 요청은 응답의 `nextChallengeId` 그대로) / 빈 상태
- [ ] 카드 탭 → `Route.Challenge.Detail`
- [ ] `도전장 보내기` → 생성 화면이 **그 친구가 선택된 상태**로 시작(친구 선택 단계 건너뜀)
- [ ] Loading / Error / Empty / Data 상태 + ViewModel 테스트 — 숫자로 보고

### 디자인
- [ ] Lovable 에 친구 전적 화면 추가 + 친구 목록 행 탭 진입 + design.md(Compose 매핑)

## 비범위 (Out of Scope)

- **그룹 챌린지(#4) 결과의 친구 전적 반영** — #4 에서 결정. 이번 목록 쿼리는 Repository 메서드 하나 뒤에 둬서 #4 스키마 변경 시 구현만 바꾸게 한다
- 친구별 **연승/연패** — `friend_records` 에 streak 컬럼이 없다. 필요해지면 마이그레이션 대상
- 친구 삭제·차단 등 친구 관리 기능
- 이 화면에서의 정렬·필터 옵션

## 태스크 분해

### 백엔드 (backend-dev)
- [ ] **T-B1**: 스코어·진행 중 조회 — 계약 §1. 스코어 4값의 출처를 정하고(`friend_records` 양방향 행 vs `challenges` 직접 집계) 근거를 backend-report 에 남긴다. 🔴 어느 쪽이든 *"내 패 = 친구 승 + 둘 다 패배"* 같은 **파생식을 판정 규칙(`ChallengeVerdict`) 밖에 새로 만들지 않는 쪽**이 우선
- [ ] **T-B2**: 지난 챌린지 커서 목록 — 계약 §2. 카드 DTO 는 보관함(`ChallengeHistoryDto`)과 같은 shape 재사용 검토
- [ ] **T-B3**: 테스트 + 실기동 (수용 기준 서버 전부)

### 모바일 (mobile-dev → challenge-app cwd child 세션 위임)
- [ ] **T-M1**: Domain/Data/Remote — 모델·Repository·UseCase·DTO·Ktorfit·Mapper·DataSource
- [ ] **T-M2**: 신규 화면 + `Route.Friends.Record(friendId)`(이름은 레포 컨벤션) + 친구 목록 행 클릭
- [ ] **T-M3**: `Route.Challenge.Create` 에 선택 상대 전달(선택 인자, 기존 진입 무변경) + 생성 VM 이 친구 단계 건너뜀
- [ ] **T-M4**: ViewModel 테스트

### 디자인 (design-bridge)
- [ ] **T-D1**: Lovable `challenge-design/oathbound-challenges` 에 친구 전적 화면 추가(기존 `friends.tsx`·`archive.tsx`·`mypage.tsx` 패턴 승계) + `friends.tsx` 행 탭 진입
- [ ] **T-D2**: `design.md` — 토큰·컴포넌트 Compose 매핑, 스코어 영역·진행 중 섹션·빈 상태 명세

## 의존 관계
- T-B·T-M 구현은 `api-contract.md` 가 `confirmed` 된 뒤. T-M2 UI 는 design.md 완료 통지 후(작성 중 문서로 착수하지 않는다).
- T-D1·T-D2 는 계약과 병행 가능.

## 리스크 / 오픈 이슈
- **스코어와 목록의 출처가 둘일 수 있다** — 불변식 테스트로 고정(수용 기준). `friend_records` 는 challenge-result(2026-08-25) 이후 판정분만 쌓였다 — 그 전 COMPLETED 가 있으면 불변식이 깨진다. 실데이터로 확인할 것
- **탈퇴한 친구** — 친구 목록에 안 나오므로 진입 경로는 없으나 API 직접 호출은 700
- **#4 그룹 챌린지** — 그룹 결과를 친구 전적에 어떻게 반영할지(A 만 인증 → A 가 B·C 각각에 1승?)는 #4 결정 목록에 추가
