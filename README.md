# Enterprise Agent Blueprint

A precise, reusable AI skill for designing, evaluating, and scaling enterprise Agent workflows.

## What it does

- Scores candidate tasks and applies hard exclusion rules before recommending Agent automation
- Chooses the minimum sufficient architecture: deterministic automation, LLM call, fixed workflow, single Agent, or multi-Agent
- Designs model routing, fallbacks, quality floors, latency budgets, and cost controls
- Specifies Harness layers, tool contracts, explicit state, memory, permissions, approvals, recovery, and observability
- Builds real-task Evals with formulas, regression suites, frontier tasks, safety gates, and production monitoring
- Defines a staged path from discovery and shadow mode to limited autonomy and scale
- Models cost per successful task, ROI, organizational reuse, and customer productization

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
    └── deliverable-templates.md
```

## Use

Use this repository as a skill package in an environment that supports `SKILL.md` skills.

Invoke it explicitly with:

```text
$design-enterprise-agent-workflows
```

Example:

```text
Use $design-enterprise-agent-workflows to audit our customer-support workflow and design a measurable pilot, Harness, Eval plan, permission model, and rollout gates.
```

## Design principles

1. Challenge whether the task needs an Agent.
2. Prefer the least complex architecture that can meet the business outcome.
3. Keep identity, authorization, budgets, approval, audit, and stop conditions deterministic.
4. Store business state in a system of record, not only in conversation history.
5. Measure end-to-end outcomes and cost per successful task.
6. Add multi-Agent complexity only when it produces a measurable advantage.

## License

MIT
