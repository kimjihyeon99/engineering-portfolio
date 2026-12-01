# LG Chem — Enterprise GenAI Platform

**Period:** July–December 2025  
**Role:** Full-stack Software Engineer, contributing to application/solution architecture decisions  
**Stack:** Java, Spring Boot, React, TypeScript, Project Reactor / Flux, provider SDKs, Vertex AI, Azure OpenAI; AWS-hosted application with cross-cloud integrations

## Context and customer problem

Internal GenAI initiatives involved separate steps for project registration, approval, cloud environment preparation, and model verification. Stakeholders needed an application workflow that connected these steps without giving application code responsibility for directly creating cloud resources.

I worked directly with customer stakeholders to translate the requirements into application architecture, implementation tasks, and access/resource policies.

**Integrated workflow:** project request → approval → provisioning interface → available AI environment → model verification.

## My contribution

- Reviewed application architecture and proposed technical alternatives in response to customer requirements.
- Proposed and implemented provider-isolated services, common request/response contracts, and **Reactor Flux** streaming for LLM responses.
- Implemented elements of model registration/version management and per-user image-generation usage limits.
- Integrated **12 generative AI models across text and image-generation capabilities**, spanning Gemini, Claude, Llama and GPT families and image-generation offerings. The count is a combined model total, **not 12 distinct LLM providers**.
- Used Cursor during development and Claude for independent inspection of technical materials and generated implementation proposals; checked suggestions against architecture, coding rules, and requirements before acceptance.

## Case study 1: Multi-provider integration

**Problem.** Providers differed in SDK availability, authentication, request formats, region constraints, streaming behavior, and response structures.

**Decision.** Route by model/service type in a shared `AiService`, but isolate integration differences in **provider-specific services**. Convert results to shared application DTOs instead of exposing provider contracts to upstream features.

**Implementation.** Used native provider SDKs where supported and REST interfaces where needed. Implemented a common Reactor Flux streaming response path for LLM output.

**Trade-off.** Each new provider may require another service and response adapter. The expected change pattern, however, was more frequent **model/version changes inside existing providers**, so a clear provider boundary was preferred to a more abstract plugin framework.

## Case study 2: Model metadata as application data

Stored the **provider, model, version, and enabled state** in the database. Supported version/configuration changes through data updates while keeping genuinely new service types behind explicit backend routing and provider-service changes.

**Why it mattered.** This reduced the need to hard-code every model-version change into higher-level application flows. It is an architecture property rather than a measured release-speed improvement.

## Case study 3: Approval, cloud provisioning and governance

**Problem.** Project, approval, and cloud-resource lifecycles differ. Combining them into one state would make operational ownership and failure recovery unclear.

**Design.**
- Managed project state separately from approval state.
- After approval, used **CREATE / UPDATE / DELETE provisioning interfaces** to request resource actions.
- Left actual resource creation/modification/deletion to a **separate infrastructure automation system**.
- Supported controlled instance type, region, resource and cost options.
- Followed the operational policy of human investigation and manual reprocessing after provisioning failures rather than indiscriminate automatic retries.

**Trade-off.** Clear application/infrastructure ownership avoids tight coupling but introduces dependency on provisioning interfaces and manual intervention on errors.

## Security, operations and integration

- Implemented a custom SSO integration in accordance with customer guidance, with backend resource-level authorization rules using annotations/AOP.
- Supported database-backed image-generation usage limits and generation history.
- Separated Quartz scheduling/triggering from Spring Batch execution and configured application data-source integration, including multiple data-source considerations.
- **Cross-cloud:** The application ran on **AWS** and integrated with **GCP Vertex AI and Azure OpenAI**. This does not imply directly provisioning those cloud providers' underlying AI infrastructure.
- Applied AI-assisted requirement decomposition, architecture review, code drafting and verification; AI output was always checked by engineers before use.

## Results and evidence boundaries

- Integrated **12 generative AI text/image models** through provider-specific integration boundaries.
- Established common application contracts and LLM streaming response handling.
- Supported model/version metadata management and access/usage governance.
- Linked business approval states to external provisioning interfaces while preserving responsibility boundaries.
- No validated lead-time reduction, model-quality evaluation, RAG system, or autonomous production agent outcome is claimed.

## Architecture and source notes

- [Multi-provider LLM architecture](../diagrams/multi-llm-architecture.drawio)
- [Detailed technical decision log and implementation notes](https://github.com/kimjihyeon99/tech-portfolio/blob/main/01-projects/lg-chem-genai-platform/README.md)
- [Portfolio index](../README.md)

> Provider details and internal policies are generalized to avoid exposing customer-specific configurations or credentials.
