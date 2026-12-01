# Change Log — challenge-deadline-date

## 2026-11-17
- **api-contract.md**: 에러 표의 중복 문구 행 · 백엔드측 주의사항 3(*"중복 판정·unique index 는 손대지 않는다"*)에 인라인 폐기 표시 + [group-challenge-schema 계약](../group-challenge-schema/api-contract.md) 링크 (backend-dev, gcs-backend). 근거: 결정 G12 — 같은 친구·같은 마감일로 여러 판 허용(1:1 포함). 서버 `MSG_DUPLICATE_OWN` 상수와 `uq_challenges_active_pair_date`(V15) 삭제. 응답 shape 불변

## 2026-11-16
- **spec.md / api-contract.md v1 → v2**: 하위 호환 제거. v1 은 `deadlineType` 을 deprecated 로 계속 받고 `challengeDate` 를 우선하는 판정표를 두었으나, 사용자 결정(*"친구들끼리만 쓰는 앱이니까 구 버전 대응 굳이 하지 말고 깔끔하게 제거"*)으로 `deadlineType` 삭제 · `challengeDate` 필수. 배포 순서도 "서버 먼저" → "서버·앱 동시"로 바뀜
- **spec.md**: 수락 기한(+48h, `accept_deadline` 컬럼) 제안 철회 — 사용자 결정(D3)
- **api-contract.md v3 (backend-dev)**: 형식 오류 경로 B 확정(SMART resolver 가 없는 날짜를 말일로 바꾸는 실측), 에러 문구 3종 확정 → `confirmed`
- **spec.md §비범위**: "계약서 표기 변경 없음" 은 *요일* 한정임을 명시하고 **계약서 머리말 날짜 = 서명일**을 범위에 편입 (backend 적발 — 서명하지 않은 날짜가 DB 에 박제)
- **spec.md §수용 기준(모바일)**: 남은 시간 일 단위 표기(T-M7) 편입 (mobile 적발 — `2184시간 12분`)
- **spec.md 정정 (pm 오기)**: 디자인시스템 바텀시트 → 없음, feature component 에 ModalBottomSheet / grep 예외 2줄 → 3줄 / T-B4 "보관함 하한 불변식은 여전히 참" → **거짓**(기권) / `GlobalExceptionHandlerTest` 가 `deadlineType` 을 입력으로 쓴다 → 실은 2026-07-31 이력 기록
- **spec.md §리스크**: 보관함 월 귀속의 "마감 = 결과가 나온 달" 전제가 기권에서 거짓 — 사용자 결정 대기로 등재 / 기기 시계가 늦은 자정 경계 수용 등재
- **challenge-create/api-contract.md**: §DeadlineType · §1 요청 예시·표 · 에러 표 중복 문구에 인라인 폐기 표시 + 이 문서 링크 (backend-dev)
- **soul-oath/backend-report.md · change-log.md**: "맹세 날짜 = 마감 날짜" 동일성 서술 인라인 정정 (backend-dev)
- **후속 — 보관함 귀속 월 (사용자 결정)**: `challenge_date` → `LEAST(challenge_date, completed_at::date)`. 범위·정렬·MIN 3곳 동일 식. `findEarliestCompletedChallengeDate` → `findEarliestArchivedDate` 개명. mypage api-contract §1 인라인 개정(v5). pm 초안 "completedAt 월" 은 월말 반례로 기각
