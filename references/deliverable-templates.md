# Deliverable templates

Use the template for the selected mode. Do not output every template by default.

## 1. Quick Triage

- Decision: automate / assist / use non-Agent automation / defer
- Hard gates: Pass / Fail / Unknown
- Raw fit score:
- Evidence confidence:
- Risk tier:
- Maximum autonomy:
- Minimum safe pilot:
- Acceptance evidence:
- Largest uncertainty:
- Single next action:

## 2. Audit finding

| Priority | Confirmed or assumed | Evidence | Impact | Corrective action | Owner | Verification |
|---|---|---|---|---|---|---|

Use P0 for safety, authorization, irreversible harm, or invalid core assumptions; P1 for material delivery or economic risk; P2 for maintainability or optimization.

## 3. Assumption ledger

| ID | Assumption or evidence gap | Confidence | Decision affected | Fastest validation | Owner | Due |
|---|---|---:|---|---|---|---|

## 4. Task opportunity matrix

| Task | Hard gates | Raw fit | Evidence confidence | Priority signal | Risk tier | Autonomy cap | Key evidence | Decision |
|---|---|---:|---:|---:|---|---|---|---|

Never hide hard-gate failures inside the score.

## 5. Architecture decision record

- Decision:
- Mode and risk tier:
- Context:
- Options considered:
- Evidence:
- Consequences:
- Rejected alternatives:
- Evidence that would trigger reconsideration:

## 6. Workflow contract

| Step/state | Actor | Input | Decision/action | Tool/system | Output | Verification | Risk tier | Failure/escalation | Owner |
|---|---|---|---|---|---|---|---|---|---|

## 7. Model eligibility and routing

Eligibility:

| Model | Data/retention | Region/contract | Version control | Tool reliability | Operations | Eligible? | Evidence gap |
|---|---|---|---|---|---|---|---|

Routing:

| Route | Trigger | Primary | Fallback | Context/tools | Quality gate | Timeout/retry | Escalation | Cost/success |
|---|---|---|---|---|---|---|---|---:|

## 8. Tool contract

| Tool | Owner | Read/write | Schema | Identity/scope | Idempotency | Verification | Approval | Rollback | SLA |
|---|---|---|---|---|---|---|---|---|---|

## 9. Risk and autonomy matrix

| Action | Tier | Maximum autonomy | Identity | Evidence shown | Approval/prohibition | Verification | Recovery | Incident owner |
|---|---|---|---|---|---|---|---|---|

## 10. Human approval contract

| Action | Reviewer qualification | Review packet | Choices | Expiry | Fallback | Audit | Quality metric |
|---|---|---|---|---|---|---|---|

## 11. Eval plan

| Segment | Metric | Formula/source | Baseline | Target | Gate | Runs/case | Sample caveat | Owner | Cadence |
|---|---|---|---:|---:|---:|---:|---|---|---|

Also list critical pass/fail gates, judge calibration, Regression Tasks, Frontier Tasks, worst observed outcomes, and blind spots.

## 12. Rollout

| Stage | Action/risk scope | Deliverable | Entry evidence | Exit evidence | Rollback trigger | Kill switch | Owner | Timebox |
|---|---|---|---|---|---|---|---|---|

## 13. Economics

| Scenario | Volume | Stable success | Human minutes/task | Cost/success | Monthly benefit | Monthly cost | Net benefit | ROI | Payback |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|

Separate realized cash, redeployed capacity, risk avoidance, and speculative upside.

## 14. 7/30/90-day actions

| Horizon | Action | Deliverable | Owner | Acceptance evidence | Dependency |
|---|---|---|---|---|---|

End with the single next action that removes the largest uncertainty.
