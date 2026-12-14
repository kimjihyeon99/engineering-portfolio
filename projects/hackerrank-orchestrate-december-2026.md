# Evidence-Based AI Decision Agent

**HackerRank Orchestrate — December 2026 | Hackathon submission**

[Challenge: Are the Campaigns Working?](https://www.hackerrank.com/contests/hackerrank-orchestrate-december26/challenges/are-the-campaigns-working)

**Stack:** Python, SQLite, OpenAI API, FFmpeg, JSON mode, rule-based evaluation.

## Problem
Generate evidence-grounded budget recommendations for 500 requests across 30 synthetic marketing campaigns while respecting eligibility, budget caps, reporting cutoffs and secondary KPI constraints.

## Architecture
```mermaid
flowchart TD
 A[Marketing request] --> B[Read-only evidence tools and cutoff filtering]
 B --> C[Deterministic planning and constraint checks]
 C --> D[Structured facts and selective visual context]
 D --> E[LLM narrative and creative recommendations]
 E --> F[Citation validation and CSV output]
 F --> G[Independent evaluator]
 B --> G
```

## Engineering decisions
- Keep allocation, metrics, test costs and dates in deterministic code; use one LLM call per case for explanations, creative interpretation and test descriptions.
- Filter evidence at retrieval time using the decision cutoff; preserve source database IDs and reject unsupported citation IDs.
- Apply eligibility, settled outcome and secondary KPI checks before allocation; leave unsupported budget unallocated. Separate greedy, indivisible-block and contribution-based allocation strategies.
- Calculate A/B arm metrics and test feasibility in code; avoid attributing causal effects to a single creative element when multiple elements changed.
- Extract selected video frames with FFmpeg only when visual evidence is needed; use measured segment metrics for numerical claims.
- Record prompt hashes, case traces, model responses and token usage; use caching and six parallel workers.
- Implement an independent evaluator that recalculates metrics and constraints from raw data without importing planner code.

## Recorded results
| Metric | Result |
| --- | --- |
| Full dataset | 500 requests / 30 campaigns |
| Internal rule-based evaluation | 500/500 PASS (226 cases with notes in the documented run) |
| Reference allocation regression | 37/37 matched |
| Fault injection | 15/15 detected |
| Documented full-run runtime | Approximately 7 minutes, six workers |
| Documented model usage | 500 calls, 1,799,744 tokens |
| Estimated inference cost | $0.1687 with warm provider cache; approximately $0.30 without cache |

On a 37-case sample, reducing reasoning effort shortened runtime from 173 to approximately 50 seconds (~71%) and reduced output tokens per call from approximately 2,000 to 650 (~67.5%).

## Reliability and lessons learned
A post-run audit identified 31 incorrect primary metric states. The planner and independent evaluator were updated to distinguish pending, missing, partial and confirmed outcomes, including measured zero versus null. The revised evaluator flagged all 31 affected cases in the old output; the corrected full run passed all 500 internal checks.

## Limitations
- Internal PASS is not an official HackerRank score or a measure of complete semantic accuracy. Official ranking is not claimed.
- The dataset is synthetic; this is a hackathon project, not production client work.
- Exceptional allocation strategies and missing-cap interpretations lack external reference answers; shared assumptions can cause planner and evaluator to agree incorrectly.
- Rule-based checks do not guarantee narrative correctness; independent expected cases and semantic review are future improvements.
- Runtime and cost refer to the documented run before the later status correction; cache conditions affect reproducibility.

Results are based on the project's development and decision notes (LEARNING.md sections 15–22; DECISIONS.md D-23–D-32), not a fresh execution. Submission code, datasets and raw traces are not reproduced here.
