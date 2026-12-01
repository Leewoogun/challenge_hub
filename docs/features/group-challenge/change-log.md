# Change Log — group-challenge

API 계약([api-contract.md](./api-contract.md))이 `confirmed`(2026-11-18) 된 뒤의 변경만 적는다.

| 일시 | 작성자 | 변경 | wire 영향 |
|------|-------|------|-----------|
| 2026-11-18 | backend-dev (gc-backend) | §9 받은 도전장 `members[]` 정의에 `isChallenger` 추가 — gc-mobile 이 T-M1 작성 중 적발. 서버 `MemberDto` 는 처음부터 이 키를 실어 보냈다(§8 시작 대기와 같은 DTO, `WireShapeContractTest` 의 `memberKeys` 가 두 응답 모두에서 고정). 문서를 실제 wire 에 맞춘 정정이다. 받은 도전장에서는 항상 `false` | 없음 |
| 2026-11-18 | backend-dev (gc-backend) | §10 `GET /challenges/active` `others[]` 에 `profileImageUrl: String?` 추가 — gc-mobile 요청(T-M5). design §5.3 의 3명+ 진행 중 카드 `함께하는 사람` 행이 미니 아바타 스택(28dp)을 그리는데 값이 없었다. §8·§9 MemberDto 와 같은 의미(카카오 프로필 없으면 null). 서버 반영: `ActiveOtherView`·`ActiveChallengeOtherDto`, WireShapeContractTest 키(null 이어도 키 존재) + `ActiveChallengeServiceTest` 값 전달 1건 | 키 추가(additive) |
