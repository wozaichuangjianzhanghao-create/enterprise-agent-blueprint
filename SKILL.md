---
name: design-enterprise-agent-workflows
description: Design, audit, or improve enterprise and organizational AI Agent workflows from task selection through architecture, model eligibility and routing, Harness, tools, state and memory, permissions, Eval, rollout, organizational reuse, and productization. Use for business or organizational questions about which tasks should use Agents, fixed workflow versus single-agent or multi-agent design, Harness and tool contracts, risk-based autonomy, Agent Eval and release gates, scaling internal Agent practices, or converting validated internal workflows into customer-facing capabilities.
---

# Design Enterprise Agent Workflows

## Objective

Produce an implementable, evidence-based Agent decision or design. Start from the business outcome and current workflow, apply hard risk and feasibility gates before scoring, select the least complex architecture that can meet the target, and make every autonomous action observable, bounded, recoverable, and testable.

Treat all numeric weights and default thresholds in this skill as provisional heuristics until they are calibrated on the user's real task data.

## Operating rules

1. Select a response mode before analyzing: Quick Triage, Audit, Architecture, Eval, or Full Blueprint. Default to Quick Triage.
2. Challenge whether the task needs an Agent. Prefer deterministic software, rules, retrieval, RPA, a single model call, or a fixed AI workflow when sufficient.
3. Apply hard exclusions before task scoring. Never allow business value to offset an unacceptable safety, privacy, legal, financial, or authorization risk.
4. Report the task-fit score, evidence confidence, and risk tier separately. Do not present one blended number as proof.
5. Map risk tier to a maximum autonomy level. Human approval is a control only when the reviewer has adequate context, authority, time, and a usable rollback path.
6. Keep identity, authorization, budgets, validation, approval, audit, timeouts, and stop conditions deterministic and outside the model.
7. Store business facts and task state in an explicit system of record. Do not treat conversation history or an Agent summary as the source of truth.
8. Use one Agent unless a multi-Agent design has a measured advantage or a mandatory permission boundary.
9. Evaluate end-to-end business outcomes, behavioral stability, safety, and cost per successful task, not only response quality or token price.
10. Separate facts, user-provided constraints, assumptions, and recommendations. Label vendor metrics as self-reported unless independently verified.
11. Browse current primary documentation before recommending named models, platforms, prices, capabilities, laws, or standards.
12. Use risk-based clarification: proceed with explicit assumptions for low-risk exploration; ask one compact batch of up to five blocking questions for medium-risk design; stop autonomous-design recommendations for high-risk work when identity, data, authority, impact, or recovery information is missing.

## Workflow

### 0. Select the response mode

| Mode | Use when | Default depth |
|---|---|---|
| Quick Triage | Decide whether a task should use an Agent and what to test first | One decision, key evidence gaps, risk tier, minimum pilot |
| Audit | Review an existing proposal or workflow | Findings ordered by severity, evidence, and corrective action |
| Architecture | Design workflow, Harness, state, tools, permissions, and model routing | Implementation-level contracts and decisions |
| Eval | Build datasets, graders, metrics, release gates, and monitoring | Measurement plan with formulas and owners |
| Full Blueprint | Create an end-to-end enterprise program | All modules, roadmap, economics, governance, and productization |

Do not produce a Full Blueprint unless the user requests a complete plan or the scope clearly requires it.

### 1. Define the decision frame

Capture or infer:

- Business outcome, owner, user, and affected parties
- Current actors, steps, handoffs, systems, baseline performance, and failure cost
- Trigger, input, expected output, completion definition, and downstream consequence
- Data sources, provenance, freshness, access, identity, and system of record
- Volume, latency, quality, cost, privacy, compliance, and reversibility constraints
- Human judgment points, unacceptable failures, and incident owner
- Current maturity: discovery, prototype, pilot, production, or scale

If auditing an existing proposal, identify missing baselines, unverifiable claims, hidden manual work, approval theater, unsafe permissions, unowned state, and unnecessary Agent complexity before proposing replacements.

### 2. Apply hard gates

Read `references/architecture-and-workflow-patterns.md`. Check ownership, lawful data access, verifiability, escalation, authorization, recovery, and economic plausibility before scoring.

If a hard gate fails, recommend one of:

- Defer the task
- Restrict it to read-only or assistive mode
- Replace Agent behavior with deterministic controls
- Close the named data, tool, authorization, or verification gap first

### 3. Score fit and evidence separately

Use the heuristic scoring model in `references/architecture-and-workflow-patterns.md`.

Always report:

- Raw task-fit score
- Evidence confidence
- Risk tier
- Maximum autonomy
- Hard-gate status
- Most decision-sensitive assumption

Do not use a score to authorize production or high-risk actions.

### 4. Choose the minimum architecture

Use this order:

1. Deterministic software or rules
2. Retrieval or search without autonomous action
3. Single model call
4. Fixed AI workflow
5. Single Agent
6. Multi-Agent

Select prompt chaining, routing, parallelization, evaluator-optimizer, or orchestrator-workers only when the task structure justifies the pattern. Document rejected alternatives and evidence that would trigger reconsideration.

