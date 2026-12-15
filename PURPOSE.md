# Purpose

Fooocus is an offline, open-source, non-commercial image generating software
built on the Stable Diffusion XL architecture with a Gradio UI. Users only
focus on prompts and images; manual parameter tweaking is not needed.

## Current objective

Limited long-term support (LTS) with bug fixes only (see README.md
"Project Status"). The existing functionality is considered nearly free of
issues; future updates focus exclusively on bug fixes.

## Non-goals

- Migration to or incorporation of newer model architectures.
- New feature expansion beyond bug fixes.
- Commercial services or websites (Fooocus is 100% non-commercial, offline,
  open source).

## Success conditions

- Existing features keep working; reported bugs are fixed without
  regressions.
- The unit tests under `tests/` keep passing (`python -m unittest` per
  development.md).
