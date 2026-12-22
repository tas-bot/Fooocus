# Fooocus Worker Instructions

## Current target

- Plan: `PLAN-FOOOCUS-001` in [ORDER.md](../ORDER.md) and [the long-term plan](GOAL_LONG_TERM.md).
- Work ID: none. [GOAL.md](GOAL.md) has no ready Next Action because this packet has no concrete product defect or acceptance criteria.
- Do not start a worker, implementation, or product test run from this blocked state.

## On a future bounded task

Use the task's authorized scope and the existing Fooocus purpose in [readme.md](../readme.md). Confirm that the task names existing behavior, a reproducible defect, and verifiable acceptance criteria. Add one stable Work ID with `Plan Ref: PLAN-FOOOCUS-001` to [MILESTONES.md](MILESTONES.md), link it as the sole ready action in [GOAL.md](GOAL.md), and update this target only after the same public commit validates the chain. Preserve the LTS boundary and do not select a business goal or copy unprovided business identifiers.

## Verification and delivery

For documentation-only changes, verify the plan links, IDs, and ready-state structure without running the product suite. For an authorized code fix, follow the relevant project tests and the task's acceptance criteria. Use the configured TAS PR route; do not push directly to a default branch or merge from this worker.