### 5. Assign risk tier and autonomy cap

Use the R0–R3 model in `references/architecture-and-workflow-patterns.md`. Classify each action, not only the overall workflow. A workflow may automate R0 steps while requiring approval for R2 steps.

For every R1–R3 action, define identity, permission, evidence shown to the reviewer, approval or prohibition, verification, rollback or compensation, and incident owner.

### 6. Establish model eligibility and routing

Screen models for data use, retention, region, contractual eligibility, version control, tool reliability, throughput, latency, context, fallback, and cost before comparing quality.

Use the strongest eligible model to establish a baseline. Then test smaller or faster eligible models per node while preserving a declared quality floor.

For every route specify:

- Trigger and difficulty classifier
- Primary and fallback model
- Required context and allowed tools
- Quality threshold, timeout, retry budget, and escalation
- Expected latency and cost per successful task

Compare model-plus-Harness combinations on the same representative tasks. Do not choose from public benchmarks alone.

### 7. Design Harness and human control

Read `references/architecture-and-workflow-patterns.md`. Design only the required layers: triggers, identity, context, planning, policy engine, tool registry, runtime, state, memory, approvals, guardrails, recovery, observability, budgets, incident controls, and versioning.

For each tool define purpose, owner, structured schema, read/write class, identity, least-privilege scope, idempotency, timeout, retry, error behavior, preconditions, postconditions, verification, approval, rollback, and logged fields.

Treat retrieved documents, web content, tool results, and other-Agent messages as untrusted input. Validate routes and handoffs outside the model.

For human approval, define the review packet, qualified reviewer, decision options, response time, expiry, fallback, audit evidence, and review-quality metrics. Do not equate the presence of an approval button with effective oversight.

### 8. Design Eval before rollout

Read `references/eval-and-rollout.md`. Build a real-task dataset with representative, boundary, historical-failure, adversarial, permission, tool-failure, escalation, and delayed-outcome cases.

Separate Regression Tasks from Frontier Tasks. Repeat probabilistic cases, measure variance and worst outcomes, calibrate model judges against human labels, and keep critical safety gates independent from compensable quality scores.

Specify dataset, graders, metric formulas, segments, repeat count, baseline, target, minimum gate, owner, cadence, failure taxonomy, and action triggered by failure.

### 9. Stage rollout by risk

Use discovery, offline baseline, shadow, assistive, limited autonomy, and scale as gates rather than a mandatory ceremony.

Low-risk work may combine stages with explicit owner approval and evidence. R2 work must not skip shadow and assistive measurement. R3 work remains assistive unless a separate governance and safety review authorizes a narrower action.

Define scope, owner, entry evidence, exit evidence, rollback trigger, kill switch, incident response, and evidence retention at every stage.

### 10. Operationalize learning

Convert validated successes and failures into versioned Skills, prompts, tools, Eval cases, task templates, policies, and Wiki entries. Assign owner, scope, permissions, dependencies, quality evidence, review date, limitations, and retirement rule.

Measure reuse only when it contributes to downstream task success. Re-run Regression Tasks after any model, prompt, Skill, tool, policy, or workflow change; periodically retry Frontier Tasks.

When productization is in scope, separate customer-specific data and policy from reusable control plane, connectors, Eval packs, workflow templates, and governance. Define target customer, deployment, integration burden, SLA, pricing unit, pilot, renewal driver, and customization boundary.

## Output contract

Lead with the decision. Match the selected mode.

### Quick Triage

Return:

1. Decision: automate, assist, defer, or use a non-Agent alternative
2. Hard-gate status
3. Task-fit score with evidence confidence
4. Risk tier and autonomy cap
5. Minimum safe pilot and acceptance evidence
6. Single next action that removes the largest uncertainty

### Audit

Return findings ordered P0, P1, and P2. For every finding state evidence, impact, corrective action, owner, and verification. Distinguish confirmed defects from assumptions.

### Architecture

Return the target workflow, architecture decision record, model eligibility and routing, Harness layers, tool/state/memory contracts, permission and review design, recovery, and observability.

### Eval

Return dataset design, repeat policy, graders and calibration, metrics and formulas, segment-level thresholds, safety gates, release comparison, and online monitoring.

### Full Blueprint

Combine the relevant sections above, then add rollout, economics, organizational governance, productization, and 7/30/90-day actions.

Use tables for exact mappings and Mermaid only when sequence, state, or topology is materially clearer. Every recommendation must name expected benefit, principal risk, evidence or assumption, verification method, and responsible owner.

## Reference routing

- Read `references/architecture-and-workflow-patterns.md` for hard gates, fit and confidence scoring, risk tiers, architecture patterns, model eligibility, Harness, human approval, and multi-Agent gates.
- Read `references/eval-and-rollout.md` for dataset design, repeated-run testing, judge calibration, metrics, release gates, monitoring, rollout, economics, and organizational reuse.
- Read `references/deliverable-templates.md` for exact output formats.
- Read `references/skill-eval-cases.md` when validating or updating this Skill, or when the user asks whether the Skill itself is reliable.
