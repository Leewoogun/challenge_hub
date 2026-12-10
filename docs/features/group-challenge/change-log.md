# Change Log — group-challenge

API 계약([api-contract.md](./api-contract.md))이 `confirmed`(2026-11-18) 된 뒤의 변경만 적는다.

| 일시 | 작성자 | 변경 | wire 영향 |
|------|-------|------|-----------|
| 2026-11-18 | backend-dev (gc-backend) | §9 받은 도전장 `members[]` 정의에 `isChallenger` 추가 — gc-mobile 이 T-M1 작성 중 적발. 서버 `MemberDto` 는 처음부터 이 키를 실어 보냈다(§8 시작 대기와 같은 DTO, `WireShapeContractTest` 의 `memberKeys` 가 두 응답 모두에서 고정). 문서를 실제 wire 에 맞춘 정정이다. 받은 도전장에서는 항상 `false` | 없음 |
| 2026-11-18 | backend-dev (gc-backend) | §10 `GET /challenges/active` `others[]` 에 `profileImageUrl: String?` 추가 — gc-mobile 요청(T-M5). design §5.3 의 3명+ 진행 중 카드 `함께하는 사람` 행이 미니 아바타 스택(28dp)을 그리는데 값이 없었다. §8·§9 MemberDto 와 같은 의미(카카오 프로필 없으면 null). 서버 반영: `ActiveOtherView`·`ActiveChallengeOtherDto`, WireShapeContractTest 키(null 이어도 키 존재) + `ActiveChallengeServiceTest` 값 전달 1건 | 키 추가(additive) |
| 2026-12-10 | pm-lead | 🔴 **G3 폐기 → G29: 거절 규칙을 항상 "남은 사람끼리 진행"으로 고정**(사용자 확정). `rejectRule` 선택·`CANCEL_ALL`·파기 그룹 거절 확인 다이얼로그 삭제, G9 "지금 시작" 조건에서 옵션 항목 삭제. 계약 반영(§0.3·§0.5·§1·§2·§2.3·§4·§5·§8·§9)은 backend 소유 — 미반영 | 🔴 **확정(backend-dev 2026-12-10)**: `rejectRule` **요청·응답 모두 삭제** — 생성 요청(보내면 무시, 에러 아님)·상세·받은 도전장·시작 대기. 생성 700 `거절 규칙을 다시 선택해주세요` 삭제. `canStartNow` 값의 뜻만 바뀜(키 유지). 3명+ `ruleSentence`·계약서 규칙 문장 = 항상 CONTINUE 문장(2명 본문 바이트 동일). 스키마 V18(`reject_rule` 컬럼 삭제). 한쪽만 배포 시 깨짐은 point-bet 계약 §0.6 |
