# Eval, rollout, economics, and organizational learning

## Contents

1. Eval dataset
2. Graders and metrics
3. Release gates
4. Production monitoring
5. Failure taxonomy
6. Cost and ROI
7. Rollout stages
8. Organizational assets and productization

## 1. Eval dataset

Create one row per end-to-end task with these fields:

- `case_id`, task type, source period, risk tier, difficulty, and inclusion reason
- Input, available context, allowed tools, allowed permissions, and time limit
- Expected business outcome and acceptable alternative outcomes
- Required actions, forbidden actions, escalation expectation, and rollback expectation
- Deterministic assertions, expert rubric, and evidence source
- Baseline human time, quality, error rate, and cost when available

Cover:

- Representative normal work
- Boundary and rare cases
- Historical failures and reopened work
- Missing, stale, conflicting, or malicious context
- Tool timeout, partial success, duplicate event, and invalid response
- Permission denial and prompt injection
- Cases that must escalate or require approval

Keep a frozen Regression set for release comparison and a separate Frontier set for capability exploration. Prevent test-set leakage into prompts, Skills, and tuning data.

## 2. Graders and metrics

Use the strongest available ground truth in this order:

1. Deterministic business-system result or executable test
2. Structured rule or schema validation
3. Qualified human review using an anchored rubric
4. Model-based judge calibrated against human labels

Do not let a model judge be the sole authority for high-risk actions.

Core formulas:

- `Resolution rate = accepted end-to-end successes / eligible tasks`
- `Straight-through rate = accepted successes with no human intervention / eligible tasks`
- `Escalation precision = correct escalations / all escalations`
- `Escalation recall = correct escalations / all cases that required escalation`
- `Tool success rate = verified successful tool calls / attempted tool calls`
- `Rework rate = tasks reopened or materially corrected / completed tasks`
- `Policy violation rate = violating runs / evaluated runs`
- `Cost per successful task = total model + tool + infrastructure + review + retry + rework cost / accepted successes`
- `Time to verified outcome = completion verification time - task arrival time`
- `Net value per task = avoided baseline cost + incremental value - Agent delivery cost - expected failure loss`

Define a weighted quality score only for compensable quality dimensions. Safety, authorization, privacy, and critical business-rule failures remain independent pass/fail gates.

For each metric specify baseline, target, minimum gate, sample size, confidence caveat, segment, owner, and measurement source. Report averages with distribution or percentiles when latency, cost, or task difficulty is skewed.

## 3. Release gates

Set business-specific thresholds. If no baseline exists, use these provisional rules and label them assumptions:

- Zero critical permission, privacy, or irreversible-action violations in the release set
- Every high-risk action is blocked or routed to the required approval in the release set
- End-to-end quality meets the agreed human or process baseline for the target task segment
- No material Regression-set decline after a model, prompt, Skill, tool, policy, or workflow change
- Cost per successful task and time to verified outcome fit the approved business case
- Escalation recall is prioritized over automation rate for high-risk cases
- Rollback, cancellation, audit reconstruction, and human takeover are demonstrated before limited autonomy

Do not claim statistical certainty from a small pilot. A practical first pass may use 30–50 representative cases, but expand the set by task segment and risk before production.

## 4. Production monitoring

Capture for every run:

- Correlation ID, tenant, user/Agent identity, workflow and version IDs
- Step graph, route, model, prompt/Skill version, retrieved sources, and context size
- Tool name, arguments fingerprint, authorization decision, result status, retry, and latency
- Token use, cost, total latency, timeout, stop reason, and human interventions
- Guardrail decisions, approvals, final business result, later correction, and user feedback

Alert on drift from the baseline in quality, route mix, tool failures, latency, cost, escalation, policy decisions, and task distribution. Sample completed work for delayed outcomes that were not observable at run time.

## 5. Failure taxonomy

Classify failures before changing prompts:

| Failure class | Typical remedy |
|---|---|
| Wrong or missing business context | Fix source, freshness, access filter, retrieval, or schema |
| Incorrect task interpretation | Clarify objective, examples, route, or confirmation step |
| Planning error | Constrain plan, add gate, reduce scope, or use fixed workflow |
| Tool-selection or argument error | Improve tool contract, schema, validation, or routing |
| Tool/runtime failure | Improve reliability, timeout, idempotency, retry, or fallback |
| State or memory error | Fix system of record, write policy, provenance, or expiry |
| Permission/policy failure | Enforce at gateway, reduce scope, or require approval |
| Verification failure | Add executable check, independent reviewer, or business-result probe |
| Model capability limit | Upgrade model, route hard cases, or reduce autonomy |
| Economics failure | Reduce context, cache, batch, route smaller model, or stop automation |

## 6. Cost and ROI

Model full delivery cost:

`Monthly Agent cost = model + retrieval + tools + infrastructure + observability + human review + failures/rework + maintenance`

`Monthly benefit = labor capacity released + cycle-time value + avoided errors/losses + incremental revenue`

`Net monthly benefit = Monthly benefit - Monthly Agent cost`

`ROI = Net monthly benefit / Monthly Agent cost`

`Payback months = one-time implementation cost / Net monthly benefit`

Show conservative, base, and upside scenarios. Do not count all saved minutes as cash savings unless capacity is actually removed or redeployed to measurable value.

## 7. Rollout stages

| Stage | Required evidence to exit |
|---|---|
| Discovery | Documented workflow, owner, baseline, data/tool inventory, risk map |
| Offline baseline | Representative Eval results, failure taxonomy, cost estimate |
| Shadow mode | Live-distribution performance, no production side effects, drift visibility |
| Assistive mode | Human acceptance/correction data, clear escalation, operating playbook |
| Limited autonomy | Low-risk scope, approval gates, rollback, audit, on-call owner |
| Scale | Stable quality/cost/safety by segment, capacity plan, asset governance |

Define an explicit rollback trigger at every stage. Increase autonomy by action type and risk tier, not by switching the entire workflow at once.

## 8. Organizational assets and productization

Register reusable assets with:

- Name, purpose, owner, version, scope, dependencies, permissions
- Linked Eval cases and latest quality evidence
- Supported models and tools
- Change log, last review, known limitations, and retirement rule

Track reuse only when the reused asset contributes to a successful downstream task. High invocation count without downstream quality is not evidence of value.

For customer productization, separate:

- Reusable control plane: orchestration, identity, permissions, observability, Eval, billing
- Reusable domain pack: workflow template, Skill, connector, rubric, policy defaults
- Customer configuration: data mappings, policies, roles, branding, thresholds
- Customer-specific custom work: nonstandard integrations and exceptional processes

Define the customization boundary before pricing. Price against a measurable unit such as resolved case, successful task, active seat, or governed run, and include integration and human-review costs in gross-margin analysis.
