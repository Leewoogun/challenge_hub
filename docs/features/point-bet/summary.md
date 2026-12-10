# 포인트 배팅 — Summary

- **feature-id**: point-bet
- **완료일**: 2026-12-10
- **상태**: **implemented** — 서버·앱·디자인 구현·테스트 완료. 🔴 **전 레포 미커밋 · 미배포 · 실기 미확인**
- **이슈**: [challenge-cmp #5](https://github.com/Leewoogun/challenge-cmp/issues/5) (+ #4 후속 G29 동봉)

## 구현 개요

내기를 **텍스트 또는 포인트 중 하나**로 고를 수 있게 됐다. 가입하면 1,000,000 포인트를 받고(기존 가입자도 배포 시 지급), 포인트 내기는 **서명하는 순간 차감**돼 묶이고, 챌린지가 끝나면 서버가 **판돈을 `WIN`·`DRAW` 인 사람 수로 나눠 지급**한다(없으면 소멸). 나누어떨어지지 않으면 카카오페이 1/N 처럼 나머지를 한 사람이 받아 **판마다 지급 합계가 판돈과 정확히 같다.** 시작 못 한 판(파기·취소·만료·탈퇴자의 보낸 판)은 환불된다. 같은 작업에 그룹 챌린지 **거절 규칙 고정(G29)** — 선택지 없이 항상 "남은 사람끼리 진행" — 이 함께 실렸다.

## 엔드포인트 (계약 confirmed — 하위 호환 없음)

| Method | Path | 변경 | 상태 |
|---|---|---|---|
| GET | `/api/v1/users/me` | `points` 추가 | implemented |
| POST | `/api/v1/challenges` | `betType`·`betPoint` 추가, 신청자 차감 · 비정수 `betPoint` 700(P19) · `rejectRule` 삭제(G29) | implemented |
| GET | `/api/v1/challenges/{id}` | 내기 3필드 · `pot` · `participants[].payout` · `settlementSentence`(P15) · `rejectRule` 삭제 | implemented |
| POST | `/challenges/{id}/accept` | 수락자 차감, 잔액 부족 705 | implemented |
| POST/DELETE | `/reject` · `/start` · DELETE `/{id}` · 만료 배치 · 탈퇴 | 환불(P13·O1) — shape 무변경 | implemented |
| POST | `/challenges/{id}/forfeit` | 종료되면 정산 — shape 무변경 | implemented |
| GET | `/challenges/received` · `/waiting` · `/active` · `/history` | 내기 3필드(`bet` → 통일), `/active`·`/history` `myPayout` | implemented |
| GET | `/friends/{id}/record` · `/friends/{id}/challenges` | 내기 3필드 | implemented |

> 🔴 **서버·앱 동시 배포 필수** — `bet` 필드 이름이 바뀌고 `betContent` 가 nullable 이 돼, 한쪽만 나가면 목록·상세 파싱이 깨진다(계약 §0.6). **V15·V16(그룹 챌린지)·V17·V18 이 한 배포에 같이 실린다** — 백업 필수.

## 화면 / UI 변경

- **생성**: 내기 토글 `직접 적기` / `포인트 걸기`, 포인트 입력(천 단위 쉼표, 잔액 표시, 초과 시 에러), 계약서 `1인당 n 포인트`. 🔴 G29 — `누가 거절하면` 선택 카드 삭제, step 2 `거절 시` 행은 3명 이상이면 고정 라벨.
- **맹세**: 내기·정산 행(서버 `settlementSentence`), 잔액 충분이면 `서명하면 n 포인트가 바로 빠져요`, 부족이면 안내 카드(거절 버튼 없음, P17).
- **상세**: 판돈 행(서버 `pot`), 내 `받은 포인트 +n / 0`, 그룹 결과 카드에 사람별 `+금액`, 기권 다이얼로그 `걸었던 포인트는 돌려받지 못해요.`(P16). 파기 분기 문구 삭제(G29).
- **카드**: 홈 진행 중·받은 도전장·시작 대기·보관함·친구 전적에 `내기: 10,000 포인트`, 홈 결과·보관함 카드에 `받은 포인트`.
- **홈**: 그룹 거절 확인 다이얼로그 삭제(G29) — 그룹도 바로 거절.
- **마이페이지**: 프로필 카드 아래 `내 포인트` 줄(눌리지 않음, 진입마다 조회, P18).

## 주요 변경 파일

**백엔드** (challenge-server, 미커밋 — 수정 61 · 신규 20):
- `app/src/main/resources/db/migration/V17__point_bet.sql` — `users.points`(CHECK ≥ 0), `point_ledger`, 챌린지 `bet_type`·`bet_point`·`burned_point`, 참가자 `payout`, 기존 사용자 지급 + 검증 `DO` 블록
- `app/src/main/resources/db/migration/V18__fixed_reject_rule.sql` — `reject_rule` 컬럼 삭제(G29)
- `domain/model/.../point/PointSettlement.kt` — 정산 순수 함수(받는 사람 = `outcome ∈ {WIN, DRAW}` 한 줄)
- `service/.../point/PointService.kt` — 잔액 변경의 유일한 통로(`propagation = MANDATORY`)
- `service/.../challenge/ChallengeJudgementService.kt` — 정산 호출 위치(`judge` 하나)
- `controller/.../challenge/dto/BetWire.kt` · `StrictBetPointDeserializer.kt`

**모바일** (challenge-app `feature/포인트#5`, 미커밋 — 수정 98 · 신규 14 · 삭제 2):
- 도메인 `Bet` sealed(`Text` / `Point`) — 내기 필드를 전 모델 `bet: Bet` 로 통일
- 원격 `BetTypeDto` + `betOf()` 조합 검증 한 곳
- 화면: 생성·맹세·상세·카드·마이페이지 (`InsufficientPointsCard`, `MyPointsCard`, `ContractCard.settlementSentence` 슬롯)

**디자인** (Lovable, 미커밋 — 수정 10 · 신규 2): `src/lib/point.ts`, `src/components/PointParts.tsx`, 생성·맹세·상세·마이페이지·보관함·홈 route, G29 반영(`group.ts`·`GroupParts.tsx`).

## 테스트 결과 (pm 이 XML 직접 집계)

- **백엔드**: **926/926 passed, 0 skipped**(colima Testcontainers, XML 2026-12-10 16:29). 정산 경우표 6행·P9 나머지·불변식 `Σ payout + burned_point = pot`·`points = Σ 원장`·멱등을 테스트로 고정. throwaway PG16 실기동 2회 — V16 시드 위 V17·V18 적용, 잔액 부족 700 → POINT 생성·수락 → 1:1 기권 정산(20,000/0, 잔액 1,010,000/990,000), 비정수 `betPoint` 5종 700, `CANCEL_ALL` 전송 무시, `points≠Σ원장` 0건.
- **모바일**: 이번 실행분 **iOS 673/673 · Android 644 + JVM 29 = 673/673, 0 skipped**(18개 모듈, 2026-12-10 16:34~16:37). iOS 테스트 컴파일을 막던 백틱 테스트명 22건 이름 정정(내용 무변경). 추가된 main 코드에 분배 계산(나눗셈·floor) 0건.
- **디자인**: tsc 0 · eslint 12파일 0 · vite build 성공 · 헤드리스 Chrome 육안.
- 🔴 **실기기·로컬 서버 연동 육안 확인 0회** — 앱 화면은 Compose Preview 로만 확인했다.

## 결정 사항

| 결정 | 근거 |
|---|---|
| **정산 = 판돈 ÷ (`WIN`·`DRAW` 인원), 없으면 소멸**(P8) | 규칙 한 줄로 승패·무승부·전원 패배·기권 조합이 전부 닫힌다. 정산은 판정값만 읽는다 — 판정 규칙 사본 0 |
| **나머지는 한 사람이 전부**(P9, 카카오페이 방식) | 올림(포인트 생성)·내림 소멸·소수점(문제를 0.01 로 옮길 뿐) 기각. 실제 돈 정산을 염두에 두고 판마다 합계를 맞춘다 |
| **서명 시 즉시 차감**(P6) | 판정 때 잔액이 모자라는 일이 없다 |
| **기권자는 어떤 경우에도 못 돌려받는다**(P10·P11) | 질 것 같을 때 기권해 포인트를 지키는 탈출구를 막는다. 텍스트 내기 G22 와는 다르다 |
| **탈퇴 O1~O5 backend 제안 채택** | 포인트가 어디에도 영원히 묶이지 않고, 정산 입력이 `outcome` 하나로 유지된다 |
| **잔액은 `UserEntity` 에 매핑하지 않음**(backend) | 로그인의 전 컬럼 UPDATE 가 다른 트랜잭션의 차감·지급을 옛 값으로 덮는다 — native 쿼리 두 개로만 읽고 쓴다 |
| **G29 거절 규칙 고정을 이번에 동봉**(P20) | 생성 화면·계약서 문장을 한 번만 고친다. 커밋이 #5 에 #4 후속을 섞는다 — 같은 파일이라 분리 불가 |

## 미해결 이슈

- [ ] 🔴 **전 레포 미커밋 · 미배포** — server 수정 61·신규 20 / app `feature/포인트#5` 수정 98·신규 14·삭제 2 / Lovable 수정 10·신규 2. 배포 = **V15·V16·V17·V18 한 번에**, 백업 + 서버·앱 동시. 커밋 메시지에 G29(#4 후속) 동봉을 명시
- [ ] 🔴 **실기 미확인** — 생성(토글·잔액 초과)·맹세(충분/부족)·상세(판돈·받은 포인트·그룹 결과)·마이페이지 잔액·G29 생성/거절 흐름. 실서버 왕복 0회
- [ ] 🟡 **그룹 알림 문구 확정 때 `NotificationMessages` 의 `GroupNotice.RejectedCanceled` 분기 삭제** — G29 로 도달 불가가 됐다(무해)
- [ ] 🔵 **실제 돈 정산 방식 미정** — 앱 안 충전·환전은 두지 않는 전제(P14). O5(탈퇴 후 재가입 시 1,000,000 재지급)도 이때 다시 본다
- [ ] 🟢 DB 가 막지 못하는 불변식 1개 — TEXT 판 참가자 `payout` non-null(테이블 간 제약). 쓰는 경로가 `settle` 하나이고 도메인이 거부한다
- [ ] 🟢 탈퇴 경로 "잠근 건수 = 지운 건수" `check` 가 경합으로 깨지면 500 — 설계 의도, 확률 극히 낮음
- [ ] 🟢 마이페이지 첫 진입(프로필 캐시 없음) 시 `/users/me` 2회 호출 — 잔액을 캐시하지 않기로 한 결과

## 참조
- [spec.md](./spec.md) — 규칙 P1~P20
- [api-contract.md](./api-contract.md)
- [design.md](./design.md)
- [backend-report.md](./backend-report.md)
- [mobile-report.md](./mobile-report.md)
- [change-log.md](./change-log.md)
- 함께 실린 변경: [group-challenge G29](../group-challenge/spec.md) · [group-challenge change-log](../group-challenge/change-log.md)
