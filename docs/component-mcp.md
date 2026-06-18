# 커넥트(MCP) 심화 설명

**① 커넥트(MCP)란** — MCP(Model Context Protocol)는 AI를 외부 도구·데이터에 연결하는 표준 규약이다. 루프의 5개 부품 중 "커넥트"에 해당하며, AI가 자기 머릿속 지식에만 갇히지 않고 웹검색·Drive·Notion 같은 외부 세계의 데이터를 루프 안으로 끌어오게 해준다. 한마디로 AI와 바깥 도구를 잇는 연결선이다.

**② 영상의 예 (Remotion 영상 렌더링)** — 영상에서는 Remotion MCP를 붙여, AI가 직접 영상 코드를 렌더링해 결과물(영상 파일)을 만들어내는 장면이 나온다. AI가 텍스트 답만 뱉는 게 아니라 외부 렌더링 도구를 호출해 실제 산출물을 뽑는 것이 커넥트의 힘이다.

**③ GBrain 가이드의 MCP 사용처** — INSTALL_FOR_AGENTS.md를 보면 `run_onboard` MCP op(admin scope)가 있다. 원격·연합 브레인 설치에서 thin-client 에이전트가 OAuth 인증된 MCP를 통해 브레인 건강도를 점검하고 정비를 원격으로 실행한다. LLM을 쓰는 보호 핸들러는 `run_protected_onboard` 스코프를 추가로 요구한다.

**④ 이 학습 폴더에서의 실습법** — (1) `isolation: worktree`로 격리된 이 워크트리에서 웹검색 MCP를 붙여 PROGRESS.md의 "다음 할 일"에 외부 데이터를 공급해본다. (2) Notion/Drive MCP를 연결해 검증 결과를 외부에 기록하고, 만든 에이전트와 검토 에이전트를 분리(규칙 #1)해 커넥트와 서브에이전트를 함께 굴려본다.
