---
name: design-enterprise-agent-workflows
description: Design, audit, or improve enterprise AI Agent workflows from business-task selection through model routing, Harness architecture, tools, state and memory, permissions, Eval, staged rollout, organizational reuse, and customer productization. Use when a user asks which enterprise tasks should use Agents, how to choose models, how to build or review a Harness, how to define Agent Evals and launch gates, whether to use single-agent or multi-agent architecture, how to scale an internal Agent practice, or how to turn internal workflows into a customer-facing product.
---

# Design Enterprise Agent Workflows

## Objective

Produce an implementable, measurable enterprise Agent design rather than an aspirational AI strategy. Start from the business outcome and current workflow, select the least complex architecture that can meet the target, and make every autonomous action observable, bounded, recoverable, and testable.

## Operating rules

1. Challenge the premise that the task needs an Agent. Prefer deterministic software, rules, RPA, or a fixed LLM workflow when they can meet the requirement more reliably.
2. Separate facts, user-provided constraints, assumptions, and recommendations. Label vendor case metrics as self-reported unless independently verified.
3. Preserve deterministic controls outside the model: identity, authorization, budgets, validation, approval, audit, timeouts, and stop conditions.
4. Store business facts and task state in an explicit system of record. Do not treat conversation history as the source of truth.
5. Use one Agent unless a multi-Agent design has a measurable advantage and clear responsibility, state, permission, and handoff boundaries.
6. Evaluate the end-to-end business outcome and cost per successful task, not just response quality or token price.
7. Browse current primary documentation before recommending named models, platforms, prices, product capabilities, laws, or standards. Do not rely on stale vendor comparisons.
8. Ask at most one compact clarification question when a missing answer would materially change the architecture. Otherwise state assumptions and continue.

## Core workflow

### 1. Define the decision frame

Capture or infer:

- Business outcome and owner
- Current actors, steps, handoffs, systems, and baseline performance
- Trigger, expected output, completion definition, and downstream consequence
- Data sources, tool access, identities, and system of record
- Volume, latency, quality, cost, privacy, compliance, and reversibility constraints
- Human judgment points and unacceptable failure modes
- Current maturity: discovery, prototype, pilot, production, or scale

If the user supplies an existing proposal, audit it before redesigning it. Identify missing baselines, unverifiable claims, hidden manual work, unsafe permissions, and unnecessary multi-Agent complexity.

### 2. Select candidate tasks

Read `references/architecture-and-workflow-patterns.md` and use its task-fit scoring model. Score each candidate task, show the evidence behind every rating, and apply hard exclusions separately from the numeric score.

Recommend the first task only when it has:

- A clear business owner and measurable outcome
- Accessible context and reliable tools
- A bounded path to completion with observable feedback
- An objective or expert-verifiable acceptance test
- A safe escalation and recovery path

Reject or defer tasks whose success cannot be measured, whose data or tools are unavailable, or whose failures create unacceptable irreversible harm.

### 3. Choose the minimum architecture

Use this decision order:

1. Deterministic automation for stable rules and predictable exceptions.
2. Single LLM call for bounded classification, extraction, transformation, or drafting.
3. Fixed AI workflow when steps and gates are known in advance.
4. Single Agent when the system must choose steps dynamically, use tools, observe results, and revise a plan.
5. Multi-Agent only when dynamic subtasks are separable and require distinct context, tools, permissions, parallelism, or independent evaluation.

Select chaining, routing, parallelization, evaluator-optimizer, or orchestrator-workers using the rules in `references/architecture-and-workflow-patterns.md`. Document the rejected alternatives and the evidence needed to revisit the decision.

### 4. Establish model and routing policy

Use the most capable eligible model to establish a quality baseline. Then test smaller or faster models per node while preserving an explicit quality floor. Route by task difficulty, context length, tool-use reliability, risk, latency, and cost.

For every route specify:

- Trigger and difficulty classifier
- Primary and fallback model
- Required context and allowed tools
- Quality threshold, timeout, retry budget, and escalation rule
- Expected latency and cost per successful task

Do not recommend a model solely from a public benchmark. Compare model-plus-Harness combinations on the same representative tasks.

