# 그룹 챌린지 ① 참가자 구조 전환 — Summary

- **feature-id**: group-challenge-schema
- **완료일**: 2026-11-17
- **상태**: **implemented** — 구현·테스트·바이트 비교 완료. 🔴 **미커밋 · 미배포(운영 데이터 이전 포함 — 백업 필수)**
- **이슈**: challenge-app #4 (1단계 / 2)

## 구현 개요

챌린지가 2명을 컬럼으로 들던 구조를 **참가자 행(`challenge_participants`)** 으로 바꿨다. 마이그레이션 V15 하나가 한 트랜잭션으로 테이블 신설 → 기존 데이터 이전 → 검증(어긋나면 RAISE 로 전체 롤백) → 옛 2인 컬럼 6개·계약서 서명 4컬럼·중복 index·`friend_records` 삭제까지 한다. **출처는 하나, 미룬 컬럼 0.** 도메인 `Challenge` 는 2인 모양을 유지하고 영속 계층이 참가자 2행을 투영해 조립한다(②에서 N명으로). **겉동작은 그대로** — 바뀐 것은 의도된 예외 2건뿐이고, 옛 jar vs 새 jar 바이트 비교가 그걸 증명한다.

## 엔드포인트

| Method | Path | 변경 |
|--------|------|------|
| POST | `/api/v1/challenges` | 중복 에러 2종 삭제 — 같은 친구·같은 날짜·역방향 PENDING 이어도 **생성 성공** (G12) |
| DELETE | `/api/v1/users/me` | 보낸 PENDING 이 있는 사용자의 탈퇴 **HTTP 500 → 성공** (잠복 버그 수정) |
| 그 외 전부 | — | 요청·응답 shape·값 무변경 |

## 테스트 결과

- **바이트 비교(최우선 증거)** — 같은 V14 시드(챌린지 21건: 전 상태 · 기권 양방향 · 마감 지난 PENDING · 계약서 없는 옛 행 · 배치 대상 · 무관한 쌍, 신청자/상대 방향 혼합)를 두 벌 복제해 옛 jar(`f03d2c0`)와 새 jar 로 캡처:
  - 읽기 **231/231 파일 마스킹 없이 바이트 동일**
  - 쓰기 13 · 쓰기 후 읽기 234 · 배치 재기동 후 읽기 236 — 실행 시각만 마스킹 후 전부 동일. 배치 judged=1 · expired=1 양쪽 같음, `user_stats`·`verifications` DB 동일
  - **차이 3파일 = 의도된 예외 전부**(G12 2 · 탈퇴 1 — 옛 jar 에서도 500 실측)
- **단위·통합**: **760/760 passed, 0 skipped**(colima Testcontainers) — app 267 · domain 82 · service 324 · core 29 · external 58. baseline 761 → 삭제 14(중복 10 · friend_records 4, 이름은 report) · 추가 13. 기존 단언 무변경(시드 헬퍼만 교체, 목록 공개)
- **뮤테이션 3/3 killed** — 이전 매핑 · 방향 술어 · 탈퇴 계약서 삭제
- `ChallengeVerdict` 12칸(4인증 × 3기권) 일반화 전후 대조 일치

## 결정 사항

| 결정 | 내용 | 근거 |
|---|---|---|
| 도메인 모양 유지 | `Challenge` 2인 필드 유지, 영속 계층이 참가자 2행 투영 | 서비스 단위 테스트 무수정 통과가 "겉동작 0" 의 증거. 대가: ②의 첫 태스크가 도메인 N명 전환 |
| 응답 상태 컬럼 없음 | 수락 = `signed_at IS NOT NULL` | 수락=서명 원자. 따로 두면 출처가 셋 |
| `outcome` 4값 저장 | WIN/LOSE/DRAW/BOTH_LOSE | wire `myResult` 를 그대로 읽는다 |
| 판정 본체 | `ChallengeVerdict.decideAll`(N명) — `decide` 는 N=2 어댑터 | 규칙은 한 곳. ② 미정 칸(기권 후 남은 2명+)은 고정 안 함 |
| 탈퇴 버그 | ①에서 수정(계약서→참가자→챌린지 삭제) | throwaway DB 재현 + 옛 jar 500 실측. "탈퇴 500" 은 보존할 동작이 아니다 |

## 이번 feature 의 수확

1. **설계 단계에서 운영 버그를 찾았다** — 탈퇴 경로의 낡은 KDoc("PENDING 엔 계약서 없다")이 soul-oath 이후 거짓이었고 통합 커버리지가 0 이었다. *구조를 옮기려고 모든 삭제 경로를 다시 읽은 덕*이다.
2. **규칙이 바뀌면 그 규칙을 근거로 쓴 문장이 거짓이 된다** — backend 가 자기 소유 계약 3곳(mypage · friend-record · challenge-result)과 pm 소유 design 1곳(mypage design.md:708 "하루 한 판이 상한")을 찾아냈다. 후자는 pm 이 인라인 폐기 표시.
3. **"동작 변화 0" 은 diff 로 증명했다** — 테스트 통과가 아니라 옛·새 jar 의 같은 시드 응답 바이트 비교. 예외가 diff 에 정확히 3파일로만 나타났다.

## 미해결 이슈

- [ ] 🔴 **미커밋 · 미배포** — server 49파일. 🔴 **배포 순서**: `deploy/README.md` §4-1 — ① 현재 ECR 이미지에 날짜 태그(롤백용, latest 덮어쓰기라서) ② `pg_dump -Fc` → 크기·`--list` 확인 ③ 새 이미지 기동(= V15 실행). ⚠️ **V15 성공 후엔 옛 이미지가 기동하지 않는다** — 되돌리려면 백업 복원
- [ ] 🟡 **②로 넘길 것** — 도메인 N명 전환(첫 태스크) · 판정 미정 칸 2개(사용자 확인) · G6 쌍별 친구 전적은 참가자 `outcome` 이 아니라 **쌍의 인증 여부로 `decide` 재적용** · 이름 정리 후보(`OPPONENT`, `BOTH_LOSE`)
- [ ] 🟢 앱 KDoc 1줄(`UserRecord.kt:6` 의 `CHALLENGER_WIN` 언급) — ② 때 정리

## 참조
- [spec.md](./spec.md) · [api-contract.md](./api-contract.md)(confirmed) · [backend-report.md](./backend-report.md) · 상위 [group-challenge/spec.md](../group-challenge/spec.md)
