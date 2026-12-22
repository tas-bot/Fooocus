# Repository relations
Repository: Fooocus

## tas_autopilot
- Status: confirmed
- Relationship: operator/operated
- Responsibility: Fooocus owns product behavior, purpose, and task evidence; TAS owns fleet registration, readiness gates, dispatch, and the configured PR merge route.
- Canonical sources: contracts:registry/principles/tas-fleet-scope.yaml; tas_autopilot:AUTOMATION.md; Fooocus:AGENTS.md; Fooocus:docs/GOAL.md
- Change rule: when Fooocus readiness documents change, validate their state on the same published revision and use the existing TAS route; do not change enable/pause, host, or budget gates.
- Evidence: contracts:registry/principles/tas-fleet-scope.yaml sha256:318d3daaf9a118c7fe89a008e72e6103405c87dbdec242bb5beaa8a6a0427cb3
- Evidence: tas_autopilot:AUTOMATION.md sha256:4d98419ee78bb0b73fdb06972e50f0fc7f8c768cb35123b3ee5d04c057b2c73f
- Evidence: Fooocus:AGENTS.md sha256:bcc7e8e39b853ec8f7cbcec0a6f583f8c401640c129603f3438a00f6b3202ee3
- Evidence: Fooocus:docs/GOAL.md sha256:7acdb105ba5425deb8d02d2634d642a32c7a62b03f1c0b8d56a2c74f1623a69e
