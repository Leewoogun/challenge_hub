# Backend Report — friend-record

- **작성**: 2026-11-16 by backend-dev (fr-backend)
- **브랜치**: challenge-server `main` (작업 트리, **미커밋** — 커밋은 사용자 판단)
- **계약 상태**: `confirmed` (2026-11-16). 구현은 confirmed 계약과 일치한다(705·`ongoing[].challengeDate` 삭제·`forfeited` 삭제 반영).

## 구현 요약

- **T-B1** 스코어·진행 중 — `GET /api/v1/friends/{friendId}/record`
  - 🔴 **스코어 출처 = `challenges` 직접 집계**(`friend_records` 미사용). `(challenger_id, result)` GROUP BY 후 각 행을 `ChallengeVerdict.outcomeFor` 에 **내 관점·친구 관점 각각** 넣어 센다. `friendWins` = *친구 관점 WIN 의 수* — *"내 패 = 친구 승 + 둘 다 패배"* 같은 파생식이 판정 규칙 밖에 생기지 않는다.
  - `friend_records` 를 쓰지 않는 근거: (1) `losses` 가 `LOSE`·`BOTH_LOSE` 를 합쳐 세서 `friendWins`/`bothLose` 를 가르려면 `bothLose = (A→B).losses − (B→A).wins` 파생식이 필요 (2) 2026-08-25 이전 판정분 부재 → 목록과 합 불일치 (3) 목록과 같은 테이블·같은 술어라 불변식이 구조로 선다. 실데이터의 `friend_records` 누락 여부는 이 결정으로 **무관해져** 확인하지 않았다(프로덕션 접근 금지).
  - 진행 중 = `(PENDING AND deadline > now) OR IN_PROGRESS`, `deadline ASC, id ASC`. `sentByMe` 로 방향을 내려준다.
- **T-B2** 지난 챌린지 — `GET /api/v1/friends/{friendId}/challenges` — `COMPLETED` 만, `id DESC`, `size + 1` 조회, 포함 경계 `id <= nextChallengeId`. `isPageEnd` 는 `FriendChallengePage` 에서 `nextChallengeId == null` 로 **파생**(저장 안 함) — 끝 신호 출처가 하나.
- **접근 규칙**: 없음 / 숫자 아닌 path / 나 자신 / 친구 아님 / ACTIVE 아님 → 전부 `OneButtonDialogException`(705) `친구를 찾을 수 없어요`. 페이지 파라미터 오류는 700(알림 목록과 같은 문구).
- **목록 쿼리는 전용 포트 `FriendChallengeRepository` 뒤** — #4 그룹 챌린지 때 구현만 바꾼다. `ChallengeRepository` 에 얹지 않은 것은 손으로 쓴 fake 7곳이 무관하게 흔들리지 않게 하려는 것.
- **DTO**: §2 카드는 보관함 재사용 없이 전용 6필드(`friendMission` 명명). `myResult` = 기존 `Outcome` 4값.

## 엔드포인트

| Method | Path | 인증 | 상태 |
|--------|------|------|------|
| GET | `/api/v1/friends/{friendId}/record` | Bearer JWT | implemented (미배포) |
| GET | `/api/v1/friends/{friendId}/challenges` | Bearer JWT | implemented (미배포) |

## 변경된 모듈 & 파일 (challenge-server)

신규
- `domain/model/.../domain/friendrecord/CompletedResultCount.kt`
- `domain/repository/.../domain/friendrecord/FriendChallengeRepository.kt`
- `infra/jpa/.../infra/jpa/friendrecord/FriendChallengeJpaRepository.kt` — JPQL 4개
- `infra/repositoryimpl/.../infra/repositoryimpl/friendrecord/FriendChallengeRepositoryImpl.kt`
- `service/.../service/friendrecord/FriendRecordService.kt` (+ 뷰 모델)
- `controller/.../controller/friend/FriendRecordController.kt`
- `controller/.../controller/friend/dto/FriendRecordResponses.kt`
- `service/src/test/.../service/friendrecord/FriendRecordServiceTest.kt`
- `app/src/test/.../integration/FriendRecordIntegrationTest.kt`

수정
- `app/src/test/.../ChallengeServerApplicationTests.kt` — `FriendChallengeJpaRepository` `@MockitoBean` 추가(smoke test 가 JPA 를 제외해 없으면 컨텍스트 로드 실패 — 실제로 1회 실패 후 추가)
- `app/src/test/.../controller/WireShapeContractTest.kt` — 신규 응답 2종 shape 테스트

## DB 마이그레이션

