# Enterprise Agent Blueprint

> **Status: Beta (V2)** — The workflow is structured and validated as a skill package, but its heuristic weights and behavioral test suite still require calibration on real projects.

A precise, reusable AI skill for deciding whether a task should use an Agent, designing the minimum safe architecture, and evaluating it from pilot to scale.

## What V2 does

- Selects one of five modes: Quick Triage, Audit, Architecture, Eval, or Full Blueprint
- Applies hard feasibility and risk gates before any task-fit score
- Reports raw fit, evidence confidence, risk tier, and maximum autonomy separately
- Maps actions to R0–R3 risk tiers instead of allowing business value to offset safety
- Screens model eligibility before model quality and cost comparisons
- Designs Harness, tool, state, memory, policy, recovery, incident, and human-review contracts
- Tests probabilistic stability with repeated runs and calibrates model judges against human labels
- Defines risk-based rollout gates, cost per successful task, ROI, organizational reuse, and productization
- Includes a behavioral Eval suite for the skill itself

## Important limitation

The task-fit weights and default thresholds are **prioritization heuristics, not verified industry standards or production authorization**. Calibrate them with real task outcomes, and never use a score to override a failed hard gate or approve a high-risk action.

## Repository structure

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── icon.svg
└── references/
    ├── architecture-and-workflow-patterns.md
    ├── eval-and-rollout.md
    ├── deliverable-templates.md
    └── skill-eval-cases.md
```

## Use

Use this repository as a skill package in an environment that supports `SKILL.md` skills.

Invoke it with:

```text
$design-enterprise-agent-workflows
```

Examples:

```text
Use $design-enterprise-agent-workflows in Quick Triage mode to decide whether our support-ticket workflow should use an Agent.
```

```text
Use $design-enterprise-agent-workflows in Audit mode to challenge this architecture, identify P0/P1/P2 risks, and define verification evidence.
```

```text
Use $design-enterprise-agent-workflows in Eval mode to build a repeated-run benchmark, judge-calibration plan, release gates, and online monitoring.
```

## Risk tiers

- **R0:** Read-only analysis, search, summaries, drafts
- **R1:** Reversible internal writes with verification and rollback
- **R2:** External communication or important record changes requiring approval
- **R3:** Financial, legal, employment, access/security, destructive, or hard-to-reverse actions; assistive only by default

## Core principles

1. Challenge whether the task needs an Agent.
2. Apply hard gates before heuristic scoring.
3. Keep risk, evidence confidence, and business value separate.
4. Prefer the least complex architecture.
5. Keep identity, authorization, approval, audit, budgets, and stop conditions deterministic.
6. Store task state in a system of record.
7. Measure end-to-end outcomes, behavioral stability, and cost per successful task.
8. Add multi-Agent complexity only after comparison with a single-Agent baseline.

## License

MIT
