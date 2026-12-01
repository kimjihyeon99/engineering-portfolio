# Engineering Portfolio

**Software Engineer | Enterprise GenAI | Customer-Facing Engineering | Agent Workflow Design**

I build enterprise software by working directly with customers to understand operational constraints, turn business requirements into technical decisions, and deliver applications through implementation, testing, and production support. My experience spans full-stack development, cross-cloud generative AI integrations, offline-first applications, and operational reliability.

I have worked in Agile delivery environments across education, manufacturing, and aviation. On the LG Chem GenAI platform, I also contributed to application architecture decisions and stakeholder alignment. On the Korean Air program, I defined Kiro-based multi-agent architecture-review execution workflows; this was an **AI-assisted engineering workflow**, not a deployed autonomous AI product.

> **Evidence policy:** These are sanitized case studies of professional work. The [Tech Portfolio](https://github.com/kimjihyeon99/tech-portfolio) contains deeper technical notes and a separate personal agent implementation. Client source code and internal configurations are not published. Numbers describe the explicitly stated scope, not unmeasured business impact.

## Selected Outcomes

| Evidence | Scope and significance | Case study |
| --- | --- | --- |
| **8,000+ intended operational users** | Korean Air cabin operations platform launch/operational audience; not a claim about concurrent active usage | [Offline Operations](projects/offline-operations-system.md) |
| **Over 12 seconds → under 3 seconds** | Specific API response observed during staging validation after SQL/index changes, not a production-wide latency claim | [API performance](projects/offline-operations-system.md#case-study-1-query-performance) |
| **12 generative AI models** | Integrated text and image-generation models behind provider-specific services and shared application contracts | [GenAI integration](projects/enterprise-genai-platform.md) |
| **Customer-led process innovation** | Worked with Korean Air stakeholders to turn repetitive manual damage reporting into UI-driven generation of required reports | [Damage reporting](projects/offline-operations-system.md#case-study-2-customer-facing-process-innovation) |
| **Spec-driven multi-agent review** | Defined Kiro reviewer roles, execution stages, finding aggregation, and review decisions; human-validated results | [Kiro workflow](projects/offline-operations-system.md#ai-assisted-architecture-review-kiro) |

## Engineering Case Studies

### [Korean Air — Offline Cabin Operations](projects/offline-operations-system.md)
**January–September 2026 · Full-stack software engineering and architecture review**

Co-designed operational workflows with customer stakeholders, including damage reporting; developed React/Spring Boot application features; analyzed offline synchronization trade-offs; participated in integration work across more than ten enterprise systems. Identified startup-risk in bulk local data cleanup and aligned an alternative with the customer. Used Kiro to structure multi-agent architecture reviews.

### [LG Chem — Enterprise GenAI Platform](projects/enterprise-genai-platform.md)
**July–December 2025 · Full-stack software engineering and application architecture**

Translated customer requirements into approval/provisioning application workflows; designed provider-isolated model routing and normalized streaming contracts; integrated 12 text/image generative AI models; implemented selected usage and access controls. The application operated on AWS and integrated external AI services including GCP Vertex AI and Azure OpenAI. Infrastructure resource creation remained the responsibility of a separate automation layer.

### [MiraeN — AI Digital Textbook](projects/education-data-integration.md)
**March 2024–June 2025 · Full-stack development and production support**

Implemented student/teacher and administrator features, external data integration, and a prefetching batch strategy to preserve the last successful data during upstream failures. Supported the same service from development through production incident analysis.

## Engineering Principles

1. **Understand the actual workflow:** Verify business rules and operating constraints with the people who use the system.
2. **State the trade-off:** Compare consistency, reliability, performance, ownership boundaries, and operational cost.
3. **Separate my contribution:** Distinguish personally implemented code, collaborative decisions, and infrastructure owned by other teams.
4. **Report measured results accurately:** Label staging measurements, synthetic tests, and unquantified effects.
5. **Validate AI outputs:** Treat AI-generated reviews or code as inputs for human verification, not authoritative decisions.

## Technical Skills

| Area | Technologies and practices |
| --- | --- |
| **Backend** | Java, Spring Boot, Spring Batch, MyBatis, REST APIs, MySQL, PostgreSQL, Redis |
| **Frontend** | React, TypeScript, TanStack Query, Zustand, MUI |
| **Generative AI integration** | Provider SDKs/REST, Google Gen AI SDK, Anthropic Java SDK, Azure OpenAI SDK, Vertex AI, Reactor Flux streaming, model routing |
| **Enterprise integration** | Feign Client, Quartz, RabbitMQ, API gateway integrations, ERP, enterprise messaging/TMS |
| **Cloud and delivery** | AWS, Amazon S3, Amazon CloudFront (application integration), GCP, Azure, Naver Cloud, Docker, Kubernetes, GitLab CI/CD, operational monitoring |
| **AI-assisted engineering** | Spec-driven development, Kiro SA Orchestrator, Cursor, Claude/ChatGPT-assisted review with human validation |

## Personal Project — Support Triage Workflow vs. Agent

Separately from customer work, I explored **bounded agent execution and tool-use safety** using a synthetic support-ticket scenario. The project includes a deterministic workflow, a scripted agent planner, tool allowlists, argument and access checks, a tool dispatcher, mock Responses API function-calling loops, and structured output validation.

- **Verified CI evidence:** [GitHub Actions run 45133224070](https://github.com/kimjihyeon99/tech-portfolio/actions/runs/45133224070) reported **99 passing tests** for commit `eb9a776`, covering the repository state at that commit.
- **Explicit limitations:** Tests used mock/synthetic services. Production customer APIs, live-model response quality, and a deployed service are **not** evidenced by that CI run. Subsequent opt-in live-smoke-test files were added without an established full CI result.
- **Implementation:** [Support Triage Agent in Tech Portfolio](https://github.com/kimjihyeon99/tech-portfolio/tree/main/01-projects/support-triage-agent) — personal learning project, **not professional production experience**.

## Professional Development

**AWS Training and Certification — coursework (not AWS certifications)**

- **2026** — Building Advanced Agentic Systems on AWS
- **2025** — Generative AI Essentials on AWS
- **2025** — Agentic AI Foundations

## Explore the Evidence

- [Korean Air case study](projects/offline-operations-system.md)
- [LG Chem GenAI case study](projects/enterprise-genai-platform.md)
- [MiraeN AIDT case study](projects/education-data-integration.md)
- [Technical study, implementation, and tests](https://github.com/kimjihyeon99/tech-portfolio)
