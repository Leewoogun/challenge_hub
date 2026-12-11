# API Contract — 챌린지 만들기 단계 재구성

- **feature-id**: challenge-create-steps
- **상태**: confirmed
- **최종 수정**: 2026-12-11 by pm-lead

## 엔드포인트 요약

**변경 없음.** 화면 단계만 나눈다. 생성 요청은 [point-bet 계약](../point-bet/api-contract.md) §2 의 `POST /api/v1/challenges` 그대로 — 마지막 단계(서명)에서 한 번 보낸다. 잔액 조회 `GET /api/v1/users/me` 도 그대로.

- 서버 에러 문구는 이미 해요체라 말투 통일(spec S3)과 충돌하지 않는다.

## 협의 이력
| 일시 | 작성자 | 변경 |
|------|-------|------|
| 2026-12-11 | pm-lead | 초안·확정 — UI 전용 feature, API 변경 0 |
