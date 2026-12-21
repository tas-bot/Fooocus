# Fooocus Worker Instructions

## Work scope

Use the current published [goal](GOAL.md), [milestones](MILESTONES.md), [long-term plan](GOAL_LONG_TERM.md), and [project purpose](../PURPOSE.md) to bound each task. Fooocus is in limited LTS: work on existing-functionality bugs with a concrete reproduction and acceptance condition. Do not start ordinary implementation while the goal has no ready Work.

## Verification

For a code fix, follow the affected implementation and existing tests. The repository documents `python -m unittest tests/` in [development.md](../development.md); run the relevant repository test entrypoint required by the task and report the exact result. For documentation-only changes, verify the changed links and required document structure without running the product suite.

## Handoff

Keep changes within the task's scope and preserve the existing project status. Use the configured TAS publication route for a non-draft PR and hand it to the existing TAS merge scope. Do not push directly to a default branch or merge the PR from the worker.
