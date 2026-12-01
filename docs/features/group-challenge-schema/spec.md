# 그룹 챌린지 ① 참가자 구조 전환 (group-challenge-schema)

- **feature-id**: group-challenge-schema
- **owner**: pm-lead
- **상태**: implemented (2026-11-17 — [summary.md](./summary.md))
- **생성**: 2026-11-17
- **이슈**: challenge-app #4 (1단계)
- **상위 기획**: [group-challenge/spec.md](../group-challenge/spec.md) — 결정 G1~G15 의 정본

## 배경 / 문제

챌린지가 **2명을 컬럼으로** 들고 있다 — `challenges.challenger_id/opponent_id/challenger_mission/opponent_mission`, `result` = `CHALLENGER_WIN/OPPONENT_WIN/DRAW/BOTH_LOSE`, `contracts.challenger_/opponent_signature_url·signed_at`. 그룹(N명)을 얹으려면 이걸 **참가자 행** 구조로 바꿔야 한다. 그런데 이 전환은 판정·전적·랭킹·보관함·친구 전적·알림·기권이 전부 기대는 데이터를 옮기는 일이라, **기능 추가와 섞으면 "이전 버그냐 새 기능 버그냐" 를 가를 수 없다.** 그래서 먼저 **겉동작을 바꾸지 않고 구조만** 옮긴다.

## 원칙

- 🔴 **겉동작 변화 0 — 의도된 예외 2개: 중복 제한 제거(G12) · 회원탈퇴 FK 실패 수정(아래 §리스크, 재현 조건부).** 모든 API 의 요청·응답 shape 무변경. 앱 코드 변경 0 이 목표
- 🔴 **끝났을 때 출처가 하나다** — 참가자 정보가 옛 컬럼과 새 테이블에 동시에 살아 있는 상태로 끝내지 않는다(이중 출처는 조용히 갈라진다). 옛 컬럼은 이 단계에서 제거하는 것이 기본 — 제거를 미룰 거면 근거를 backend-report 에 남긴다
- 🔴 **판정 규칙은 `ChallengeVerdict` 한 곳** — 참가자별 결과로 바꿔도 규칙 사본을 만들지 않는다. 지금의 2인 판정이 "참가자 N명 판정의 N=2" 로 표현되게 일반화하되, ①에서는 N=2 만 존재한다
- 🔴 **기존 데이터가 손실 없이 옮겨진다** — 운영 DB 에 실데이터가 있다(친구들 사용 중)

## 범위

