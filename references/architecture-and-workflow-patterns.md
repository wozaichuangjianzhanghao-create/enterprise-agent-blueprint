# Architecture and workflow patterns

## Contents

1. Hard gates
2. Task fit and evidence confidence
3. Risk tiers and autonomy caps
4. Architecture selection
5. Workflow patterns
6. Multi-Agent gate
7. Model eligibility
8. Harness checklist
9. Human approval quality
10. State, memory, and handoff

## 1. Hard gates

Evaluate these before scoring. A failed gate blocks autonomous execution even when business value is high.

| Gate | Pass condition | If failed |
|---|---|---|
| Ownership | A named person owns the outcome and incident response | Defer or assign ownership |
| Lawful data access | Required data is accessible, permissioned, and has a valid use purpose | Restrict data or stop |
| Verifiability | The final business result can be checked objectively or by a qualified reviewer | Keep assistive or redesign the outcome |
| Authorization | Every external action has an enforceable identity and permission boundary | Use read-only mode |
| Escalation | Ambiguity, low confidence, and exceptions have a safe human path | Do not automate |
| Recovery | Side effects can be stopped, rolled back, or compensated | Require approval or prohibit action |
| Economic plausibility | Expected value can exceed integration, review, failure, and maintenance cost | Do not prioritize |

Record each gate as Pass, Fail, or Unknown. Treat Unknown as failed for R2 and R3 actions.

## 2. Task fit and evidence confidence

The score is a prioritization heuristic, not an industry standard or authorization mechanism.

Rate each factor from 0 to 5.

| Positive factor | Weight | A rating of 5 means |
|---|---:|---|
| Business value | 15 | Material revenue, cost, risk, speed, or customer impact |
| Frequency and manual load | 10 | High-volume or recurring work with measurable burden |
| Context availability | 15 | Required facts are accessible, current, attributable, and permissioned |
| Tool readiness | 10 | Reliable interfaces exist and return observable results |
| Verifiability | 20 | Completion is objectively testable or expert-verifiable |
| Reversibility | 10 | Errors can be detected, stopped, rolled back, or compensated |
| Workflow boundedness | 10 | Goal, scope, exceptions, and stop condition are clear |
| Reuse potential | 10 | The method can be reused across meaningful volume or customers |

`Raw fit score = sum(weight × rating / 5)`

For each factor also rate evidence confidence:

| Confidence | Meaning |
|---:|---|
| 0.00 | Unknown or unsupported |
| 0.25 | Stakeholder assertion only |
| 0.50 | Documented design, demo, or limited observation |
| 0.75 | Measured pilot evidence |
| 1.00 | Verified production evidence over a relevant period |

`Evidence confidence = sum(weight × confidence) / 100`

`Priority signal = Raw fit score × Evidence confidence`

Report all three values separately. Do not treat the priority signal as safety approval.

Provisional interpretation:

- Raw fit 75–100 with confidence at least 0.60: strong pilot candidate if all hard gates pass
- Raw fit 60–74: close named evidence, data, tool, or verification gaps first
- Raw fit below 60: prefer assistive or deterministic alternatives

Calibrate weights and bands using real portfolio outcomes when enough data exists.

## 3. Risk tiers and autonomy caps

Classify actions individually.

| Tier | Typical action | Maximum default autonomy |
|---|---|---|
| R0 | Search, summarize, classify, draft, simulate, or read-only analysis | Automatic with logging |
| R1 | Reversible internal write with bounded impact | Automatic only with identity, verification, audit, and rollback |
| R2 | External communication, customer commitment, important record change, or broad internal effect | Human approval before the side effect |
| R3 | Money movement, legal decision, access/security change, employment decision, destructive or hard-to-reverse action | Assistive only by default; autonomous execution requires separate governance and safety authorization |

Risk controls do not reduce the tier; they determine whether the action may proceed.

## 4. Architecture selection

| Architecture | Choose when | Avoid when |
|---|---|---|
| Deterministic rules | Inputs, decisions, and exceptions are stable | Ambiguity or dynamic judgment dominates |
| Retrieval/search | The goal is evidence access without autonomous action | The task must transact or adapt |
| RPA | A legacy UI is stable and no API exists | UI changes often or transaction risk is high |
| Single model call | One bounded classification, extraction, transformation, or draft | The task must observe and revise |
| Fixed AI workflow | Steps and gates are known; probabilistic work is localized | Required steps cannot be predicted |
| Single Agent | Dynamic planning and tool feedback are required within one bounded domain | A fixed workflow is sufficient |
| Multi-Agent | Dynamic separable roles require distinct permissions, context, tools, parallelism, or independent review | The rationale is sophistication, prompt length, or organizational fashion |

Decide using four questions:

1. Is the path predictable?
2. Does the system create external side effects?
3. Must it observe tool results and revise?
4. Does work persist or cross ownership boundaries?

