# 친구와의 전적 — Summary

- **feature-id**: friend-record
- **완료일**: 2026-11-17
- **상태**: **implemented** — 전 범위 구현·테스트 완료. 🔴 **서버·앱(화면분)·Lovable 미커밋 · 미배포 · 앱 실기 미확인**
- **이슈**: challenge-app #3

## 구현 개요

친구 목록에서 친구를 누르면 **그 친구와의 맞대결 스코어 `내 승 : 친구 승`**, 진행 중·수락 대기 챌린지, 지난 챌린지 목록(무한 스크롤)을 보는 별도 화면이 생겼다. 기록이 없으면 빈 상태 + `도전장 보내기`, 기록이 있어도 스코어 아래 `도전장 보내기`로 그 친구가 선택된 생성 화면에 바로 들어간다. Lovable 디자인 레포에도 같은 화면을 추가했다. **새 엔드포인트 2 · 마이그레이션 0.**

## 엔드포인트

| Method | Path | 상태 |
|--------|------|------|
| GET | `/api/v1/friends/{friendId}/record` | implemented (스코어 4값 + 진행 중) |
| GET | `/api/v1/friends/{friendId}/challenges` | implemented (`COMPLETED` 커서 목록 — `nextChallengeId` + `isPageEnd`, `id DESC`) |

## 화면 / UI 변경

- **신규 `:feature:friends:record`** — 히어로(프로필 + `myWins : friendWins` + 보조 줄 `무 N · 양측 패배 N`, 0 항목 생략) / 진행 중 섹션 / 지난 챌린지 카드 / 빈 상태 / Loading·Error
- **친구 목록** — 카드 전체 탭 → 친구 전적
> 🔄 2026-11-18 **② 그룹 챌린지에서 바뀐다** — 친구 선택 단계를 건너뛰지 않고 *그 친구가 미리 선택된 채* 다중 선택 step 에서 시작한다(다른 친구를 더 고를 수 있어야 하므로, [group-challenge design.md §2.1](../group-challenge/design.md)). 아래 문장은 #3 구현 시점의 사실이다.
- **챌린지 생성** — `Route.Challenge.Create(opponentId: Long? = null)`. 지정 진입이면 친구 선택 단계를 건너뛰고 미션 입력부터. 기존 진입 3곳(홈 ×2·보관함)은 `Create()` 로 동작 무변경
- **카드 탭** — 받은 `PENDING`(`!sentByMe`) → 수락 화면 `Oath`, 나머지 → 상세 (홈과 같은 동작)
- **Lovable** — `src/routes/friend-record.tsx` 신규(5상태 프리뷰) + `friends.tsx` 행 탭 진입

## 주요 변경 파일

