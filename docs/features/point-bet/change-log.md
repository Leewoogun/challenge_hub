# Change Log — point-bet

API 계약([api-contract.md](./api-contract.md))이 `confirmed`(2026-12-01) 된 뒤의 변경만 적는다.

| 일시 | 작성자 | 변경 | wire 영향 |
|------|-------|------|-----------|
| 2026-12-01 | pm-lead | 탈퇴 오픈 이슈 O1~O5 사용자 확정 — backend 제안 전부 채택(계약 §10). O1 탈퇴자의 보낸 PENDING 삭제 시 서명자 전원 환불을 구현 범위에 추가 | 없음(서버 내부 경로) |
| 2026-12-10 | backend-dev | **P15** 계약서 정산 문장 확정 + 상세 `settlementSentence: String?` 추가(§3·§3.3). 초안의 `기권하면 돌려받지 못한다` → `기권하면 건 포인트를 돌려받지 못한다`(목적어 명시 — 초안은 "판돈을 못 받는다"로도 읽힌다) | 필드 추가 |
| 2026-12-10 | backend-dev | **P19** `betPoint` 가 정수 JSON number 가 아니면 700 `걸 포인트는 정수로 입력해주세요` — 본문 형식 검사라 모든 검사보다 먼저(§0.5·§2) | 에러 1행 추가 |
| 2026-12-10 | backend-dev | **P20 / group-challenge G29** 거절 규칙 고정 — `rejectRule` 요청·응답 삭제(생성 요청에 보내면 무시), §0.6 배포 깨짐 표에 G29·P15 행 추가. 스키마 `V18__fixed_reject_rule.sql` | 필드 삭제 |
| 2026-12-10 | design-bridge | design.md 확정 — §5 판정(P15·P16·P17), §6 잔액 위치(P18), 생성 화면 G29 반영. 홈 결과 카드 `myPayout` 띠 추가(계약 §7) | 없음 |