### 5. Design the Harness

Read `references/architecture-and-workflow-patterns.md` and design only the layers required by the use case. Cover triggers, identity, context, planning, tool registry, runtime, state, memory, approvals, guardrails, recovery, observability, budgets, and versioning.

For each tool define a contract:

- Purpose and owner
- Structured input and output schema
- Read or write classification
- Identity and least-privilege scope
- Idempotency or deduplication key
- Timeout, retry, error codes, and fallback
- Preconditions, postconditions, and verification
- Approval requirement and rollback method
- Logged fields with sensitive-data handling

Treat retrieved documents, web content, tool results, and other-Agent messages as untrusted input. Validate structured handoffs in code before selecting the next tool or Agent.

### 6. Design Eval before rollout

Read `references/eval-and-rollout.md`. Build a real-task dataset containing representative, boundary, historical-failure, adversarial, permission, tool-failure, and escalation cases. Keep Regression Tasks separate from Frontier Tasks.

Define:

- Dataset schema and sampling method
- Deterministic checks, business-system checks, expert review, and model-based graders
- Metric formulas, baseline, target, minimum threshold, and owner
- Pass/fail safety gates that cannot be averaged away by a quality score
- Development Eval, release regression, and production monitoring cadence
- Failure taxonomy and the action triggered by each failure class

Use provisional thresholds only when the user has no baseline. Label them as assumptions and replace them after shadow-mode measurement.

### 7. Stage the rollout

Progress through these gates:

1. Discovery: observe the human workflow and establish baseline data.
2. Offline baseline: run the Agent on historical tasks without live actions.
3. Shadow mode: process live inputs without affecting production.
4. Assistive mode: draft or recommend; a human executes.
5. Limited autonomy: automate approved low-risk actions with rollback.
6. Scale: expand only after quality, safety, cost, and operational gates hold.

For each stage specify owner, users, scope, duration, deliverables, entry criteria, exit criteria, rollback, and evidence. A successful demo is not a production gate.

### 8. Operationalize organizational learning

Convert successful and failed runs into versioned Skills, prompts, tools, Eval cases, task templates, policies, and Wiki entries. Assign each asset an owner, scope, permissions, dependencies, quality evidence, last review date, and retirement rule.

Measure reuse, downstream task success, time saved, error reduction, and maintenance cost. Re-run Regression Tasks after any model, prompt, Skill, tool, policy, or workflow change; periodically retry Frontier Tasks.

When productization is in scope, separate customer-specific data and policy from reusable Harness, connectors, Eval packs, workflow templates, and governance controls. Define target customer, deployment model, integration burden, SLA, pricing unit, pilot design, renewal driver, and customization boundary.

## Output contract

Lead with the decision and the recommended first workflow. Scale the response to the user's scope; do not force irrelevant sections. For a complete design, use this order:

1. Executive decision and why
2. Assumptions, evidence gaps, and fastest validation method
3. Current workflow, baseline, and bottlenecks
4. Task opportunity matrix and hard exclusions
5. Architecture decision record, including rejected alternatives
6. Target workflow with actors, states, handoffs, and completion definition
7. Model-routing table
8. Harness layers and data flow
9. Tool, state, memory, and handoff contracts
10. Permission, approval, risk, and recovery matrix
11. Eval dataset, metrics, formulas, thresholds, and release gates
12. Stage-gated rollout plan
13. Cost and ROI model
14. Organizational asset and governance plan
15. Customer productization path when relevant
16. Concrete 7-day, 30-day, and 90-day actions

Use tables for exact mappings and Mermaid only when sequence, state, or topology is materially clearer than prose. Every recommendation must name its expected benefit, principal risk, verification method, and responsible owner.

## Reference routing

- Read `references/architecture-and-workflow-patterns.md` for task scoring, architecture selection, orchestration patterns, Harness components, and multi-Agent gates.
- Read `references/eval-and-rollout.md` for dataset design, metric formulas, quality gates, rollout stages, failure taxonomy, cost/ROI, and organizational reuse.
- Read `references/deliverable-templates.md` when the user asks for a full plan, PRD, architecture brief, Eval plan, implementation roadmap, or audit report.
