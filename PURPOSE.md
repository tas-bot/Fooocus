# PURPOSE — Fooocus

Fooocus is offline, open-source image-generating software (Gradio UI on the
SDXL architecture) that minimizes manual tweaking: users focus on prompts and
images, not parameters. Upstream reference: [README.md](README.md).

## Current posture

Limited long-term support (LTS) with bug fixes only. Existing functionality is
treated as nearly free of programmatic issues; changes should focus
exclusively on fixing bugs that arise.

## Non-goals

- Migrating to or incorporating newer model architectures.
- New features or broad refactors beyond what a bug fix requires.

## Success condition

The existing unit tests (`tests/`) stay green, and user-visible bugs are fixed
with the smallest possible change that preserves launcher and UI behavior.
