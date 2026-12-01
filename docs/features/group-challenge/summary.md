# 그룹 챌린지 — Summary

- **feature-id**: group-challenge
- **완료일**: 2026-11-18
- **상태**: **implemented** — 서버·앱·디자인 구현·테스트 완료. 🔴 **전 레포 미커밋 · 미배포 · 실기 미확인** · 🟡 그룹 알림 문구(계약 §15) 사용자 확인 대기
- **이슈**: challenge-app #4 (2단계 / 2 — 선행 [group-challenge-schema](../group-challenge-schema/summary.md))

## 구현 개요

1:1 챌린지를 **3~5명이 함께 거는 그룹 챌린지**로 넓혔다. 1:1 은 "참가자 2명인 그룹"으로 같은 코드·같은 판정을 탄다(G2). 신청자가 친구 1~4명을 골라 초대하고, 3명 이상이면 거절 시 규칙(전체 파기 / 남은 사람끼리)을 고르며 그 규칙이 계약서 문장에 들어간다. 전원이 응답하면 자동 시작, 응답하지 않는 사람이 있으면 신청자가 "지금 시작"으로 남은 사람끼리 시작할 수 있다. 판정은 *인증한 사람 전원 승, 못 한 사람 패*. 홈에 **"시작 대기"** 섹션이 생겼다(1:1 보낸 도전장 포함).

## 엔드포인트 (계약 confirmed — 하위 호환 없음)

| Method | Path | 변경 |
|---|---|---|
| POST | `/challenges` | `opponentIds[]`(1~4) + `rejectRule` |
| POST | `/challenges/{id}/accept` · `/reject` | 마지막 응답이면 자동 시작/파기(§0.5 전이표) |
| POST | `/challenges/{id}/start` | **신규** "지금 시작"(G9) |
| POST | `/challenges/{id}/forfeit` | 3명+ 는 기권자만 LOSE, 남은 1명이면 종료(G4·G16) |
| GET | `/challenges/{id}` | `participants[]`(인증 병합) + `rejectRule` · `canStartNow` · `ruleSentence` |
| GET | `/challenges/{id}/verifications` | 🔴 **삭제**(상세에 병합) |
| GET | `/challenges/waiting` | **신규** 시작 대기(G19·G20) |
| GET | `/challenges/received` · `/active` · `/history` | `members[]` · `others[]` · 참가자 정보 |
| GET | `/friends/{id}/challenges` | `myResult` = **쌍 결과**(G6) + `participantCount` · 진행 중 `myResponse`(G27) |

> 🔴 **서버·앱 동시 배포 필수** — 한쪽만 나가면 생성뿐 아니라 상세·홈이 깨진다(계약 §0.6). 사용자 상시 방침(친구 한정 → 호환 계층 없음).

## 화면 / UI 변경

- **생성**: 친구 다중 선택(최대 4, 선택 순서 = 초대 순서) · 3명+ 거절 규칙 카드 · 계약서 `함께하는 사람` · `거절 시` 행(문장 사본 없음, G24) · 친구 전적 진입은 미리 선택된 친구 step 에서
- **맹세**: 서명자 명단(G17 — **1:1 포함**) · 서버 `ruleSentence` · 거절자 한 줄 · CANCEL_ALL 거절 확인
- **상세**: N명 헤더·미션 카드 · 참가 현황(시작 전) · "지금 시작" 하단 바 + 바텀시트(G18, blur 없음) · 그룹 결과 카드 + 내기 방향(G21, 무승부+기권은 면제 G22) · 기권 문구 2종
- **홈**: "시작 대기" 섹션(G19·G20) · 받은 도전장 `나 포함 n명` · 3명+ 진행 중/결과 카드 `vs 민수 외 n명` + 아바타 스택
- **보관함·친구 전적**: N명 표시 · `{n}명 챌린지` 칩 · 진행 중 라벨 4종
- **표시**: 전원 패배 2명 "양측 패배" / 3명+ "전원 패배"(G23③)
- **Lovable**: 생성·맹세·상세·홈·보관함·친구 전적 확장(1차 `cd7bedf` 커밋, 확정분 미커밋)

## 테스트 결과

- **서버**: **815/815 passed, 0 skipped**(colima Testcontainers, cleanTest --no-build-cache). baseline `3dc7ad2` 760 → 삭제·개명 46(이름·이유 report) · 신규 100+. 판정 전수 **decideAll 279칸 · 응답 전이 186칸**(N=2·3·5) spec 오라클 대조, 친구 전적 쌍 판정 N=3 전수 + 불변식. 뮤테이션 **9/9 killed**. throwaway PG16 실기동 **36/36** — 옛 jar 로 만든 1:1 데이터를 새 jar 가 같은 값으로 읽음(39항목), 1:1 계약서 본문 바이트 동일, N=3·5 부분 수락 → 지금 시작/자동 시작 → 기권 → 판정 왕복. (실기동은 마지막 두 필드 추가 전 실행 — 그 두 필드는 통합 테스트가 고정)
- **모바일**(pm XML 직접 집계, 11-18 13시 이후 실행분): **Android 648/648 · iOS 552/552**, 실패·skip 0, 17개 모듈. 주요: detail 91 · home 45 · create 43 · oath 25 · remote:mapper 140(×2). `:composeApp` Android 컴파일 + **iOS framework link 성공**. ⚠️ 오늘 재실행되지 않은 모듈: friends list·search · ranking · mypage · login · core:utils 등(직접 변경 없음, 전체 컴파일은 통과)
- **Lovable**: tsc 0 · eslint(수정 파일) 0 · vite build 성공

