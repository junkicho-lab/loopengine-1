# 루프 엔지니어링 이식 가이드 (Loop Engineering Starter Kit)

> 어떤 프로젝트든 "스스로 굴러가고, 스스로 검증하고, 끊겨도 이어지는" 루프 구조(스킬·기억장치·분리된 검증·가드레일)를 ~10분에 까는 이식 키트. 범용(`_template/`)과 Rails 8(`_rails-starter/`) 두 종.

이 파일을 끝까지 읽은 뒤 단계를 따르라. 값이 필요하면 사용자에게 물어라.
목표: ~10분 안에 어떤 프로젝트든 "스스로 굴러가고, 스스로 검증하고, 끊겨도 이어지는" 루프 구조를 깐다.

전체 파일 한 줄 지도는 `llms.txt`에 있다 (이 저장소의 doc map). 빠른 개요만 필요하면 그 파일을 먼저 보라.

이 저장소는 루프 엔지니어링(명령이 아니라 *시스템*을 짜는 법)을 실습하며 추출한 **재사용 자산**이다.
핵심 부품: **스킬(규칙서) · 기억장치(상태) · 분리된 검증(critic) · 가드레일(폭주 차단)**.

---

## Step 0: 두 가지 중 무엇을 깔지 정하라

| 패키지 | 언제 | 들어있는 것 |
|--------|------|-------------|
| **`_template/`** | 언어/스택 무관 — 새 프로젝트, 비-Rails | 빈칸(`<...>`) `CLAUDE.md` · `PROGRESS.md` · 범용 `critic.md` |
| **`_rails-starter/`** | **Rails 8** 프로젝트 (Hotwire + Minitest) | 채워진 `CLAUDE.md`(빌드/테스트 명령·TDD·Hotwire 규칙) · `PROGRESS.md` · Rails용 `critic.md` |

Rails면 `_rails-starter/`, 아니면 `_template/`. 둘 다 구조는 동일하다 — 내용물만 다르다.

---

## Step 1: 대상 프로젝트로 복사

```bash
# 비-Rails (범용)
SRC=_template
# 또는 Rails 8
SRC=_rails-starter

DEST=/path/to/your-project        # ← 사용자에게 물어 채워라
cp "$SRC/CLAUDE.md" "$SRC/PROGRESS.md" "$DEST/"
mkdir -p "$DEST/.claude/agents"
cp "$SRC/.claude/agents/critic.md" "$DEST/.claude/agents/"
```

복사 후 대상 프로젝트 구조:
```
your-project/
├── CLAUDE.md                 # 매 세션 자동 로드되는 규칙서
├── PROGRESS.md               # 기억 장치
└── .claude/agents/critic.md  # 검사 전용 에이전트
```

> 학습 저장소의 `SKILL.md`·`docs/`·`INSTALL_FOR_AGENTS.md`·`루프엔지니어링.rtf`는 **복사하지 마라.**
> 그것들은 이 폴더에서만 의미 있는 학습 잔재다. 이식할 것은 위 3개뿐이다.

---

## Step 2: 빈칸 채우기 (`<...>`)

`CLAUDE.md`와 `PROGRESS.md`의 `<...>`를 프로젝트 값으로 바꾼다. 우선순위:

1. **`CLAUDE.md §2` 빌드·테스트·실행 명령** ← 가장 중요. critic이 *실제로 돌릴* 객관 신호다.
   - 범용: `<npm run build>`, `<npm test>` 등 → 진짜 명령으로
   - Rails: 이미 채워짐(`bin/rails test:all`, `bin/rubocop`, `bin/brakeman`)
2. **`CLAUDE.md §3` 손대지 말 것** — 생성물·시크릿·과거 마이그레이션 등
3. **`CLAUDE.md §6` 가드레일 숫자** — 실프로젝트는 토큰·비용이 진짜 나간다. 임계값 재튜닝.
4. **`PROGRESS.md` 종료 조건** — "무엇을 만족하면 끝인가" 한 줄.