**백엔드** (challenge-server, 11개 미커밋):
- `controller/.../friend/FriendRecordController.kt` · `dto/FriendRecordResponses.kt`
- `service/.../friendrecord/FriendRecordService.kt`
- `domain/repository/.../friendrecord/FriendChallengeRepository.kt` (별도 읽기 포트 — #4 가 바꿀 자리)
- `infra/jpa/.../friendrecord/FriendChallengeJpaRepository.kt` · `infra/repositoryimpl/...`
- 테스트: `FriendRecordIntegrationTest` 외

**모바일** (challenge-app `feature/친구전적#3`):
- Data/Domain — ✅ 사용자 커밋 `34cad16`
- 화면·생성 진입(T-M2·T-M3·T-M4) — 20파일 미커밋: 신규 `:feature:friends:record`, `Route.kt`, `ChallengeCreateViewModel`·Route, 친구 목록, `core/ui` 카드 오버로드

**디자인**: Lovable 3파일 미커밋 · [design.md](./design.md)

## 테스트 결과

- **백엔드**: **761/761 passed, 0 skipped** (Testcontainers 실기동). baseline 740 → 회귀 0, 신규 21(서비스 13 · 통합 6 · wire 2). 뮤테이션 **8/8 killed**(날짜 정렬 · 배타 경계 · 단방향 집계 · 양측 패배를 친구 승으로 세기 등). throwaway DB 실기동 — 양방향 시드로 **스코어 합 7 == 목록 7**, 날짜가 역순인 시드에서 id DESC 3페이지 왕복, 705/700 확인
- **모바일** (pm XML 직접 집계): `:feature:friends:record` **Android 20/20 · iOS 20/20** · `:feature:challenge:create` **33/33 · 33/33**(26 → +7, 그중 `ChallengeCreateViewModelKoinTest` 2 — 생성된 Koin 모듈을 실제로 띄워 `parametersOf(null)`→FriendPick / `parametersOf(7L)`→MissionInput 확인) · `:feature:friends:list` 9/9 · 9/9 · `:feature:home` 24/24 · `:feature:mypage:archive` 25/25 · T-M1 모듈 Android 221/221 · iOS 167/167. `:composeApp` Android 컴파일 OK
- **Lovable**: vite build · `tsc --noEmit` 0 errors · eslint(신규 파일) 0 errors

## 결정 사항

| 결정 | 내용 | 근거 |
|---|---|---|
| 스코어 표기 | `내 승 : 친구 승` + 무·양측 패배 별도 | 사용자. `내 승 : 내 패` 는 양측 패배가 친구 승처럼 보인다 |
| 스코어 출처 | **`challenges` 직접 집계 + `ChallengeVerdict.outcomeFor` 로 양쪽 관점 투영** — `friend_records` 미사용 | `friend_records.losses` 가 LOSE·BOTH_LOSE 를 합쳐 세서 가르려면 판정 규칙 밖 파생식이 필요. 2026-08-25 이전 판정분 부재 문제도 함께 사라진다. 스코어·목록이 같은 테이블·조건이라 불변식이 구성상 성립 |
| 서버 확정 4값 | `myWins` · `friendWins` · `draws` · `bothLose` | 앱이 뺄셈으로 파생하면 판정 규칙 사본 |
| 방향 필드 | `sentByMe`(non-null, 앱 기본값 없음) | 받은 PENDING 은 내 미션도 null 이라 미션 null 로 추론 불가. 키 누락이 조용히 `false` 로 읽혀 엉뚱한 화면으로 가는 것을 막는다 |
| 접근 에러 | 705 `친구를 찾을 수 없어요`(존재·친구 아님·탈퇴·정지 한 문구) — 앱은 **코드 무관 Error 화면** | 앱 error 채널이 message 뿐(challenge-create 선례) |
| 빈 상태 판별 | §2 첫 페이지 `[]` + `ongoing` `[]` — 스코어로 판별 안 함 | 화면이 실제로 그릴 것을 기준. 흐린 `0 : 0` 은 스코어 기준(축이 다르다) |
| 첫 로드 | §1 + §2 첫 페이지 한 단위(병렬), 하나라도 실패하면 Error | 빈 상태 판별에 둘 다 필요 |
| 문구 | `양측 패배`(앱 공용 상수) | 사용자. spec 의 "둘 다 패배" 는 pm 예시였다 |
| 재대결 진입 | 기록 있어도 `도전장 보내기`(Outlined, 히어로 안) | 사용자. 서버 중복 제한은 같은 날짜뿐이라 진행 중이 있어도 보인다 |
| 생성 화면 선택 상대 | nullable `@InjectedParam` (레포 최초) | 🔑 **런타임 해석을 실행 테스트로 고정**(Koin 테스트 2건, 위) + pm 이 Koin 4.1.0 소스로도 확인 — 생성 코드 `(opponentId: Long?) ->` 구조분해 → `ParametersHolder.elementAt(0)` 이 `i < size` 면 `_values[i] as T`(ParametersHolder.kt:41-47), `parametersOf(null)` 은 `[null]`(:163) → null 이 그대로 전달. 기존 진입(홈·보관함)이 깨질 경로 없음 |

## 이번 feature 의 수확

1. **집계 테이블이 있다고 그걸 쓰면 판정 규칙이 복제된다** — `friend_records` 는 이 화면을 위해 쌓인 것처럼 보였지만 칸이 화면 요구(양측 패배 분리)보다 거칠었다. backend 가 "있는 테이블 재사용" 대신 원천 + 기존 규칙 함수를 택해 파생식 0 으로 닫았다.
2. **팀 메시지가 판정보다 늦게 도착한다** — design.md 의 흐린 0:0 규칙 하나로 pm 판정 ↔ 팀원 수정이 3회 엇갈렸다. 결과가 같은 선택지였고, *"지금 파일을 최종으로 동결"* 로 닫았다(메모리 기록). 계약 confirmed 도 동의 메시지 엇갈림으로 두 번 지연됐다.
3. **백그라운드 빌드 완료 알림 누락 2회** — 모바일이 끝난 빌드를 16시간 "실행 중" 으로 보고했다. pm 이 XML mtime 으로 확인해 풀었고, 이후 *"알림 말고 직접 폴링"* 을 규칙으로 걸었다. 그 과정에서 **T-M1 이 고친 2모듈의 테스트가 한 번도 재실행되지 않았던 것**도 드러났다(재실행 후 39/39 · 15/15).
4. **"실기에서만 확인된다" 의 상당수는 소스로 확인된다** — nullable 주입 인자의 런타임 동작은 생성 코드 + 라이브러리 소스 두 파일로 판정됐다.

pm 자기 정정: D5 를 "전부 상세" 로 적었다가 받은 PENDING 의 수락 경로가 사라지는 것을 모바일이 적발 / "3:2" 추천이 두 해석으로 갈리는 것을 사용자에게 다시 물음 / 흐린 0:0 판정 번복 1회.

## 미해결 이슈

- [ ] 🔴 **미커밋** — server 11 · app 화면분 20 · Lovable 3. **서버가 먼저 배포돼야** 새 앱의 친구 전적 화면이 동작한다(이번엔 하위 호환 문제 없음 — 기존 API 무변경, 새 엔드포인트 추가뿐)
- [ ] 🔴 **앱 실기 미확인** — 친구 전적 화면 전 상태 · 무한 스크롤 · 받은 PENDING → Oath · `도전장 보내기` → 선택된 상대로 생성 · 홈/보관함의 기존 생성 진입이 그대로인지 · 실서버 왕복
- [ ] 🟢 iOS 앱 전체 framework link(`:composeApp:linkDebugFrameworkIosSimulatorArm64`) 미실행. `:remote:datasource` iOS 는 기존 결함(백로그 🔴)
- [ ] 🟢 정지(SUSPENDED) 친구가 친구 목록에 보이지만 탭하면 705 — 정지 전이 코드가 없어 현재 발생 불가. 정지 기능 도입 시 목록 필터와 함께
- [ ] 🟢 스코어·목록이 별도 요청이라 자정 판정이 사이에 끼면 한 순간 1 차이 — 앱은 항상 둘 다 재조회(계약 기재). 수용
- #4 그룹 챌린지: 그룹 결과의 친구 전적 반영은 #4 미결 ⑤(백로그). `FriendChallengeRepositoryImpl` 이 바뀔 자리

## 참조
- [spec.md](./spec.md) · [api-contract.md](./api-contract.md)(confirmed) · [design.md](./design.md) · [backend-report.md](./backend-report.md) · [mobile-report.md](./mobile-report.md)
