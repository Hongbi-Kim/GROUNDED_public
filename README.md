# GROUNDED (그라운디드): 건축 법령 AI 에이전트 서비스 (포트폴리오용)

> 법령 검색을 넘어, **대화형 상담 + 조문 근거 + 참조 관계 추적**까지 제공하는 AI 에이전트 서비스

👉🏻 [GROUNDED (건축 법령 AI 에이전트 서비스 바로가기)](https://grounded.thewavera.com/)

🔌 내 Claude·ChatGPT에 커넥터로 붙여 쓰기: `https://mcp-grounded.thewavera.com/mcp` ([연결 방법](#mcp--내-claudechatgpt에서-근거-조회)) · Claude 커넥터 디렉터리 등록 심사 중

![AI 건축법령 상담](assets/screenshots/chat.png)

## 목차

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [핵심 결과](#핵심-결과)
- [문제 해결 사례](#문제-해결-사례)
- [MCP — 내 Claude·ChatGPT에서 근거 조회](#mcp--내-claudechatgpt에서-근거-조회)
- [Tech Stack](#tech-stack)
- [Screenshots](#screenshots)
- [상세 문서](#상세-문서)
- [Public Code Snippets](#public-code-snippets)

## Overview

GROUNDED는 건축 인허가 관련 질의를 자연어로 입력하면, 관련 법령/자치법규 조문을 검색하고 근거를 확장한 뒤 실제 조문을 인용해 답변하는 법령 특화 AI 상담 서비스입니다. 1인 개발로 시작해 실사용 서비스로 배포·운영 중이며, 법령(5,000여 건)과 지자체 자치법규(13,500여 건)를 함께 다룹니다.

**왜 만들었나** — 법제처(law.go.kr)의 "자주 찾는 질문" AI 관련조항 매칭을 직접 검증했습니다(FAQ 830건 수집, 건축 관련 질의의 API 응답 확인). 건축 분야 커버리지가 거의 없고, 관련조항 5개를 나열할 뿐 답변이 없으며, **결정적 조문이 빠지는** 경우가 있었습니다(예: 대수선 정의는 있지만 그 정의가 위임한 시행령 제3조의2는 없음). 대화 맥락과 자치법규도 다루지 않았습니다. GROUNDED는 이 공백, 즉 실제 답변까지, 필요한 만큼, 결정적 조문 누락 없이, 대화형으로, 자치법규까지를 메우는 것을 목표로 합니다. → [배경 자세히](docs/challenges.md#배경--법제처-자체-ai도-아직-못-푸는-문제)

## Key Features

| 기능 | 내용 |
|---|---|
| 법률 쟁점 기반 검색 | 질문을 쟁점별로 나누고(예: "건폐율, 건축선") 원문·쟁점별·확장 검색어로 검색, 중복 등장 빈도로 재정렬 |
| 근거 수집 전략 판단 | 답변 전에 참조 조문 확장·지역 조례·담당부서 정보가 필요한지 판단, 질문 위험도에 따라 단정 수준 조절 |
| 참조 조문 추적 + 시각화 | 조문 속 내부/외부 참조를 따라 검색에 안 잡힌 근거 확보, 참조 관계 그래프 페이지 |
| 대화형 멀티턴 상담 | "그럼 주차장은?" 같은 후속 질문을 이전 맥락으로 재작성, 확인된 조건(지역·용도·공사유형) 유지·갱신 |
| 자치법규 통합 검색 | 지자체 조례·규칙까지 같은 파이프라인으로 검색, 법령 표를 원문 구조대로 표시 |
| 한국건축규정 체크리스트 | 국토교통부 공식 서식 170개 항목 중 119개를 사람이 검수한 규칙으로 판정(실행 중 LLM 없음), 근거 조문과 함께 원본 PDF 그대로 체크해 내보내기 → [자세히](docs/checklist.md) |
| MCP 서버 | 같은 검색 백엔드를 Claude·ChatGPT 커넥터로 공개, 답변이 인용한 조문은 카드로 표시 → [자세히](#mcp--내-claudechatgpt에서-근거-조회) |

## Architecture

상담 에이전트는 세 번 설계했습니다. 세 버전은 **같은 데이터·검색 기반**을 쓰고, **근거를 모으고 답하는 방식**이 다릅니다. 아래 그림은 현재 운영 중인 v3 구조입니다. 이전 버전인 v2는 근거 검증 단계 대신 LLM이 참조 확장 여부를 예/아니오로 판단했습니다([v2 구조도](docs/architecture.md#v2--에이전트-하네스-이전-운영)).

![Agent Workflow](assets/diagrams/workflow.png)

| 단계 | v1 — 고정 파이프라인 | v2 — 에이전트 하네스 (이전 운영) | v3 — 멀티 에이전트: 아키·테오·베리 (**현재 운영**) |
|---|---|---|---|
| 구조 | LLM이 판단 플래그를 채우면 코드가 정해진 순서로 실행 | 같은 흐름을 LangGraph로 재구성 + 실행 통제 계층 | 역할이 다른 세 에이전트 |
| 근거 보강 판단 | LLM이 예/아니오 플래그 | 같음 + 별표 판단 | **베리가 제목 붙은 후보표에서 번호로 선택** |
| 다른 법령 참조 연결 | 표 2개(3.9%) | **연결기(97.9%)** | 같음 |
| 실패 처리 | 기본값으로 숨김 | **기록 · 강등 · 빠진 근거 안내 · 다시 확인** | 같음 |
| 대화 상태 | 클라이언트가 왕복 | **서버 보관** | 같음 |
| 검색 | 쟁점별로 차례로 | 같음 | **동시 실행**(1차 검색 −45%) |

데이터 수집 파이프라인, v1·v3 구조도, LangGraph 전환 과정 → [docs/architecture.md](docs/architecture.md)

## 핵심 결과

45문항 평가셋(법령해석례 기반 골든셋 23 + 분기 판단셋 22), 같은 모델 설정 기준입니다. v3는 2회 실행 범위입니다. 같은 설정을 두 번 돌려도 ±0.03~0.05 흔들리는 것을 확인해, 그보다 작은 차이는 개선으로 보고하지 않습니다.

| 지표 | v1 | v2 | v3 |
|---|---|---|---|
| 참조가 필요한 문항에서 참조를 가져온 비율 | 0.07 | 0.16 | **0.68~0.81** |
| 분기 판단 정확도(참조·조례·별표·범위 등) | 0.40 | 0.48 | **0.79~0.86** |
| 답변 조문이 근거에 실제로 있는 비율 | 0.92 | 0.93 | **0.96** |
| Evidence Recall — 답변에 넘긴 최종 근거(골든 19문항) | 0.73~0.74 | 0.73~0.75 | **0.75~0.80** |
| LLM 비용 / 턴 | $0.013 | $0.013 | $0.014 |
| 응답 시간 중앙값 | 16.9초 | 17.2초 | 18.3초 |

그 밖의 개선:
- 다른 법령을 가리키는 참조 연결 비율 **3.9% → 97.9%** (LLM 없이 법령 목록·약칭·상대 표기 규칙으로)
- 참조 확장 근거를 고르는 순서를 바꿔 정답 확보율은 유지하고 **추가 조문 −60%**
- 답변 출처 최대 **80개 → 8개** (인용 추정 정밀도 0.95 / 재현율 0.99)

평가 설계와 측정 신뢰도 확보 과정 → [docs/evaluation-and-experiments.md](docs/evaluation-and-experiments.md) · 버전별 설계와 전체 수치 → [docs/agent-evolution.md](docs/agent-evolution.md)

## 문제 해결 사례

**1. 진짜 병목을 측정으로 찾기** — 하이브리드 검색(BM25+형태소), 같은 법령 내 재검색, 인용 빈도 신호를 차례로 실험했고 셋 다 실측으로 기각했습니다. 이어서 참조 확장을 강제로 켜는 애블레이션을 돌려, **확장 메커니즘은 작동하지만 판단 LLM이 "불필요"로 막아 효과의 16%만 실현**되고 있음을 찾았습니다. 판단 모델을 바꾸는 대신 판단에 쓰는 정보를 바꿨습니다(참조 목록 → 제목 붙은 후보표). 같은 경량 모델의 참조 판단 정확도가 **16% → 81%**가 됐습니다. → [실험 기록](docs/evaluation-and-experiments.md#experiments)

**2. 실패를 숨기는 폴백이 평가를 오염** — 중간 단계가 예외 시 빈 값으로 넘어가도록 돼 있어서, 레이트리밋(429)이 "참조 불필요"로 조용히 처리되고 있었습니다. 429만 재시도하도록 보정하자 같은 파이프라인의 점수가 0.563 → 0.659로 바뀌었습니다. 이 경험으로 v2 하네스를 설계했습니다. 실패를 종류별로 기록하고, 예산·타임아웃을 두고, 실패해도 모은 근거로 답한 뒤 빠진 근거를 사용자에게 알립니다. → [Evaluation](docs/evaluation-and-experiments.md#측정의-신뢰도를-먼저-확보한-과정) · [v2 설계](docs/agent-evolution.md)

**3. 에러 없이 사라지는 데이터** — 청크 키 설계가 청킹 단위와 어긋나 건축법 조항이 **529개 → 166개**로 덮어써졌고, 호·목을 읽지 않아 건축법 제2조(정의)가 242자로만 저장돼 있었습니다(복원 후 3,352자). 파서를 고치고도 버전 상수를 올리지 않아 몇 주간 색인에 반영되지 않은 일도 있었습니다. 모두 에러 없이 품질 저하로만 나타나서, 이후 "수정이 실제로 인덱스에 도달했는지"를 따로 검증합니다. → [docs/data-engineering.md](docs/data-engineering.md)

**4. 입력 필드 없는 공식 PDF에 체크 표시** — 국토교통부 체크리스트 PDF(170개 항목, 체크박스 1,188개)는 텍스트 문서라 좌표를 찾아 직접 그려야 했습니다. 항목 번호 위치를 기준으로 하면 75% 항목에서 체크박스 개수가 어긋났습니다. 그래서 PDF에 벡터로 그려진 표 경계선 좌표로 행 범위를 재구성했고, **170개 전체 매핑을 검증**했습니다. → [docs/checklist.md](docs/checklist.md)

LangGraph의 숨은 상태 추론 동작, 배포 환경에서만 깨지는 경로 버그 등 나머지 사례 → [docs/challenges.md](docs/challenges.md)

## MCP — 내 Claude·ChatGPT에서 근거 조회

> 👉🏻 MCP 서버 주소: **`https://mcp-grounded.thewavera.com/mcp`** (인증 없음, 조회 전용)
>
> 📋 [사용 안내](https://grounded.thewavera.com/mcp) · [개인정보처리방침](https://grounded.thewavera.com/mcp/privacy) · Claude 커넥터 디렉터리 등록 심사 중

- **Claude (웹·데스크톱)**: 설정 → 커넥터 → 커스텀 커넥터 추가 → 이름 `grounded-law`, URL 위 주소
- **ChatGPT**: 설정 → 앱·커넥터 → 개발자 모드에서 커넥터 만들기 → URL 위 주소, 인증 없음
- **Claude Code**: `claude mcp add --transport http grounded-law https://mcp-grounded.thewavera.com/mcp`

**방향을 뒤집은 설계** — 상담 1턴의 LLM 비용은 사용자가 늘수록 그대로 늘어나지만, 많은 사용자는 이미 Claude·ChatGPT를 구독하고 있습니다. 그래서 사용자 LLM을 우리 서비스로 가져오는 대신 **GROUNDED의 검색 백엔드를 사용자 LLM 안으로** 넣었습니다. 질문 이해와 답변은 사용자의 LLM이, 근거 조회는 우리 서버가 맡아 서비스의 LLM 비용은 0입니다.

- 도구 6개(검색, 참조 후보표, 조문 조회, 별표, 법령 정보, 근거 카드). v3에서 효과를 본 "제목 붙은 후보표"를 그대로 도구로 제공합니다.
- 답변이 인용한 조문만 **MCP Apps 카드**로 보여줍니다. 카드를 못 그리는 곳에서는 텍스트로 보입니다.
- LLM 없이 질문 원문만 넣은 하한 조건에서 정답 조문 확보율 **0.776**(검색 상위 8 + 참조 후보표)

도구 설계, 실제 연결하며 고친 것, 디렉터리 심사 대응 → [docs/mcp.md](docs/mcp.md)

## Tech Stack

- **AI / LLM**: Google Gemini / Ollama Cloud (provider 교체 가능), Voyage AI (임베딩 + 재정렬)
- **Retrieval / Data**: Qdrant Cloud, SQLite(법령 메타데이터), Supabase(Postgres + Storage), kordoc(hwp→Markdown)
- **Backend**: FastAPI, Pydantic, LangGraph, LangSmith, SSE, PyMuPDF, MCP Python SDK(FastMCP, MCP Apps)
- **Frontend**: React + Vite, Cytoscape.js
- **Infra**: Docker, Railway(백엔드), Vercel(프론트엔드)

각 기술을 어디에 어떻게 썼는지 → [docs/architecture.md#기술-스택-상세](docs/architecture.md#기술-스택-상세)

## Screenshots

| 법령 문서/조항 검색 | 참조 관계 그래프 | 한국건축규정 체크리스트 |
|---|---|---|
| ![법령 문서/조항 검색](assets/screenshots/search-doc.png) | ![참조 관계 그래프](assets/screenshots/ref-graph.png) | ![한국건축규정 체크리스트](assets/screenshots/checklist.png) |

## 상세 문서

| 문서 | 내용 |
|---|---|
| [Architecture](docs/architecture.md) | 데이터 수집 파이프라인, v1·v2·v3 구조도, LangGraph 전환, 기술 스택 상세 |
| [Agent Evolution](docs/agent-evolution.md) | v2 하네스·v3 검증 에이전트 설계, 버전별 성능 평가, 배운 것 |
| [Evaluation & Experiments](docs/evaluation-and-experiments.md) | 골든셋 구축, 지표 정의, 측정 신뢰도 확보, 실험 1~4 |
| [Data Engineering](docs/data-engineering.md) | 청킹, 구조 보존, 참조 추출, 증분 색인, 벡터 DB 범위 재설계 |
| [Challenges & Solutions](docs/challenges.md) | 배경(법제처 AI 검증), 문제 해결 사례 6가지 |
| [Checklist](docs/checklist.md) | 한국건축규정 체크리스트 자동 채우기 |
| [MCP](docs/mcp.md) | MCP 서버 설계, 도구, 검색 품질, 디렉터리 등록 |
| [Prompts](docs/prompts.md) | 단순화한 프롬프트 예시 4종 |

## Public Code Snippets

비공개 저장소 전체를 공개하지 않고도 설계 역량을 보여주기 위해, **버전별로 문제를 푼 핵심 로직만** 단순화한 스니펫으로 분리했습니다(실제 프로덕션 코드 그대로가 아닌 개념 설명용 재구현, 대부분 바로 실행 가능). 전체 목록과 결과 지표: [snippets/README.md](./snippets/README.md)

- **v1 — 초기 설계**: [조건 추출](./snippets/v1/01_condition_slot_parser.py) · [쟁점별 검색](./snippets/v1/02_target_retrieval.py) · [참조 추적(법령 2개 하드코딩 — v1의 한계)](./snippets/v1/03_reference_tracker.py) · [별표 조회](./snippets/v1/04_appendix_lookup.py)
- **v2 — 에이전트 하네스**: [예산·재시도](./snippets/v2/05_budget_and_retry.py) · [실패해도 답변 + 다시 확인](./snippets/v2/06_graceful_node.py) · [법령 참조 연결기 3.9% → 97.9%](./snippets/v2/07_law_resolver.py) · [참조 확장 고르는 순서](./snippets/v2/08_select_expansion.py) · [인용 추정](./snippets/v2/09_citation_inference.py)
- **v3 — 멀티 에이전트 하네스**: [베리의 참조 후보표](./snippets/v3/10_beri_candidates.py) · [아키·테오·베리 그래프](./snippets/v3/11_v3_graph.py)

## Repository Policy (Public)

이 저장소는 포트폴리오 목적의 공개 버전입니다.

- 포함: 아키텍처/핵심 로직 스니펫/단순화된 프롬프트 예시/문제 해결 사례
- 제외: 운영 전체 코드, 민감 설정, 내부 배포 구성, 비공개 비즈니스 로직
