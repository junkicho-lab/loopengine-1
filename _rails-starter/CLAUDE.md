# CLAUDE.md — <Rails 앱 이름>

> Claude Code가 매 세션 자동 로드한다. 프로젝트의 "어떻게 돌아가는가 + 규칙"을 한 곳에.
> `<...>`만 네 앱 값으로 바꾸면 된다.

---

## 1. 이 프로젝트는 무엇인가
Ruby on Rails 8 웹 애플리케이션. <한 줄: 무엇을 하는 앱인가>.
스택: Rails 8 · Hotwire(Turbo + Stimulus) · Tailwind CSS · <DB: PostgreSQL/SQLite> · Minitest + Capybara.

## 2. 빌드·테스트·실행 명령 (← critic이 실제로 돌릴 객관 신호)
- 설치/준비: `bin/setup` (또는 `bundle install && bin/rails db:prepare`)
- 개발 서버: `bin/dev` (Procfile.dev — Rails + Tailwind watch)
- 단위/통합 테스트: `bin/rails test`
- 시스템 테스트(Capybara): `bin/rails test:system`
- 전체 테스트: `bin/rails test:all`
- 린트(Omakase): `bin/rubocop`
- 보안 스캔: `bin/brakeman --no-pager`
- DB 마이그레이트: `bin/rails db:migrate` / 롤백: `bin/rails db:rollback`

> **검증 기준은 의견이 아니라 위 명령의 결과다.** "통과" = `bin/rails test:all` 초록불 + `bin/rubocop` 0 offense + `bin/brakeman` 0 warning.

## 3. 아키텍처 / 절대 건드리면 안 되는 것
- `app/models/` — Active Record (비즈니스 로직은 여기, fat model / skinny controller)
- `app/controllers/` — RESTful 리소스 (7개 표준 액션 우선, strong params 필수)
- `app/views/` — ERB + Turbo Frames/Streams + Stimulus 컨트롤러
- `db/migrate/` — 마이그레이션
- `test/` — Minitest. fixtures(`test/fixtures/`)는 Rails 기본, factory 대신 사용
- **손대지 말 것:**
  - `db/schema.rb` — 자동 생성물. 직접 수정 금지, 마이그레이션으로만 변경
  - **이미 커밋·배포된 과거 마이그레이션** — 수정 금지, 새 마이그레이션 추가로만
  - `config/credentials.yml.enc` / `master.key` — 함부로 건드리지 않기
  - `config/master.key`·`.env` 등 시크릿 — 절대 커밋·로그 금지

## 4. 코드 컨벤션
- **rubocop-rails-omakase** 규칙 준수 (`bin/rubocop` 통과). 들여쓰기·따옴표·구조 전부 여기 따름.
- RESTful 라우팅 — 커스텀 액션보다 리소스 분리 우선.
- **Hotwire-first**: 무거운 JS 대신 Turbo + Stimulus. SPA 프레임워크 도입 금지.
- 강한 파라미터, `before_action` 필터, scope 활용. N+1 주의(`includes`).
- 뷰는 partial로 분해, Turbo Frame ID 규칙 일관되게.

---

## 5. 작업 규칙 (Iron Laws) — 협상 불가
1. **만드는 주체 / 검사하는 주체를 분리한다.** 구현 에이전트가 자기 코드를 검증하지 않는다. `.claude/agents/critic.md`로 검토.
2. **매 작업 후 `PROGRESS.md`에 기록한다.** 형식: `[날짜] 한 일 → 결과 / 검증: (누가·근거) / 다음`. 검증 칸 비우지 않기. 루프 종료 시 `/ 종료: 조건충족` 또는 `/ 종료: ⛔가드레일(종류)@N바퀴`.
3. **검증을 통과한 산출물만 잠근다(🔒).** 근거는 객관 신호 — `bin/rails test:all` + `bin/rubocop` + `bin/brakeman` 통과.
4. **종료 조건을 먼저 정한다.** 작업 전 "무엇을 만족하면 끝인가" 한 줄.
5. **Contract-First TDD**: 실패하는 테스트(계약)를 먼저 쓰고(Phase 0), 그걸 통과시키는 구현을 한다. **테스트 없이 모델·컨트롤러 추가 금지.**
6. **Human-in-the-loop: 최종 판단은 사람.** critic은 테스트 결과를 근거로 대고, 사람이 승인한다.

## 6. 가드레일 — 폭주 방지 4종 (Rails 기준 튜닝)
> 임계값 규약: "N까지 허용, N 초과 시 정지". 모든 루프는 끝나는 이유 2종 — ①종료조건 충족 ②가드레일 발동.

| 가드레일 | 무엇 | 임계값 |
|----------|------|--------|
| 반복 상한 | 최대 N바퀴 | red→green 수정 루프 **3바퀴 초과 시** 사람 호출 |
| 비용 예산 | *누적* 호출 상한 | 작업당 서브에이전트 호출 **누적 5회 초과** 시 사람 호출 |
| 진전 없음 | 같은 실패 반복 | **같은 테스트가 2회 연속 같은 이유로 red**면 중단·사람 호출 |
| 회로 차단기 | *즉발* 이상 신호 | **마이그레이션 되돌릴 수 없는 변경**·한 번에 파일 **5개 초과** 변경·`db:schema` 충돌 시 즉시 정지·승인 대기 |

## 7. 감독관 체크리스트
- [ ] `bin/rails test:all`을 *내가* 초록불로 확인했는가? (critic 말만 믿지 않기)
- [ ] rubocop·brakeman 통과를 봤는가?
- [ ] 이 코드가 *왜* 도는지 이해하는가?
- [ ] 마이그레이션이 rollback 가능한가?
- [ ] 산출물이 늘수록 검토를 늘렸는가?

## 8. 표준 작업 절차 (루프 한 바퀴 = Contract-First TDD)
1. 종료 조건 1줄 작성
2. 발견: `PROGRESS.md`의 다음 할 일
3. **Phase 0**: 실패하는 테스트(계약) 작성 → red 확인
4. 구현: 테스트를 green으로 (만드는 역할)
5. 검증: critic 호출 → `bin/rails test:all` + `bin/rubocop` + `bin/brakeman` 실행, 비판 검토.
   가드레일 체크(§6): 임계값 초과면 중단·사람 호출. 실패 시 → 4번으로 되돌아감.
6. 사람 승인 → 🔒
7. `PROGRESS.md` 기록 (종료 사유 포함)
