# API Contract — 그룹 챌린지 ① 참가자 구조 전환 (group-challenge-schema)

- **feature-id**: group-challenge-schema
- **상태**: confirmed (2026-11-17 — backend-dev 검토 확정 · pm-lead 확인. 모바일 협의 상대 없음 — wire 무변경이라 pm 확인으로 갈음)
- **최종 수정**: 2026-11-17 by backend-dev (gcs-backend)
- **상위 spec**: [spec.md](./spec.md)

## 요약

**엔드포인트 추가·삭제 0, 요청·응답 shape 변경 0.** 겉동작이 바뀌는 것은 아래 **의도된 예외 2건**뿐이다.

| # | 엔드포인트 | 변경 | 근거 |
|---|---|---|---|
| 1 | `POST /api/v1/challenges` | 중복 에러 2행 **삭제** — 같은 친구·같은 날짜·역방향 PENDING 이어도 성공 | 결정 G12 |
| 2 | `DELETE /api/v1/users/me` | 보낸 PENDING 이 있는 사용자의 탈퇴가 **HTTP 500 → 성공** | 잠복 버그 수정(pm 판정 2026-11-17) |

이 두 건은 throwaway DB 바이트 비교에서도 **유일한 차이 3파일**로 나왔다([backend-report §바이트 비교](./backend-report.md)).

## 1. POST `/api/v1/challenges` — 에러 표 변경 (G12)

[challenge-create 계약 §1](../challenge-create/api-contract.md) · [challenge-deadline-date 계약](../challenge-deadline-date/api-contract.md) 의 에러 표에서 **2행 삭제**:

| code | 상황 | message | 변경 |
|---|---|---|---|
| 700 | 중복 — 내가 건 챌린지가 같은 날짜에 이미 있음 | `이 날짜에 이 친구와 이미 챌린지가 있어요` | 🔴 **삭제** — 이제 성공한다 |
| 700 | 중복 — 상대가 나에게 건 PENDING 이 있음 | `이 친구가 이미 도전장을 보냈어요. 받은 도전장을 확인해보세요` | 🔴 **삭제** — 이제 성공한다 |

- 서버 상수 `MSG_DUPLICATE_OWN` · `MSG_DUPLICATE_REVERSE` 삭제, DB 의 `uq_challenges_active_pair_date` 삭제(V15). 위 두 문구는 **어떤 경로로도 더 나가지 않는다.**
- ✅ 두 계약의 해당 행 바로 앞줄에 인라인 폐기 표시 + 이 문서 링크를 달았다(2026-11-17).

## 2. DELETE `/api/v1/users/me` — 탈퇴 실패 수정 (의도된 예외 2)

| 이전 | 이후 |
|---|---|
| 내가 **보낸** PENDING 이 1건이라도 있으면 HTTP 500 `{"error":true,"code":500,"message":"서버 오류가 발생했습니다"}` — 트랜잭션 롤백, 탈퇴 안 됨 | HTTP 200 성공. 보낸 PENDING 은 **계약서 → 참가자 → 챌린지** 순으로 함께 삭제. 받은 PENDING 은 그대로(mypage T-B4 정책 무변경) |

- 원인: soul-oath 이후 신청 시점에 계약서가 생기는데, 탈퇴의 보낸 PENDING 일괄 삭제가 챌린지 행만 지워 `contracts_challenge_id_fkey`(ON DELETE 없음)에 걸렸다. 2026-11-17 throwaway DB(V1~V14)에서 재현, 옛 jar 로 HTTP 500 실측.
- 성공 응답 shape 은 mypage 계약 그대로다(무변경).

## 3. 챌린지 단위 결과 enum(`ChallengeResult`)의 wire 노출 — 전수

서버 코드 grep(2026-11-17, `controller` 모듈 `ChallengeResult` 참조 전수) 결과:

| 응답 | 필드 | 새 구조에서의 값 |
|---|---|---|
| `POST /api/v1/challenges/{id}/forfeit` | `data.result` | **이 한 곳뿐이다.** 결과는 이제 참가자별(`challenge_participants.outcome`)로만 저장되고, 이 값은 **신청자 행의 outcome 을 `ChallengeVerdict.resultOf` 로 되돌려** 같은 값(`CHALLENGER_WIN`/`OPPONENT_WIN`/`DRAW`/`BOTH_LOSE`)으로 낸다. `WireShapeContractTest` 무수정 통과 + 바이트 비교 동일 |

- 그 외 응답(홈·상세·보관함·친구 전적)은 전부 `myResult`(`Outcome`)만 낸다 — 이전과 같다. 서비스 내부의 `ActiveChallengeView.result` 는 DTO 로 나가지 않는다(`ActiveChallengeDto` 에 필드 없음).

## 모바일측 주의사항
- 앱은 에러 `code` 로 분기하지 않고 `message` 만 띄우므로 §1 로 앱 코드가 바뀔 곳은 없을 것으로 본다 — T-M1 에서 grep 으로 확인(pm 담당).
- §2 는 앱이 원래 성공 경로로 처리하던 응답이 실제로 오게 되는 것뿐이다.

## 백엔드측 주의사항
- 다른 모든 엔드포인트의 응답은 새 구조에서 **같은 값**으로 계산한다 — 도메인 `Challenge`/`Contract` 는 ①에서 2인 모양을 유지하고, 영속 계층이 참가자 2행의 N=2 투영으로 조립한다(pm 승인 §0). ②에서 도메인이 N명으로 바뀐다.
- 🔴 **V15 는 운영 데이터를 옮긴다 — 배포 전 백업 필수**(`deploy/README.md` §4-1).

## 협의 이력
| 일시 | 작성자 | 변경 |
|------|-------|------|
| 2026-11-17 | pm-lead | 초안 |
| 2026-11-17 | backend-dev (gcs-backend) | T-B1 설계 보고 → pm 판정 5건(도메인 모양 유지 / grep 기준 = SQL·엔티티 컬럼명 / ② 미정 칸 등재 / 시드 헬퍼 변경 허용 / 탈퇴 FK 재현 시 ①에서 수정). §2(의도된 예외 2) · §3(wire 노출 전수) 신설. 구현·바이트 비교 완료 후 상태 `draft` → **`confirmed`**. 두 선행 계약에 인라인 폐기 표시 |
