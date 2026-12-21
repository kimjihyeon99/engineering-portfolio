# Engineering Portfolio

**Software Engineer | Enterprise AI · Solution Architecture · Customer-Facing Engineering**

Software Engineer로 서비스의 설계·개발·운영 전 주기를 경험했습니다. 화면·API·데이터·시스템 연계를 하나의 흐름으로 보고, 고객의 실제 사용 환경과 업무 규칙을 기준으로 기술 대안을 검토해 설계와 구현에 반영해 왔습니다.

### Professional Experience · Functional Roles

**BizTech i | Software Engineer** (Mar 2022 – Present · South Korea)

- **Full-Stack Engineering & Enterprise Integration** (Mar 2022 – Present)
- **Solution Architecture & Technical Design Reviews** (Jul 2025 – Present)

Continued hands-on development while expanding responsibilities to customer requirements clarification, solution design, architectural trade-off evaluation, technical design reviews, and cross-team implementation coordination.

공식 직책은 Software Engineer이며, **2025년 7월부터 직접 개발을 지속하면서 Solution Architecture와 Technical Design Reviews 역할을 병행**했습니다. 고객 요구사항 구체화, 기술적 해결책 및 시스템 연계 구조 설계, 기술 대안의 Trade-off 평가, 기술 설계 검토, Native·Backend·Frontend·연계 담당자 간 구현 조율을 수행했습니다. 기술적 검토·제안과 프로젝트 전체의 최종 승인 권한은 구분합니다.

## Impact at a Glance
- **8,000명+**: 항공 객실 업무 시스템 서비스 오픈·운영 대상 규모
- **12초 이상 → 3초 이내**: 특정 조회 API의 데이터 접근 패턴 분석 및 Index 적용을 통한 응답 시간 개선
- **12개 AI 모델 연동**: 여러 LLM/이미지 생성 모델을 공통 구조에서 사용할 수 있도록 연동
- **AI 활용 Engineering / Spec-Driven Development**: 요구사항과 설계 기준을 Spec/Context로 구체화해 AI를 설계·구현·검증에 활용. 항공 프로젝트는 **Kiro SA Orchestrator + ChatGPT**, GenAI Platform은 **Cursor + Claude**로 교차 검증·보완

- **AI Agent & Evaluation (Hackathon)**: 500개 요청 처리, 자체 규칙 기반 평가 500/500 PASS, 샘플 배분 회귀 37/37, 오류 주입 15/15 탐지

## Selected Engineering Cases
| 프로젝트 | 핵심 문제 | 대표 기술 의사결정 / 결과 |
| --- | --- | --- |
| [항공 객실 업무 통합 시스템](projects/offline-operations-system.md) | 기내 네트워크 제약, 단말 간 데이터 정합성, 조회 성능, 시스템 연계 | Local-first, Bluetooth 증분 동기화·LWW·재전송, Optimistic UI, DB Index 최적화, TMS·ERP 연계 |
| [Enterprise GenAI Platform](projects/enterprise-genai-platform.md) | Provider별 SDK·응답 차이와 모델 버전 관리 | Provider Service 분리, 공통 DTO·Flux 스트리밍, DB 기반 Provider/Model/Version 관리, **12개 AI 모델 연동** |
| [사내 AI 플랫폼 · 문서 인식 에이전트 운영](projects/document-extraction.md) (2026.11 ~ 현재) | 배송일 누락, 고밀도 문서 출력 한도 초과, 페이지 오인식 | LLM 기반 표 위치 탐색, 문서별 조기 분할, 원본 쪽수 표시 · 배송일 관련 테스트 23건 및 연관 테스트 33건 통과 |
| [AI 디지털교과서(AIDT)](projects/education-data-integration.md) | 교육 서비스 개발과 외부 API 장애 시 데이터 안정성 | 콘텐츠·과제·운영자 기능 개발, Batch 사전 적재, 트랜잭션 기반 교체, 실패 시 기존 데이터 보존 |
| [Evidence-Based AI Decision Agent](projects/hackerrank-orchestrate-december-2026.md) | 근거 기반 예산 의사결정 및 AI 신뢰성 (해커톤) | 결정론적 Planner와 LLM 서술 분리, 독립 Evaluator, 멀티모달 분석, 비용 최적화 |

