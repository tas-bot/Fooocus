# AGENTS.md — AI work entry point

Fooocus は LTS（バグ修正のみ）の SDXL 画像生成ソフトウェア。すべての作業は
PURPOSE.md の目的と docs/GOAL.md の現行目標に従う。

## ローカル正本

- 目的: [PURPOSE.md](PURPOSE.md)
- 計画・受入: [docs/GOAL.md](docs/GOAL.md)（ORDER.md 相当）・[docs/MILESTONES.md](docs/MILESTONES.md)（EVAL.md 相当）
- 継続作業手順: [docs/DOT.md](docs/DOT.md)（LOOP.md 相当）
- 検証: `python -m unittest`（[development.md](development.md) 準拠）

## 共通運用の仕組みへの接続

- 共通リポ運用標準: tas-repository-standard リポジトリのカタログ
  registry/standards.yaml（正本は共有source ~/tas-repository-standard）
- 共通標準の保守・適用スキル: repository-standard-maintenance
- コミットガード: COMMIT_GUARD.json + tools/commit_guard.py
  （commit-msg フック、必須エントリポイントと GOAL/MILESTONES を検査）

## 作業境界

- 履歴書き換え（rebase / force-push）禁止。
- 変更は tas-bot/Fooocus への非 draft PR で公開し、既存 TAS merge scope に渡す。
- モデルファイル・生成画像などの巨大成果物はコミットしない。