## 5. Workflow patterns

| Pattern | Selection rule | Required control |
|---|---|---|
| Prompt chaining | Known sequential subtasks improve verification | Gate between steps and stop on failed precondition |
| Routing | Inputs fall into reliably distinguishable categories | Structured routes, confidence threshold, fallback |
| Parallel sectioning | Independent subtasks can run concurrently | Dependency map and deterministic aggregation |
| Parallel voting | Diverse attempts materially improve confidence | Independence, quorum rule, tie handling |
| Evaluator-optimizer | Explicit feedback criteria support measurable iteration | Maximum iterations and no-progress stop |
| Orchestrator-workers | Subtasks cannot be known before inspection | Bounded workers, shared state, budget, final verifier |

## 6. Multi-Agent gate

Approve multi-Agent only when either:

- At least two of these are evidenced: distinct permissions, independent context, parallel critical path, independent evaluation, different tool domains, or cross-owner handoff; or
- Governance mandates a separate identity or permission boundary.

Also require:

- A single-Agent baseline
- A measurable target improvement in quality, latency, isolation, or operating cost
- One system of record
- Named owner for every task and transition
- Structured input/output contracts
- Handoff validation outside the model
- Shared budget, timeout, cancellation, and escalation policy

Reject multi-Agent when it only redistributes prompts without changing permissions, context, parallelism, or independent verification.

## 7. Model eligibility

Exclude a model before quality comparison when it fails a mandatory requirement.

| Dimension | Required decision |
|---|---|
| Data use and retention | Training use, retention period, deletion, logging, and sensitive-data policy |
| Region and residency | Allowed processing and storage regions |
| Contract and access | Enterprise terms, availability, quotas, and approved account |
| Version control | Pinned version, change notice, regression plan, and rollback |
| Tool reliability | Structured output and tool-call performance on real tasks |
| Context behavior | Effective context, retrieval strategy, overflow and truncation handling |
| Operations | Latency distribution, throughput, rate limits, uptime, and fallback |
| Security | Identity, isolation, prompt-injection exposure, egress, and audit |
| Economics | Full cost per successful task, not token price alone |

Use only eligible models in the baseline and routing comparison.

## 8. Harness checklist

| Layer | Required design decisions |
|---|---|
| Trigger and channel | Event source, authentication, deduplication, priority, rate limit |
| Identity and tenancy | User/Agent identity, tenant boundary, role mapping, delegated authority |
| Context | Sources, provenance, freshness, access filtering, conflict handling, context budget |
| Planner/orchestrator | Goal, allowed plans, route schema, stop condition, fallback |
| Policy engine | Risk tier, action policy, approval, budget, network and data rules |
| Tool registry | Owner, version, schemas, permissions, reliability, deprecation |
| Runtime | Isolation, secrets, network allowlist, concurrency, cancellation |
| State | Task ID, status, owner, dependencies, outputs, decisions, timestamps |
| Memory | Purpose, consent, provenance, write/retrieval policy, poisoning defense, expiry, correction, deletion |
| Guardrails | Input, output, tool, policy, exfiltration, and data-loss checks |
| Human control | Clarification, approval, rejection, edit, takeover, resumption |
| Recovery | Retry, idempotency, checkpoint, rollback, compensation, dead-letter queue |
| Observability | End-to-end trace, step latency, tokens, tool status, route, policy decisions |
| Incident control | Kill switch, alerting, on-call owner, evidence retention, incident review |
| Cost control | Per-run and per-tenant budget, model/tool limits, caching, circuit breaker |
| Versioning | Model, prompt, Skill, tool, policy, dataset, release, rollback |

## 9. Human approval quality

An approval step must show the reviewer:

- Proposed action and target
- Before/after diff or exact side effect
- Verified evidence and unresolved uncertainty
- Risk tier and affected parties
- Agent identity and permission scope
- Rollback or compensation plan
- Approval expiry and fallback

Define reviewer qualification, authority, workload, response time, and conflict-of-interest rule.

Measure approval precision, approval recall, override rate, edit rate, review time, post-approval error rate, and approval-volume fatigue. Sample approved actions for audit. Never use an uncalibrated confidence statement as the sole reason to approve.

## 10. State, memory, and handoff

- Store task status, ownership, dependencies, approvals, and final result in the system of record.
- Store only durable facts in long-term memory; include source, timestamp, confidence, scope, consent when required, and expiry.
- Treat summaries as derived artifacts, not authoritative facts.
- Defend memory writes against malicious or low-quality inputs.
- Include task ID, objective, verified facts, completed actions, evidence, open decisions, risks, next action, owner, and permission scope in handoffs.
- Validate handoff schemas outside the model.
- Never transfer credentials or implicit permissions through conversation text.