1. **참가자 테이블 신설** — 참가자별: 사용자, 역할(신청자/초대받은 사람), 미션, 응답 상태, 서명·서명 시각, 결과(WIN/LOSE/DRAW), 기권 여부 등. 정확한 스키마는 backend-dev 가 정한다(②의 G3·G9 를 담을 수 있는지 함께 검토 — 단 ②의 기능 컬럼을 ①에서 미리 만들지는 않는다)
2. **데이터 이전 마이그레이션** — 기존 챌린지 1건 → 참가자 2행. 서명은 `contracts` 에서, 결과는 `challenges.result` 를 각자 관점으로 풀어서(`ChallengeVerdict.outcomeFor` 와 같은 매핑), 기권은 `forfeited_by` 에서
3. **읽기·쓰기 경로 전환** — 생성·수락·거절·취소·인증·기권·판정 배치·전적 집계·랭킹·보관함·홈·상세·알림 대상·친구 전적(#3) 쿼리를 새 구조로
4. **응답 shape 유지** — `myResult`·`opponent` 등 기존 wire 필드는 새 구조에서 같은 값으로 계산해 내보낸다
5. **G12 중복 제한 제거** — `uq_challenges_active_pair_date` + `rejectIfDuplicated` + 문구 2종(`MSG_DUPLICATE_OWN`·`MSG_DUPLICATE_REVERSE`) 삭제
6. **G14 `friend_records` 적재 중단 + 테이블 삭제**
7. 옛 컬럼 제거(원칙 2)

## 수용 기준

- [ ] 🔴 **기존 테스트가 그대로 통과한다** — 중복 제한·`friend_records` 관련 테스트만 삭제/이관 대상이고, 그 목록을 backend-report 에 **이름으로** 남긴다. baseline 761/761(`f03d2c0`). 통합 테스트 **시드 헬퍼**(옛 컬럼에 직접 INSERT 하던 것)는 참가자 저장으로 바꿀 수밖에 없다 — 🔴 **단언은 바꾸지 않는다**, 헬퍼 변경 파일 목록 공개로 갈음(2026-11-17 pm 승인)
- [ ] 🔴 **wire shape 무변경** — 기존 `WireShapeContractTest` 및 각 엔드포인트 슬라이스 테스트가 수정 없이 통과(G12 에러 문구 제외)
- [ ] 🔴 **데이터 이전 검증** — 이전 전후로 *같은 사용자의* 홈·상세·보관함·전적·랭킹·친구 전적 응답이 **바이트 동일**한지 throwaway DB 에서 비교(실데이터 형태의 시드: 1:1 전 상태 — PENDING/IN_PROGRESS/COMPLETED 4결과/EXPIRED/REJECTED/기권/서명 반쪽). 🔴 **두 방향(내가 신청자/내가 상대)을 갈라놓는 시드**
- [ ] 같은 쌍·같은 마감일로 두 번 생성이 **성공**한다(G12). 역방향 PENDING 이 있어도 성공
- [ ] `friend_records` 테이블·엔티티·리포지토리·적재 코드 0건(grep)
- [ ] 옛 2인 컬럼을 참조하는 코드 0건(grep) — 기준은 **SQL·엔티티 컬럼명**(`challenger_id` 등). 도메인 프로퍼티 `challengerId` 는 ①에서 남는다(도메인 모양 유지 결정, 2026-11-17 pm 승인)
- [ ] 마이그레이션이 **운영 데이터 백업 후** 적용되도록 배포 절차에 백업 단계를 명시(`deploy/README.md` 또는 backend-report)
- [ ] 모바일: 앱 코드 변경 0 확인 + 앱이 중복 에러 문구 2종에 의존하는 곳이 없는지 grep(있으면 보고만)

## 비범위
- N명 생성·수락·"지금 시작"·화면 등 **그룹 기능 전부** — ②
- 계약서 문구 변경(G3 규칙 문장) — ②
- API 신규·변경 — ①은 0

## 태스크 분해

### 백엔드 (backend-dev)
- [ ] **T-B1**: 참가자 스키마 설계 + 마이그레이션(신설·이전·`friend_records` 삭제·중복 index 삭제·옛 컬럼 제거) — 설계안을 먼저 pm 에게 보고(구현 전)
- [ ] **T-B2**: 도메인·리포지토리·서비스 전환 — `ChallengeVerdict` 일반화 포함
- [ ] **T-B3**: 테스트 — 기존 회귀 + 이전 전후 응답 바이트 비교 + G12
- [ ] **T-B4**: 배포 백업 단계 명시

### 모바일 (mobile-dev)
- [x] **T-M1**: 영향 확인만 — ✅ 2026-11-17 pm 실측(앱 `40b40a0`): 중복 문구 2종 의존 **0건**, `CHALLENGER_WIN`/`OPPONENT_WIN` 은 `UserRecord.kt:6` KDoc 주석 1줄뿐(wire 파싱 아님). 응답 shape 무변경이 유지되는 한 **앱 코드 변경 0**. 주석 1줄은 ② 때 정리

## 의존 관계
- T-B1 설계 보고 → pm 확인 → 구현. ②는 ① 완료·배포 후

## 리스크 / 오픈 이슈
- 🔴 **기존 잠복 버그 — 회원탈퇴가 보낸 PENDING 이 있으면 FK 위반으로 실패할 것**(gcs-backend 코드 판독, 2026-11-17). `deletePendingSentBy` 가 PENDING 을 벌크 DELETE 하는데 soul-oath 이후 PENDING 엔 항상 contracts 행이 있고 FK 에 ON DELETE 가 없다. KDoc 의 "PENDING 엔 계약서가 없다" 는 soul-oath 이후 거짓. 통합 커버리지 0. → ✅ **2026-11-17 재현됨**(postgres:16 + V1~V14, `contracts_challenge_id_fkey` 위반 — gcs-backend 실측). ①에서 고친다(계약서 → 참가자 → 챌린지 순 삭제). "탈퇴 500" 은 보존할 동작이 아니라 의도된 예외 2번으로 둔다. 재현 안 되면 고치지 않고 근거만 남긴다
- 🔴 **운영 데이터 이전** — 실패 시 복구 수단이 백업뿐. 배포 전 백업 필수
- 🔴 **결과 enum 의 wire 노출** — `CHALLENGER_WIN` 같은 챌린지 단위 결과가 어느 응답에 나가는지 backend 가 전수 확인. 나간다면 shape 유지를 위해 새 구조에서 다시 계산
- 판정 배치 멱등·소급 판정(서버가 꺼졌다 켜질 때)이 새 구조에서도 유지되는지
- `ChallengeVerdict` 를 N명으로 일반화할 때 N=2 결과가 현행과 **같은 값**인지 — 4결과 × 기권 조합 전수 테스트