## 결정 사항

결정 정본은 [spec.md](./spec.md) G1~G28. 요약:

| 묶음 | 결정 |
|---|---|
| 규칙 | G1 인증=승 · G2 1:1 통합 · G3 거절 규칙 선택+계약 문장 · G4·G16 기권(기권자 빼고 G1) · G9 "지금 시작" · G22 무승부+기권 내기 면제 |
| 범위 | G7 최대 5명 · G8 신청자와 친구 · G12 중복 제한 없음 · G14 `friend_records` 삭제 |
| 화면(사용자 선택) | G17 서명자 명단(B) · G18 하단 바+시트(B) · G19 시작 대기 섹션(A) · G20 1:1 보낸 도전장도 시작 대기 · G21 승패 갈림 카드(A) |
| pm 판정 | G23 셈법·계약 문장·표시 문구 · G24 규칙 문장 출처 = 서버 한 곳 · G25~G28 기권자 홈·쌍 둘 다 기권·친구 전적 탭·전적 반영 시점 · 1:1 거절 상세는 상대를 VS 에 유지 |
| 호환 | **하위 호환 없음**(사용자 상시 방침 — 메모리 기록) |

## 이번 feature 의 수확

1. **설계를 둘로 나눈 것이 증거를 만들었다** — ①은 "동작 변화 0" 을 바이트 비교로 증명했고, ②는 그 위에서 기능만 다뤘다. ②의 실기동이 "옛 jar 데이터를 새 jar 가 같은 값으로 읽는다" 로 다시 확인했다.
2. **판정·전이 규칙이 한 곳씩** — `ChallengeVerdict.decideAll`(판정) · `ChallengeResponses`(응답 전이·`canStartNow`). 앱은 서버 값만 그린다 — 규칙 사본 0.
3. **디자인 토큰을 앱과 대조하지 않은 오류 11곳** — Lovable px 를 그대로 옮겨 앱에 없는 `semibold*`·`medium11` 을 적었다. 모바일 구현 중 적발, design 이 일괄 정정하고 메모리에 기록.
4. **팀 메시지 엇갈림이 이번에도 최대 비용** — 백엔드가 장시간 작업 중 판정·회신을 못 받아 계약 confirmed 가 두 번 지연, 디자인 답 2건이 모바일에 안 닿아 재전송. 파일을 정본으로 대조하는 규율로 매번 복구됐다.

## 미해결 이슈

- [ ] 🔴 **전 레포 미커밋 · 미배포** — server 81 · app 145(`feature/그룹챌린지#4`, `git mv` 2건은 staged) · Lovable 9. 🔴 **배포 = 서버·앱 동시 + 백업 필수** — 이 배포에서 **V15(①)·V16(②)이 한 번에** 적용된다. V16 만 실패하면 V15 는 적용된 채 남고, V16 이후엔 옛 이미지가 기동하지 않는다 → 롤백 = 백업 복원 + 옛 이미지 태그(`deploy/README.md` §4-1). 배포 후 친구들에게 앱 업데이트 안내
- [ ] 🟡 **그룹 알림 문구(계약 §15) 사용자 확인** — 확정되면 서버 `NotificationMessages.ofGroup` 문자열만 바뀐다(앱 변경 0)
- [ ] 🔴 **실기 미확인** — N명 전 흐름(생성 → 부분 수락 → 지금 시작 → 인증 → 기권 → 판정) · 1:1 회귀(서명자 명단·시작 대기 외 동일) · 작은 서명 칸 `불러오기 실패` 줄바꿈 · 5명 상세 길이·사진 배치
- [ ] 🟢 서명한 초대자가 시작 전 탈퇴하면 서명자로 남는다(기존 정책 유지, 관측된 문제 없음)
- [ ] 🟢 동시성(수락·시작·기권 동시) 은 행 잠금 + 코드 판독 근거뿐, 동시 요청 테스트 없음
- [ ] 🟢 앱 `ChallengeCardInfo` 의 홈/보관함 구분이 암묵적 — 정리 후보
- [ ] 🟢 이름 정리 후보: 역할 `OPPONENT`, 결과 `BOTH_LOSE` wire 값(표시만 바꿨다)

## 참조
- [spec.md](./spec.md) · [design.md](./design.md) · [api-contract.md](./api-contract.md)(confirmed) · [change-log.md](./change-log.md) · [backend-report.md](./backend-report.md) · [mobile-report.md](./mobile-report.md)
