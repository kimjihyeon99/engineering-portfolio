# Korean Air — Offline Cabin Operations Platform

**Period:** January–September 2026  
**Role:** Full-stack Software Engineer; application architecture design and review  
**Stack:** Java, Spring Boot, React, TypeScript, React Native hybrid application, PostgreSQL, Redis, SQLite, Bluetooth; AWS environment with Amazon S3 and Amazon CloudFront integrations

## Context

The platform supports cabin crew workflows for flight, passenger, and onboard-service information across mobile/hybrid applications, administration tools, and partner interfaces. The service was designed for **more than 8,000 operational users**; that figure is the intended rollout/operational audience, not a concurrent-user benchmark.

Because connectivity is limited during flights, application design had to account for local storage, device-to-device Bluetooth synchronization, and delayed server updates.

## My contribution and customer collaboration

- Worked directly with Korean Air stakeholders on requirements, business-process analysis, interface specifications, and technical alternatives.
- Developed full-stack application features and participated in design reviews with frontend, backend, native, and integration engineers.
- Coordinated enterprise interfaces from API specification through integration testing, failure investigation, and stakeholder alignment. The overall platform integrated with **more than ten enterprise systems**; this does not imply personally building all ten integrations.
- Defined the execution flow of a **Kiro-based multi-agent architecture review** used during engineering work, and independently checked findings against project constraints.
- Participated in unit/integration testing, production delivery and monitoring, code/design reviews, and issue investigation across customer projects.

## Case study 1: Query performance

**Problem.** A meal inventory / galley information endpoint showed response times exceeding **12 seconds** in the observed test scenario.

**Investigation and action.** Traced the request path to a MyBatis SQL bottleneck, analyzed access conditions, and adjusted the relevant database index/query approach. In the UI, local data could be shown first while remote synchronization and TanStack Query cache refresh proceeded afterward.

**Observed result.** The specific API response decreased from **over 12 seconds to under 3 seconds during staging verification**. This is not presented as a production-wide percentile improvement.

## Case study 2: Customer-facing process innovation

**Existing workflow.** Cabin crew had to prepare numerous damage-related reports manually as part of onboard operations.

**Customer collaboration.** Participated directly with Korean Air stakeholders in **process innovation (PI)** to analyze reporting requirements and translate the operational steps into a digital workflow.

**Delivered workflow.** Replaced repetitive manual report preparation with simple UI interactions that **automatically generate multiple required reports**. The damage-reporting process connected to enterprise integration flows, including **EAI and Oracle ERP**.

**Evidence boundary.** This documents a change in the workflow, not a measured time-saving percentage or reduction in reported errors. UI and integration work were part of a wider delivery effort; individual responsibility should not be inflated to sole ownership of the entire system.

## Case study 3: Offline synchronization and data consistency

**Problem.** Master/slave devices might hold different versions of onboard orders. The business rule was that the **most recent valid change** represents the current meal order.

**Design approach.**
- Used timestamp-based **last-write-wins (LWW)** to align conflict handling with the domain rule.
- Sent only changed records and identified them by business/unique keys.
- Used local transactions and UPSERT-style handling to tolerate repeated deliveries.
- Supported resending missing changes after reconnection based on the last synchronization point.
- Kept native chunking selective for large payloads rather than all traffic.
- Supported optimistic UI and separated bulk reference downloads from ordinary images/documents to limit interference.

**Trade-off.** LWW is simple and compatible with the stated domain rule but may discard intermediate edits and depends on clock reliability. Native-level Bluetooth transmission responsibilities were shared with native engineers; this is not a claim of sole ownership of the Bluetooth stack.

## Case study 4: Challenging a proposed local-data lifecycle

**Original proposal.** Clear all expired local records during the application's splash/startup stage.

**Risk identified.** As data volumes increase, centralized cleanup can concentrate database work on the critical startup path. This was a **design-stage risk**, not an already measured production regression.

**Alternative adopted.** Proposed cleaning only the relevant expired records upon entering each business screen. Reviewed the trade-off with architects, native/application engineers, and the customer; the alternative was reflected in the design.

**Trade-off.** Less work is concentrated at startup, but unused screens may retain expired data longer, and first-entry cleanup incurs its own cost. No startup-time improvement percentage was measured.

## Enterprise integrations

- **Damage reporting:** Digital workflow interfacing through EAI toward Oracle ERP; included customer-facing process analysis and coordinated implementation.
- **TMS messaging:** Separated transmission requests from asynchronous delivery-result checks because initial request acceptance was not proof of final delivery.
- **ERP batch:** Changed meal-survey integration from direct JDBC access to a REST API-based daily batch, with explicit processing and failure considerations.
- **Mobile/Admin/Partner channels:** Considered distinct security contexts and interface boundaries; developed application components for hybrid/web channels.
- **AWS:** Application integration experience involving **Amazon S3** and **Amazon CloudFront**. This is not a claim of independently provisioning or operating all CDN/cloud infrastructure.

## AI-assisted architecture review: Kiro

I translated requirements and architecture constraints into structured **spec/context** inputs and **personally defined the execution flow** of a Kiro-based SA Orchestrator for architecture reviews.

| Reviewer / stage | Responsibility |
| --- | --- |
| Architecture Reviewer | Structural issues, design trade-offs, single points of failure |
| Infrastructure Reviewer | Deployment, scaling, resilience |
| API Reviewer | Contracts, authorization/security, performance |
| Database Reviewer | Schema, queries, transactions |
| Risk Aggregator | Consolidation, duplicate removal, severity classification, related risks |
| Final SA Opinion | Structured **GO / CONDITIONAL GO / NO-GO** recommendation |

The output was an **Architecture Review Report**; I reviewed AI-generated findings against the actual requirements and existing architecture, using ChatGPT as a separate verification aid.

**Scope:** This was **Kiro-assisted architecture-review orchestration**, not a standalone production agent runtime, deployed LLM tool executor, RAG service, or AI evaluation platform.

## Architecture artifacts

- [Offline synchronization architecture](../diagrams/offline-sync-architecture.drawio)
- [Kiro SA Orchestrator](../diagrams/sa-orchestrator.drawio)

## Source cross-check

- [Detailed Korean Air engineering decisions, trade-offs and implementation notes](https://github.com/kimjihyeon99/tech-portfolio/blob/main/01-projects/korean-air/README.md)
- [Public case-study index](../README.md)

> Customer architecture and business details have been generalized for a public portfolio. Unmeasured impact is not presented as a measured outcome.
