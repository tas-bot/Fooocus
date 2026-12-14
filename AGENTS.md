# AGENTS — Fooocus

Entry point for AI workers on this checkout of Fooocus.

## Planning and Evaluation

At the start of work, when accepting a result, and before advancing, consult
[docs/GOAL.md](docs/GOAL.md), [docs/MILESTONES.md](docs/MILESTONES.md), and
[docs/DOT.md](docs/DOT.md), and check the applicable criteria against the
actual change and its test evidence. Fooocus has no ORDER.md / EVAL.md /
LOOP.md: the plan and acceptance sources are the canonical GOAL/MILESTONES
pair in `docs/`.

## Engineering Style

- This repository is in LTS with bug fixes only. Make the smallest change that
  fixes the reported bug; do not add features or migrate model architectures.
- Match the existing style of the file you edit. Keep changes direct and
  hand-written for this repository.
- Preserve public behavior, launcher entry points (`launch.py`,
  `entry_with_update.py`) and the Gradio UI contract unless the fix requires
  otherwise.
- Do not add new dependencies or alter the pins in
  `requirements_versions.txt` unless the bug cannot be fixed otherwise.

## Verification

The unit suite in `tests/` needs numpy, pillow and opencv, and must run with a
clean argv (import-time CLI parsing in `args_manager` rejects runner flags).
Use the exact command in [docs/DOT.md](docs/DOT.md). Do not run `launch.py`
(model download) during ordinary patrol work.

## Publication

Publish changes as a non-draft PR from a dedicated work branch and hand it to
the existing TAS merge scope. Never force-push. A local commit on an
unpublished default branch is not completion.

- 共通運用の仕組みへの接続: 共通の配置・形式・profile・skill呼出契約は tas-repository-standard（`registry/standards.yaml`）が所有し、標準の維持と適用は `repository-standard-maintenance` skill に従う。本ファイルはその接続点であり、共通ルールは複製しない。接続は `tools/check_agents_wiring.py` で検証する。
