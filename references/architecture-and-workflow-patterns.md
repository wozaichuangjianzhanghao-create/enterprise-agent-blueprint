# Architecture and workflow patterns

## Contents

1. Task-fit scoring
2. Hard exclusions
3. Architecture selection
4. Workflow patterns
5. Multi-Agent gate
6. Harness checklist
7. State, memory, and handoff rules

## 1. Task-fit scoring

Rate every factor from 0 to 5 and show the evidence for the rating.

| Positive factor | Weight | A rating of 5 means |
|---|---:|---|
| Business value | 15 | Material revenue, cost, risk, speed, or customer impact |
| Frequency and manual load | 10 | High-volume or recurring work with measurable labor burden |
| Context availability | 15 | Required facts are accessible, current, attributable, and permissioned |
| Tool readiness | 10 | Reliable APIs or controlled interfaces exist with observable results |
| Verifiability | 20 | Completion can be checked objectively or by a qualified reviewer |
| Reversibility | 10 | Errors can be detected, stopped, rolled back, or compensated |
| Workflow boundedness | 10 | Goal, scope, exceptions, and stopping condition are clear |
| Reuse potential | 10 | The method can be reused across meaningful task volume or customers |

Calculate:

`Positive score = sum(weight × rating / 5)`

Apply separate penalties:

| Penalty | Range | Use the maximum when |
|---|---:|---|
| Safety, privacy, legal, or financial risk | 0–15 | Failure can cause serious harm, regulated exposure, or irreversible action |
| Exception ambiguity | 0–10 | Rare cases dominate outcomes and cannot be reliably identified or escalated |

`Agent fit score = max(0, Positive score - penalties)`

Interpretation:

- 75–100: strong pilot candidate, subject to hard exclusions
- 60–74: viable only after closing named data, tool, or Eval gaps
- 40–59: use assistive mode or deterministic workflow first
- Below 40: do not prioritize as an Agent pilot

This score ranks candidates; it does not override safety or feasibility.

## 2. Hard exclusions

Defer autonomous execution when any of these is true:

- No accountable business owner or completion definition
- No lawful, reliable access to required data
- No mechanism to verify the final business result
- No safe human escalation path
- Irreversible high-impact action without approval and recovery controls
- Required tool cannot provide identity, authorization, or audit evidence
- Expected value is lower than integration, review, and maintenance cost

## 3. Architecture selection

| Architecture | Choose when | Avoid when |
|---|---|---|
| Deterministic software/rules | Inputs, decisions, and exceptions are stable | Natural-language ambiguity or dynamic planning dominates |
| RPA | A legacy UI is stable and no API exists | UI changes frequently or transaction risk is high |
| Single LLM call | One bounded classification, extraction, transformation, or draft | The task must act, observe, and revise |
| Fixed AI workflow | Steps and gates are known; probabilistic work is localized | Required steps cannot be predicted |
| Single Agent | The task needs dynamic planning and tool feedback within one domain | Work is easily expressed as a fixed workflow |
| Multi-Agent | Dynamic, separable roles require distinct context, tools, permissions, or independent review | The only reason is perceived sophistication or prompt length |

## 4. Workflow patterns

| Pattern | Selection rule | Required control |
|---|---|---|
| Prompt chaining | Known sequential subtasks make each step easier to verify | Gate between steps and stop on failed precondition |
| Routing | Inputs fall into reliably distinguishable categories | Structured route values and fallback for low confidence |
| Parallelization: sectioning | Independent subtasks can run concurrently | Dependency map and deterministic aggregation |
| Parallelization: voting | Independent attempts materially improve confidence | Diversity, quorum rule, and tie handling |
| Evaluator-optimizer | Feedback criteria are explicit and iteration improves quality | Maximum iterations and no-progress stop |
| Orchestrator-workers | The required subtasks cannot be known before inspection | Bounded worker scope, budget, shared state, and final verifier |

## 5. Multi-Agent gate

Approve a multi-Agent design only if at least one condition is evidenced and the expected benefit is measurable:

- Different roles require materially different tools or permissions
- Independent contexts would otherwise exceed reliable context limits
- Parallel work reduces critical-path latency
- Independent evaluation is needed to reduce correlated error
- Organizational ownership requires explicit handoffs

Also require all of the following:

- One system of record for task state
- Named owner for every task and transition
- Structured input/output contract for each Agent
- Handoff validation outside the model
- Shared budget, timeout, cancellation, and escalation policy
- Comparison against a single-Agent baseline

## 6. Harness checklist

Design the smallest set of required layers:

| Layer | Required design decisions |
|---|---|
| Trigger and channel | Event source, authentication, deduplication, priority, rate limit |
| Identity and tenancy | User/Agent identity, tenant boundary, role mapping, delegated authority |
| Context | Retrieval sources, freshness, attribution, access filtering, context budget |
| Planner/orchestrator | Goal, allowed plans, route schema, stopping condition, fallback |
| Tool registry | Owner, version, schemas, permissions, reliability, deprecation |
| Runtime | Isolation, network boundary, credentials, concurrency, cancellation |
| State | Task ID, status, owner, dependencies, outputs, decisions, timestamps |
| Memory | Retention purpose, write policy, retrieval policy, expiry, correction, deletion |
| Guardrails | Input, output, tool, policy, and data-loss checks |
| Human control | Clarification, approval, rejection, edit, takeover, resumption |
| Recovery | Retry, idempotency, checkpoint, rollback, compensation, dead-letter queue |
| Observability | End-to-end trace, step latency, tokens, tool status, route, policy decisions |
| Cost control | Per-run and per-tenant budget, model/tool limits, caching, circuit breaker |
| Versioning | Model, prompt, Skill, tool, policy, dataset, release, rollback |

## 7. State, memory, and handoff rules

- Store task status, ownership, dependencies, approvals, and final result in the system of record.
- Store only durable user or business facts in long-term memory; include source, timestamp, confidence, scope, and expiry.
- Treat summaries as derived artifacts, not authoritative facts.
- Handoff payloads must include task ID, objective, verified facts, completed actions, evidence, open decisions, risks, next action, owner, and permission scope.
- Never transfer credentials or implicit permissions through conversation text.
