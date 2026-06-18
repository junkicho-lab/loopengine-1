# PROGRESS — <Rails 앱 이름>

> 루프의 **기억 장치**. 끊겨도 이 파일만 보면 그 지점부터 이어갈 수 있다.
> 규칙: 앞 기록은 잠금 — 고치지 말고 새 줄로 "되돌아간다"고 적기.
> 로그 형식: `[날짜] 한 일 → 결과 / 검증: (누가·근거) / 다음 할 일`  (검증 칸 비우지 말 것)
> 루프 종료 시: `/ 종료: 조건충족` 또는 `/ 종료: ⛔가드레일(종류)@N바퀴`  (종류 ∈ {반복상한, 비용, 진전없음, 회로차단기})

---

## 🎯 종료 조건 (Done)
<예: "사용자 회원가입/로그인 기능 — bin/rails test:all 통과 + rubocop/brakeman 0 + 시스템 테스트로 가입→로그인 플로우 green">

---

## 📍 현재 상태
- **단계:** <예: 회원가입 모델 Phase 0(실패 테스트) 작성 중>
- **다음 할 일:** <예: User 모델 validation 테스트 red 확인 후 구현>
- **재개 방법:** `bin/dev`로 서버, `bin/rails test test/models/user_test.rb`로 해당 테스트만. critic 호출: `subagent_type: critic`로 "이 변경 검증해줘".

---

## 🗂 산출물 체인 (🔒 = 검증 통과 후 잠금 = test:all + rubocop + brakeman green)
| 순서 | 산출물 | 상태 |
|------|--------|------|
| 1 | <예: User 모델 + 테스트> | ⬜ 대기 |
| 2 | <예: 회원가입 컨트롤러 + 시스템 테스트> | ⬜ 대기 |

---

## 📝 로그
- [YYYY-MM-DD] <예: User 모델 Phase 0 테스트 작성> → <red 확인(3 failures)> / 검증: 미실시(red 단계) / 다음: validation 구현
- [YYYY-MM-DD] <예: User validation 구현> → <green(3 passing)> / 검증: critic, `bin/rails test`=12 passing·`bin/rubocop`=0·`bin/brakeman`=0 / 종료: 조건충족 / 다음: 컨트롤러

---

## 🔭 백로그 (선택 — 종료 조건 아님)
- [ ] <나중에: 비밀번호 재설정, OAuth 등>
