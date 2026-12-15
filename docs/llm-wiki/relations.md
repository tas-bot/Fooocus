# Repository relations
Repository: Fooocus

## lllyasviel/Fooocus
- Status: hypothesis
- Relationship: source/copy — this TAS-managed checkout pulls from upstream lllyasviel/Fooocus (origin) and publishes through the tas-bot/Fooocus fork (remote `tas-bot`).
- Responsibility: upstream owns the product source; this checkout owns TAS provisioning and landing.
- Canonical sources: origin=https://github.com/lllyasviel/Fooocus.git, tas-bot=https://github.com/tas-bot/Fooocus.git
- Change rule: when upstream main advances, TAS dispatch rebases provisioning work onto it; after landing docs/tooling changes run `python -m unittest tests/`.
- Follow-up: [ ] Fooocus, initial provisioning, record an Evidence line (repo-relative path + sha256) for the fork/publish relationship once a tracked file documents it, completion condition: Evidence line present and hash matches the tracked file.
