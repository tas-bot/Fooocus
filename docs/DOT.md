# DOT — Fooocus worker instructions

作業ワーカー向け指示書。目的は [PURPOSE.md](../PURPOSE.md)、現行目標は
[GOAL.md](GOAL.md)、作業台帳は [MILESTONES.md](MILESTONES.md)、入口は
[AGENTS.md](../AGENTS.md)。

## スコープ

- LTS（バグ修正のみ）。新モデルアーキテクチャ・新機能の追加は目的外。
- docs 配下の運用標準ファイル（GOAL/MILESTONES/DOT/COMMIT_GUARD.json/
  tools/commit_guard.py）は TAS 共通標準の管理対象。変更は
  repository-standard-maintenance スキルの適用範囲。

## 利用可能なコマンド

- テスト: `python -m unittest tests/`（[development.md](../development.md) 準拠）
- 起動: `python launch.py`（モデルダウンロードを伴う。通常の検証には使わない）

## 検証手順

1. `git status` で意図した差分のみであることを確認する。
2. `python -m unittest tests/` を実行し exit 0 を確認する。
3. コミット時、commit guard（tools/commit_guard.py）が必須パスと
   GOAL/MILESTONES ペアを検査する。

## 安全境界

- モデルファイル・生成画像・outputs/ 等の巨大成果物はコミットしない。
- 実在顧客情報をリポジトリに格納しない。
- 履歴書き換え（rebase / force-push）は禁止。
- 変更は tas-bot/Fooocus への非 draft PR で公開し、既存 TAS merge scope に渡す
  （直接 merge しない）。

## ハンドオフ

- Work 完了時: docs/MILESTONES.md の該当 Work に証拠（コマンドと結果）を追記し、
  docs/GOAL.md の Next Action を次の Work へ更新する。
- 外部依存のみが残る場合は Active Goal: none とし、blocker と再開条件を
  MILESTONES.md に記録する。
