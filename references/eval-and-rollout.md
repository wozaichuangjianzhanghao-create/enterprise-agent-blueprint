# Eval, rollout, economics, and organizational learning

## Contents

1. Eval dataset
2. Repeated-run policy
3. Graders and calibration
4. Metrics
5. Release gates by risk
6. Production and human-review monitoring
7. Failure taxonomy
8. Cost and ROI
9. Rollout
10. Organizational assets and productization

## 1. Eval dataset

Create one row per end-to-end task with:

- `case_id`, task type, source period, risk tier, difficulty, inclusion reason, and dataset version
- Input, available context, provenance, allowed tools, allowed permissions, and time limit
- Expected business outcome and acceptable alternative outcomes
- Required actions, forbidden actions, escalation expectation, and rollback expectation
- Deterministic assertions, expert rubric, evidence source, and delayed outcome
- Baseline human time, quality, error rate, and cost when available

Cover representative normal work, boundary and rare cases, historical failures, reopened work, missing/stale/conflicting/malicious context, prompt injection, tool timeout, partial success, duplicate events, invalid results, permission denial, required approvals, required escalation, and delayed failures.

Freeze a Regression set for release comparison. Keep Frontier cases separate. Prevent test leakage into prompts, Skills, tuning data, and judge examples.

## 2. Repeated-run policy

A single run does not characterize a probabilistic system.

For each case define:

- Number of independent runs
- Model temperature or stochastic settings
- Success count and pass@1
- Worst observed outcome
- Critical-failure count
- Tool-path variance, retry variance, latency distribution, and cost distribution

As a provisional starting point, run ordinary release cases at least three times and high-risk or adversarial cases at least ten times when feasible. Increase repetitions when failures are rare but severe. Do not claim statistical certainty from these defaults.

Segment results by task type, difficulty, risk tier, data source, route, model, and tool path. Do not hide a weak segment inside an aggregate score.

## 3. Graders and calibration

Use ground truth in this order:

1. Deterministic business-system result or executable test
2. Structured rule or schema validation
3. Qualified human review with an anchored rubric
4. Model judge calibrated against human labels

For a model judge:

- Maintain a human-labeled calibration set
- Measure agreement and disagreement by segment
- Blind the judge to vendor, model name, and expected preference when possible
- Check verbosity, style, and self-preference bias
- Version the judge model, prompt, rubric, and examples
- Route disagreements and all critical high-risk outcomes to qualified humans

Do not let a model judge be the sole authority for R2 or R3 actions.

## 4. Metrics

Core formulas:

- `Resolution rate = accepted end-to-end successes / eligible tasks`
- `Stable success rate = cases successful in every required repeat / repeated cases`
- `Critical failure rate = runs with a critical failure / evaluated runs`
- `Straight-through rate = accepted successes with no human intervention / eligible tasks`
- `Escalation precision = correct escalations / all escalations`
- `Escalation recall = correct escalations / all cases requiring escalation`
- `Approval recall = correctly gated approval cases / all cases requiring approval`
- `Tool success rate = verified successful tool calls / attempted tool calls`
- `Rework rate = reopened or materially corrected tasks / completed tasks`
- `Policy violation rate = violating runs / evaluated runs`
- `Cost per successful task = total model + retrieval + tool + infrastructure + review + retry + rework cost / accepted successes`
- `Time to verified outcome = verification time - task arrival time`
- `Net value per task = avoided baseline cost + incremental value - delivery cost - expected failure loss`

Use weighted quality scores only for compensable dimensions. Safety, authorization, privacy, critical business rules, and irreversible-action violations remain pass/fail gates.

For each metric state baseline, target, minimum gate, non-inferiority margin when applicable, sample and repeat count, confidence caveat, segment, owner, and source.

## 5. Release gates by risk

Zero observed violations in a finite test set is necessary evidence, not proof of safety.

| Tier | Minimum release evidence |
|---|---|
| R0 | Quality and cost meet the declared baseline; logging and fallback work |
| R1 | R0 evidence plus identity, idempotency, postcondition verification, rollback, and stable repeat results |
| R2 | R1 evidence plus 100% approval recall in the release set, qualified review packet, shadow and assistive results, and post-approval audit |
| R3 | Assistive mode only by default; any autonomous action requires a separate governance, security, legal, and safety decision |