없음. 기존 `challenges` 컬럼·인덱스(`(challenger_id, status)` / `(opponent_id, status)`)만 사용.

## OpenAPI

- SpringDoc URL (로컬): http://localhost:8080/swagger-ui.html
- 반영된 경로: `/api/v1/friends/{friendId}/record`, `/api/v1/friends/{friendId}/challenges` — 실기동 `/v3/api-docs` 에서 두 경로 존재 확인

## 테스트 결과

- **전체 회귀**: `./gradlew cleanTest test` — **761/761 passed, skipped 0**, `BUILD SUCCESSFUL` (colima env 3개 설정). 기존 740 + 신규 21.
- 신규 단위(서비스): **13/13** — 양방향 투영, BOTH_LOSE ∉ friendWins, 관점 대칭, 불변식(페이지 전수 합), 접근 6케이스 × 2엔드포인트, `sentByMe`/미션 null, Clock 주입, 커서 경계·끝 신호.
- 신규 통합(Testcontainers Postgres + HTTP): **6/6, skipped 0** — 정렬(🔴 시드의 id 오름차순 ↔ `challenge_date` 내림차순, 방향 교차), 포함 경계 3페이지 왕복, 불변식(REJECTED·EXPIRED·다른 친구 건 제외, 기권 포함), 관점 뒤집힘, 진행 중 lazy expiry·정렬·방향, 705/700.
- 신규 wire shape: **2/2**.
- **뮤테이션 8/8 killed**
  | # | 변형 | 잡은 테스트 |
  |---|---|---|
  | M1 | 목록 `ORDER BY c.id` → `c.challengeDate` | 통합: 목록 정렬 |
  | M2 | 포함 경계 `<=` → `<` | 통합: 목록·불변식 |
  | M3 | 집계 쿼리 한 방향 절 삭제 | 통합: 스코어 2건 |
  | M4 | PENDING `deadline > now` 삭제 | 통합: 진행 중 |
  | M5 | BOTH_LOSE 를 friendWins 로 셈 | 서비스: D3·불변식 |
  | M6 | nextChallengeId = 이번 페이지 마지막 id | 서비스: 커서·불변식 |
  | M7 | friendWins 를 내 LOSE 로 추가 셈(이중 계산) | 서비스: 불변식·양방향 |
  | M8 | 컨트롤러 `isPageEnd = challenges.isEmpty()` | 통합: 목록·불변식 |
- **throwaway DB 실기동**(postgres:16 컨테이너 :55432, bootJar :18080, 판정 배치 off): Flyway v14 적용 → 기동 성공(JPQL 파싱 통과). 양방향 COMPLETED 7건(기권 1 포함, 마감 미래)·진행 중 3·제외 대상 3 시드 →
  - `/record`: `2:2`, draws 1, bothLose 2 / ongoing `[10 PENDING 받은 것(myMission null), 11 PENDING 보낸 것(friendMission null), 9 IN_PROGRESS]` (deadline ASC), 만료 PENDING·REJECTED 제외
  - `/challenges?size=3`: `[7,6,5]→4` / `[4,3,2]→1` / `[1]` end — 불변식 **7 == 7**, id DESC(날짜 순과 반대 시드)
  - 친구 아님·`abc`·나 자신 → HTTP 200 + 705, `size=51` → 700
  - 로그에 SQL/Hibernate 에러 0건. 컨테이너·프로세스 정리 완료

## 미해결 이슈

- **계약 confirmed 전 구현 착수(고지)** — design 회신발 2건(705·`challengeDate` 삭제)의 fr-mobile 최종 동의 전에 구현했고, 그 사이 confirmed 전환이 지연돼 모바일이 대기했다. 이후 fr-mobile 이 2건을 수용해 계약과 구현의 차이는 0이다.
- ⚠️ **정지(SUSPENDED) 친구** — `GET /friends` 목록은 사용자 상태를 거르지 않아(`FriendshipJpaRepository.findFriendsOf`) 정지 친구가 목록에 보이지만 탭하면 705 가 된다. 현재 `SUSPENDED` 로 전이시키는 코드가 **없어** 발생 불가 — 정지 기능이 생길 때 목록 쪽 필터와 함께 결정할 것.
- ⚠️ **두 요청 사이 판정** — 스코어(§1)와 목록(§2)이 별도 요청이라 자정 직후 판정이 끼면 한 순간 1건 어긋날 수 있다(계약에 기재, 앱은 새로고침 시 둘 다 재호출).
- #4 그룹 챌린지 반영 — 비범위. `FriendChallengeRepositoryImpl` 이 바뀔 자리.
