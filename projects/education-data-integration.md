# MiraeN — AI Digital Textbook (AIDT)

**Period:** March 2024–June 2025  
**Role:** Full-stack Software Engineer and production support  
**Stack:** Java, Spring Boot, Spring Batch, MyBatis, Feign Client, React, TypeScript, MySQL, Redis; Naver Cloud deployment environment

## Context

An AI Digital Textbook application provided educational content, assignments, and operational functions for students, teachers, and administrators. I contributed to the initial build and supported the service after launch.

**Project phases:** development/build during March–December 2024; production operations from January–June 2025.

## Engineering contributions

- Developed student/teacher content and assignment features and administrator-facing functionality with React/TypeScript and Spring Boot.
- Implemented external-content and API integrations, input/error handling, and related application behavior.
- Worked on Redis caching, batch workflows, and asynchronous integration patterns, including experience with RabbitMQ-based processing.
- Investigated production user reports, query performance, API contract changes, and security findings; supported fix, verification, and deployment.
- Used an existing **EFK (Elasticsearch, Fluent Bit, Kibana)** environment for log analysis. **This does not claim ownership of deploying EFK infrastructure.**

## Case study: Isolating users from upstream API failures

### Problem

Calling an external public-information API during end-user requests could propagate upstream latency or outages. A failed refresh also needed to leave the last valid records intact.

### Design and implementation

1. **Prefetch:** Use a daily Spring Batch job to collect information for the **current and following month**.
2. **Read locally:** Serve user requests from internal database records rather than calling the upstream API on the synchronous request path.
3. **Replace after success:** Only after upstream collection succeeds, delete the target period's existing rows and insert fresh rows inside **one database transaction**.
4. **Rollback on failure:** If the database update fails, roll back; if collection fails, leave existing data unchanged and retry in a subsequent scheduled run.
5. **Control upstream calls:** Apply Feign timeouts and bounded retry behavior to transient external request errors.

### Technical judgment and trade-off

This favored **availability and last-known-good data** over always-fresh data. It avoided exposing ordinary reads to immediate external API failure while making freshness dependent on the batch schedule.

### Outcome

The design preserved previously valid information in failed refresh scenarios and maintained a database-first read path. No unverified uptime, incident-reduction or latency percentages are claimed.

## Production engineering

During operations, I investigated issues involving assignment results, file processing, authorization/API behavior, database access, cache/messaging, and external specification changes. I correlated application logs with request/data paths to identify errors and support fixes, tests, and deployments.

I also participated in application-side security remediation associated with external audits and relevant platform requirements; I do not claim ownership of the entire compliance certification process.

## Further evidence

- [Detailed MiraeN implementation and operational case study](https://github.com/kimjihyeon99/tech-portfolio/blob/main/01-projects/mirae-n-aidt/README.md)
- [Portfolio index](../README.md)

> This public case study distinguishes design intent and observed implementation behavior from unmeasured operational improvements.