## Engineering Decision Principles
1. **Problem First:** 고객의 실제 문제, 사용 환경, 업무 규칙을 확인한 뒤 기술을 선택합니다.
2. **Trade-offs Over Assumptions:** 장애 범위·정합성·성능·유지보수성과 운영 복잡도를 기준으로 대안을 비교합니다.
3. **Selective AI Adoption:** AI는 설계 대안 탐색, 기술 자료 검토, 구현 보조와 교차 검증에 활용하되, 핵심 비즈니스 규칙·권한 검증·정합성 보장처럼 정확성이 중요한 경로는 검증 가능한 결정론적 로직으로 처리합니다.
4. **Human Accountability:** AI가 생성한 검토 의견이나 코드의 채택 여부는 사람이 요구사항·기존 구조·테스트 결과에 근거해 판단합니다.
5. **Evidence-Based Validation:** 측정 가능한 결과는 실측·테스트로 확인하고, 자체 검증 결과와 실제 운영 성과, 공식 평가 결과를 구분합니다.
6. **Continuous Improvement:** 설계의 Trade-off와 한계를 기록하고, 발견한 오류나 위험을 검증·수정합니다.

**Practical examples:** [Korean Air — Kiro SA Orchestrator and human review](projects/offline-operations-system.md) · [LG Chem — Cursor/Claude cross-validation](projects/enterprise-genai-platform.md) · [Hackathon — deterministic planner and independent evaluator](projects/hackerrank-orchestrate-december-2026.md).

## Technical Skills
- **Backend:** Java, Spring Boot, Spring Batch, MyBatis, Redis, MySQL, PostgreSQL, REST API
- **Frontend:** React, TypeScript, TanStack Query, Zustand, MUI
- **LLM Integration:** Project Reactor / Flux, Vertex AI, Google Gen AI SDK, Anthropic Java SDK, Azure OpenAI SDK, Provider SDK / REST
- **Integration:** Feign Client, Quartz, RabbitMQ, API Gateway, 이메일 전송 시스템(TMS), ERP 등 시스템 연계
- **Infra / Operations:** AWS, GCP, Azure, Naver Cloud, Docker, Kubernetes, GitLab CI/CD, EFK(Elasticsearch · Fluent Bit · Kibana)
- **Agent Engineering:** Python, SQLite, OpenAI API, evidence grounding, JSON mode, independent evaluation, fault injection, FFmpeg, token usage analysis
- **AI-assisted Engineering:** Spec-Driven Development, Kiro SA Orchestrator, Cursor, ChatGPT·Claude 기반 교차 검증

## Hackathon · HackerRank Orchestrate (December 2026)

Submitted an evidence-based AI decision agent for 500 requests across 30 synthetic campaigns. Separated deterministic allocation from LLM-generated explanations and implemented independent evaluation, temporal evidence filtering, multimodal analysis and inference optimization.

**Internal validation:** 500/500 rule-based checks passed; 37/37 reference allocations matched; 15/15 injected failures detected. These are documented internal results, not official competition scores.

[Read the full engineering case study](projects/hackerrank-orchestrate-december-2026.md)

## Personal Project · Support Triage Agent

Python으로 고객 지원 문의의 고정 Workflow와 bounded Agent 실행 흐름을 구현했습니다. Planner가 다음 Tool을 선택하고 실행 결과를 Observation으로 축적하며, 서버가 허용 도구·인자·접근 권한·종료 조건을 검증하도록 책임을 분리했습니다.

- Tool Validator에서 3개 읽기 전용 Tool의 허용 목록, 필수 인자, 타입, 추가 키를 검증
- Tool Dispatcher에서 요청 주문번호 일치와 주문 접근 권한을 확인한 뒤 서비스 실행
- 반복 Tool 호출 차단, 최대 실행 단계 제한, 근거 부족·외부 의존성 오류·고위험 환불의 검토 경로 구현
- Agent 실행 루프가 공통 Dispatcher에 위임하도록 구성

**검증 범위** — Mock/시뮬레이터 기반 개인 실습입니다. 실제 LLM 호출·고객 API 연동·배포는 후속 구현 범위입니다. 저장소에는 총 54개 테스트의 통과 기록이 있으며, 이 문서 업데이트에서는 테스트를 재실행하지 않았습니다.

구현 소스는 비공개 학습 저장소에서 관리합니다. 공유 시에는 공개 가능한 코드 범위와 접근 권한을 별도로 정리합니다.

## Professional Development

**AWS Training and Certification**

- **2026** — Building Advanced Agentic Systems on AWS
- **2025** — Generative AI Essentials on AWS
- **2025** — Agentic AI Foundations


## Project Details
- [항공 객실 업무 통합 시스템](projects/offline-operations-system.md)
- [Enterprise GenAI Platform](projects/enterprise-genai-platform.md)
- [AI 디지털교과서(AIDT)](projects/education-data-integration.md)
- [Evidence-Based AI Decision Agent — HackerRank Orchestrate](projects/hackerrank-orchestrate-december-2026.md)
