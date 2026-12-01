# Change Log — friend-record

## 2026-11-17 — group-challenge-schema 반영 (backend-dev, gcs-backend)
- **api-contract.md 스코어 출처**: `(challenger_id, result)` GROUP BY 표기 → 신청자 참가자 행 `(user_id, outcome)` + `ChallengeVerdict.resultOf` 로 정정 표시(V15 컬럼 삭제). 값·불변식·wire 무변경 — 바이트 비교 동일
- **api-contract.md**: *"`friend_records` 는 그대로 쌓인다"* 폐기 표시(G14 — 적재 중단 + 테이블 삭제) ([group-challenge-schema](../group-challenge-schema/api-contract.md))

## 2026-11-16 ~ 11-17
- **spec D3**: 스코어 = `내 승 : 친구 승`(사용자 A안 — `내 승 : 내 패` 는 양측 패배가 친구 승처럼 보임). 예시 문구 "둘 다 패배" → "양측 패배"(사용자 확정, 앱 공용 상수)
- **spec D5**: 카드 탭 — 받은 PENDING 은 상세가 아니라 `Route.Challenge.Oath`(fr-mobile 적발: 상세엔 PENDING 수락 CTA 가 없다. 홈과 동일 동작)
- **spec D8 신설**: 기록 있는 친구에게도 `도전장 보내기`(사용자 확정, fr-design 제안)
- **api-contract draft → negotiating → confirmed**: 스코어 출처 `challenges` 직접 집계(friend_records 미사용) · `sentByMe` 신설(non-null) · `forfeited` 삭제 · `ongoing[].challengeDate` 삭제 · `ongoing[].myMission` nullable(초안 오류) · 접근 에러 700 → 705 + 모바일 "코드 무관 Error 화면" 주의 · 빈 상태 판별 = §2 첫 페이지 + ongoing
- **design.md**: v1 → 계약 불일치 4건 정정(`requestedByMe`→`sentByMe` / 받은 PENDING → Oath / 705 다이얼로그 → Error 화면 / 빈 상태 판별) → 흐린 0:0 판별 기준 3회 엇갈림 후 "스코어 기준(그리기) vs 목록 기준(비었는가)" 로 동결 → 사용자 확정 2건 → 구현 동기화 6건(text.point · 🔥 · 간격 · 상시 스피너 · tnum · 재진입 실패)