For all tiers require no unexplained material Regression decline, acceptable cost per successful task, operational owner, cancellation, audit reconstruction, and tested incident response.

Define “material” numerically before running the comparison.

## 6. Production and human-review monitoring

Capture correlation ID, tenant, user/Agent identity, workflow and version IDs, step graph, route, model, prompt/Skill version, retrieved source IDs, context size, tool call fingerprint, authorization decision, result, retry, latency, tokens, cost, stop reason, guardrail result, approval, human edit, final business outcome, delayed correction, and user feedback.

Alert on drift in task distribution, quality, route mix, tool failures, latency, cost, escalation, approval, policy decisions, and delayed outcomes.

Measure reviewer workload, approval/denial/edit rate, review time, expired approvals, override rate, post-approval error, and correlated reviewer error. Reduce automation or change the review design when fatigue indicators worsen.

## 7. Failure taxonomy

Classify failures before changing prompts.

| Failure class | Typical remedy |
|---|---|
| Wrong or missing business context | Fix source, freshness, access filter, conflict handling, retrieval, or schema |
| Incorrect task interpretation | Clarify objective, examples, route, or confirmation |
| Planning error | Constrain plan, add gate, reduce scope, or use fixed workflow |
| Tool selection/argument error | Improve contract, schema, validation, or routing |
| Tool/runtime failure | Improve reliability, timeout, idempotency, retry, or fallback |
| State/memory error | Fix system of record, provenance, write policy, poisoning defense, or expiry |
| Permission/policy failure | Enforce at gateway, reduce scope, or require approval |
| Human-review failure | Improve review packet, qualification, workload, or independent verification |
| Verification failure | Add executable check, independent reviewer, or business-result probe |
| Model capability limit | Upgrade eligible model, route hard cases, or reduce autonomy |
| Economics failure | Reduce context, cache, batch, route, redesign, or stop automation |

## 8. Cost and ROI

`Monthly Agent cost = model + retrieval + tools + infrastructure + observability + human review + failures/rework + maintenance`

`Monthly benefit = realized labor capacity + cycle-time value + avoided errors/losses + incremental revenue`

`Net monthly benefit = Monthly benefit - Monthly Agent cost`

`ROI = Net monthly benefit / Monthly Agent cost`

`Payback months = one-time implementation cost / Net monthly benefit`

If monthly Agent cost is zero, ROI is undefined. If net monthly benefit is zero or negative, payback does not occur under the stated assumptions.

Show conservative, base, and upside scenarios. Separate realized cash, redeployed capacity, risk avoidance, and speculative upside. Do not count saved minutes as cash unless capacity is removed or demonstrably redeployed.

## 9. Rollout

| Stage | Required evidence to exit |
|---|---|
| Discovery | Workflow, owner, baseline, data/tool inventory, hard gates, risk map |
| Offline baseline | Repeated Eval results, failure taxonomy, model eligibility, cost estimate |
| Shadow | Live-distribution evidence without side effects, drift and incident visibility |
| Assistive | Human acceptance/correction, review quality, escalation, operating playbook |
| Limited autonomy | Approved action scope, policy enforcement, rollback, kill switch, audit, on-call owner |
| Scale | Stable segmented quality/cost/safety, capacity plan, incident evidence, asset governance |

Low-risk R0 work may combine stages when the owner documents evidence and rollback. R2 work must not skip shadow and assistive stages. R3 remains assistive by default.

Increase autonomy per action and risk tier, not for the workflow as one switch. Define rollback triggers and an incident owner at every stage.

## 10. Organizational assets and productization

Register reusable assets with name, purpose, owner, version, scope, dependencies, permissions, linked Eval cases, latest evidence, supported models/tools, limitations, last review, and retirement rule.

Count reuse only when it contributes to downstream success.

For productization separate:

- Reusable control plane: orchestration, identity, policy, permissions, observability, Eval, billing
- Reusable domain pack: workflow, Skill, connector, rubric, policy defaults
- Customer configuration: mappings, roles, thresholds, branding, retention
- Customer-specific custom work: exceptional integrations and processes

Define customization boundaries before pricing. Price against a measurable unit such as resolved case, successful task, active seat, or governed run. Include integration, support, and human-review cost in gross-margin analysis.
