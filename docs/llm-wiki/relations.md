# Repository relations
Repository: Fooocus

## tas-repository-standard
- Status: confirmed
- Relationship: provider/consumer
- Responsibility: the standard repository owns shared standard applicability and maintenance guidance; Fooocus owns its purpose, plans, local worker procedure, and repository-specific execution limits.
- Canonical sources: tas-repository-standard:registry/standards.yaml; tas-repository-standard:skills/repository-standard-maintenance/SKILL.md; Fooocus:PURPOSE.md; Fooocus:AGENTS.md
- Change rule: when the standard catalog or its applicable profile changes, apply the pinned maintenance skill to Fooocus and preserve the local project scope.
- Evidence: Fooocus:AGENTS.md sha256:04d778c3b906f2859805b03e6a6d561f6dd8bf14b92e1db85aa984a9d5d708d2
- Evidence: Fooocus:docs/GOAL_LONG_TERM.md sha256:63ba496d13687337a8c5fae2e7ada9cfbcefa4946b162ed860f3950d7e6be51a
- Evidence: tas-repository-standard:skills/repository-standard-maintenance/SKILL.md sha256:9f96375bfe83e9c27da508203bfe56ce3a0b1ba0471fc37233afa2624eb40dc0

## tas_autopilot
- Status: confirmed
- Relationship: operator/operated
- Responsibility: Fooocus owns product purpose and task evidence; TAS owns fleet registration, readiness gates, and the existing PR merge route.
- Canonical sources: contracts:registry/principles/tas-fleet-scope.yaml; tas_autopilot:AUTOMATION.md; Fooocus:docs/GOAL.md; Fooocus:docs/MILESTONES.md
- Change rule: when Fooocus readiness files change, validate the same published GOAL/MILESTONES state through the existing TAS route without changing dispatch or pause state.
- Evidence: contracts:registry/principles/tas-fleet-scope.yaml sha256:318d3daaf9a118c7fe89a008e72e6103405c87dbdec242bb5beaa8a6a0427cb3
- Evidence: tas_autopilot:AUTOMATION.md sha256:4d98419ee78bb0b73fdb06972e50f0fc7f8c768cb35123b3ee5d04c057b2c73f
- Evidence: Fooocus:docs/GOAL.md sha256:b3854c0cfff4bd5668cf1428ed650e4336a4f3d26246cd0b6460953c6f46859d
- Follow-up: [ ] TAS execution host, when its external Git hook path delegates to Fooocus's repository common hooks, install the managed commit-msg hook and verify it runs before a commit.
