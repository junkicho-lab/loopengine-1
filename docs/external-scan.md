# 외부 스캔 — 커넥트(MCP) 부품 실습 산출물

> WebSearch(외부 통로)로 "loop engineering 2026" 최신 자료를 루프 안으로 끌어온 결과.
> 이것이 커넥트 부품의 핵심: AI가 자기 머릿속에 갇히지 않고 **바깥 데이터를 루프 입력으로** 쓴다.
> 수집일: 2026-06-18

## 1. 우리 자료(영상)와 외부 합의가 일치하는 부분 ✅
- **프롬프트 → 루프 전환**: 2026년엔 "더 날카로운 프롬프트"보다 "루프 설계"가 최고 레버리지. 영상과 동일.
- **만들기 + 검사 분리의 가성비**: "스케줄 자동화 1개 + 검증 에이전트 1개면 풀 자율 에이전트 비용의 일부로 대부분의 가치를 잡는다." → 우리가 critic으로 실습한 그것.
- **Human-in-the-loop 체크포인트**: 외부 자료도 핵심 가드레일로 명시. 영상의 "검증은 사람 몫"과 일치.

## 2. 우리 자료에 없던 새 지식 🆕 (커넥트가 발견한 것)
- **루프의 *내부* 5단계**: Perceive → Reason → Plan → Act → Observe.
  - 주의: 이건 영상의 "5개 *부품*"(오토메이션·워크트리·스킬·커넥트·서브에이전트)과 **다른 5다.**
  - 부품 = 인프라(루프를 떠받치는 구조) / 단계 = 루프 한 바퀴의 내부 사이클. 둘은 별개 축.
- **자율을 *제한*하는 가드레일 묶음** ← 우리 SKILL.md에 빠진 것:
  - hard iteration cap (반복 횟수 상한)
  - token/cost budget (토큰·비용 예산)
  - no-progress detection (진전 없음 감지)
  - circuit breaker (회로 차단기 — 폭주 시 강제 중단)
  - 우리 SKILL.md엔 "종료 조건"과 "사람 검증"은 있으나 위 4개는 없음.
- **Claude Code `/goal` (v2.1.139, 2026-05-12)**: 완료 조건을 걸면 그게 충족될 때까지 자율로 도는 네이티브 루프. 우리 규칙 "종료 조건 먼저 정하라"의 도구판.

## 3. 감독관 판단 대상 (이 스캔이 루프에 되먹임하는 것)
외부 스캔이 SKILL.md의 **갭 1개**를 짚어냄: "종료 조건"만으로는 폭주를 못 막는다 →
**가드레일 4종(반복 상한·비용 예산·진전없음 감지·회로차단기)** 을 규칙에 추가할지 감독관이 결정.

## 출처 (Sources)
- [Agentic Loops: From ReAct to Loop Engineering (2026 Guide) — Data Science Dojo](https://datasciencedojo.com/blog/agentic-loops-explained-from-react-to-loop-engineering-2026-guide/)
- [What Is Loop Engineering? Prompt to Harness Engineering — Tosea.ai](https://tosea.ai/blog/loop-engineering-ai-agents-complete-guide-2026)
- [Loop Engineering: Built as Loops, Not Prompts — Shaam Blog](https://shaam.blog/articles/loop-engineering-ai-agents)
- [Loop Engineering: The Quiet Revolution — Alphamatch](https://www.alphamatch.ai/blog/loop-engineering-ai-coding-2026)
- [Understanding the Agentic Loop — Medium](https://medium.com/@l0veday/understanding-the-agentic-loop-the-architecture-of-autonomous-ai-39ff76bb5758)
- [The Agent Loop: How AI Agents Actually Work — You.com](https://you.com/resources/the-agent-loop-how-ai-agents-actually-work-and-how-to-build-one)
