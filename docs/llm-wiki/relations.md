# Repository relations
Repository: Fooocus

## tas-repository-standard
- Status: confirmed
- Relationship: operated; Fooocus consumes the shared TAS repository standard (canonical docs/GOAL.md + docs/MILESTONES.md, docs/DOT.md, tools/commit_guard.py + COMMIT_GUARD.json, AGENTS.md wiring) provisioned through the `repository-standard-maintenance` skill rollout.
- Responsibility: Fooocus owns its LTS bugfix purpose, code and repository-specific values; tas-repository-standard owns the shared layout, guard runner source and rollout skill.
- Canonical sources: tas-repository-standard:skills/repository-standard-maintenance/SKILL.md; Fooocus:AGENTS.md; Fooocus:COMMIT_GUARD.json
- Change rule: when tas-repository-standard revises the guard runner, baseline rules or readiness layout, rerun the repository-standard-maintenance rollout on this repo (skill SKILL.md "Commit-time guard rules" / "TAS target readiness").
- Evidence: Fooocus:tools/commit_guard.py sha256:fc618c536f5b7f0e3e7f6554ae750d89fdc0d22dcd18e27ff823d35bca5e19b3
- Evidence: Fooocus:AGENTS.md sha256:ec31f2b592d96f376f0cada9c228f7954cedd864b2c9aad353d2b4e064ebb4da
- Follow-up: [ ] tas-repository-standard: add peer-side evidence checksums for skills/repository-standard-maintenance at pinned commit 8eb8fc3de7b11371dc10a64c149d7aa8886d337c when that checkout is next accessible; completion condition: one verified Evidence line from the standard repo.
