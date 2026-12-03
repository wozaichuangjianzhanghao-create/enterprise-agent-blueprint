# Deliverable templates

Use only the sections needed for the user's scope.

## 1. Executive decision

- Recommended first workflow:
- Business outcome and owner:
- Recommended architecture:
- Why this is the minimum sufficient design:
- Expected benefit:
- Principal risk:
- Verification method:
- Decision required now:

## 2. Assumption ledger

| ID | Assumption or evidence gap | Why it matters | Fastest validation | Owner | Due |
|---|---|---|---|---|---|

## 3. Task opportunity matrix

| Task | Value | Frequency | Context | Tools | Verifiability | Reversibility | Boundedness | Reuse | Penalties | Fit score | Decision |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|

List hard exclusions below the table. Never hide them inside the score.

## 4. Architecture decision record

- Decision:
- Status:
- Context:
- Options considered:
- Evidence:
- Consequences:
- Rejected alternatives:
- Evidence that would trigger reconsideration:

## 5. Workflow contract

| Step/state | Actor | Input | Decision/action | Tool/system | Output | Verification | Failure/escalation | Owner |
|---|---|---|---|---|---|---|---|---|

## 6. Model routing

| Route | Trigger | Primary model | Fallback | Context/tools | Quality gate | Timeout/retry | Escalation | Expected cost |
|---|---|---|---|---|---|---|---|---:|

## 7. Tool contract

| Tool | Owner | Read/write | Input/output schema | Identity/scope | Idempotency | Verification | Approval | Rollback | SLA |
|---|---|---|---|---|---|---|---|---|---|

## 8. Risk and permission matrix

| Action | Risk tier | Data scope | Agent permission | Guardrail | Human approval | Audit evidence | Recovery |
|---|---|---|---|---|---|---|---|

## 9. Eval plan

| Metric | Formula/source | Baseline | Target | Minimum gate | Segment/sample | Owner | Cadence |
|---|---|---:|---:|---:|---|---|---|

Also list critical pass/fail gates, dataset composition, graders, Regression Tasks, Frontier Tasks, and known blind spots.

## 10. Rollout plan

| Stage | Scope | Deliverable | Entry | Exit | Rollback trigger | Owner | Timebox |
|---|---|---|---|---|---|---|---|

## 11. Economics

| Scenario | Volume | Success rate | Human minutes/task | Cost/success | Monthly benefit | Monthly cost | Net benefit | ROI | Payback |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|

State which benefits are realized cash, redeployed capacity, risk avoidance, or speculative upside.

## 12. 7/30/90-day actions

| Horizon | Action | Deliverable | Owner | Acceptance evidence | Dependency |
|---|---|---|---|---|---|

End with the single next action that removes the largest uncertainty.