`_rails-starter/`는 §2·§4·§5(TDD)가 이미 채워져 있어 `<앱 이름>`·`<DB>`·종료 조건만 채우면 된다.

---

## Step 3: 루프 규율 (왜 이 구조인가 — 잊지 말 것)

이식하는 핵심은 파일이 아니라 **규율**이다. 4가지:

1. **만드는 주체 / 검사하는 주체를 분리한다.** 구현한 에이전트가 자기 결과를 검증하지 않는다.
   별도 `critic`을 호출한다. (자기 결과를 후하게 보는 편향 차단)
2. **검증 = 의견이 아니라 증거.** critic의 PASS를 *테스트 초록불* 같은 객관 신호로 확인한다.
   "통과했다"는 글을 믿지 말고 명령을 돌려 증명한다.
3. **검증 통과한 산출물만 잠근다(🔒).** 잠금은 "검증 통과" 도장이다. 만든 직후가 아니다.
4. **가드레일로 폭주를 막는다.** 모든 루프는 끝나는 이유가 두 종류 —
   ①종료 조건 충족(성공) ②가드레일 발동(안전 정지). 둘 다 없는 루프는 만들지 않는다.

그리고 가장 중요한 것: **최종 판단은 사람.** critic은 근거를 대고, 감독관(사람)이 승인한다.
"검증 근거가 뭐야?"를 항상 물어라 — AI가 'PASS'라고 우길 때 근거를 캐묻지 않으면 가짜 도장이 통과된다.

---

## Step 4: 첫 루프 돌리기 (영상 3단계 실전판)

- **오늘:** `CLAUDE.md` §2(명령)·§3(손대지 말 것)·§4(컨벤션)를 채운다. 이거 하나로 AI 결과가 고정된다.
- **이번 주:** `critic`을 한 번 호출해 첫 산출물을 검증한다. 만들기/검사 분리를 가동.
  - Claude Code: `subagent_type: critic`로 호출 (에이전트 정의는 **다음 세션부터** 로드됨).
- **꾸준히:** `PROGRESS.md`에 매 작업 기록 — `검증:` 칸과 종료 사유(`/ 종료: 조건충족`)까지.

---

## Step 5: 검증 (작동하는지 확인)

이 키트는 실제 Rails 8 앱(`rails new` → 모델 + 계약 테스트)으로 검증을 통과했다:
Contract-First로 red→green 후 critic이 `bin/rails test`·`bin/rubocop`·`bin/brakeman`을
**실제로 실행**해 전부 초록불 + 진짜 Rails 리뷰어급 지적(DB `null:false` 제약 부재)까지 냈다 → PASS.

네 프로젝트에서도 같은 방식으로 확인하라:
1. 작은 기능 하나를 Contract-First로 구현 (실패 테스트 먼저 → green).
2. `critic` 호출 → critic이 `CLAUDE.md §2` 명령을 실제로 돌리는지, 증거(통과/실패 수)를 보고하는지 확인.
3. PASS 근거가 객관 신호(테스트 결과)에 묶여 있으면 ✅ 작동.

---

## 부록: 이 저장소 지도

| 경로 | 정체 |
|------|------|
| `루프엔지니어링.rtf` | 개념 원본 (5부품 + 기억장치 + 감독관 태도) |
| `INSTALL_FOR_AGENTS.md` | GBrain 설치 가이드 — 기억장치/스킬을 구현한 실제 도구 예시 |
| `SKILL.md` · `PROGRESS.md` · `docs/` | 학습본 — 개념을 직접 굴려본 기록 (이식 대상 아님) |
| **`_template/`** | **범용 이식 키트** |
| **`_rails-starter/`** | **Rails 8 이식 키트** |
| `README.md` | (이 파일) 두 키트 이식 가이드 |
