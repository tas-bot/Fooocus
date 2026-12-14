# Milestones — Fooocus

- 目的地と非目標: [PURPOSE.md](../PURPOSE.md)（LTS・バグ修正のみ）
- 現行ゴール: [GOAL.md](GOAL.md)
- 作業者用手順: [DOT.md](DOT.md)

## Plan and Work IDs

| Plan ID | Plan node | Work IDs |
|---|---|---|
| FOOOCUS-LTS-001 | Fooocus LTS: keep the existing unit suite green and fix bugs minimally | WP-001 |

## Ready Work

### Work WP-001
Status: ready
Task: 既存ユニットテストのベースライン手順を確定する。numpy・pillow・opencv-python-headless を導入した環境でクリーンなargvから `unittest.defaultTestLoader.discover('tests')` を実行する手順を development.md の記載と突き合わせ、正しい実行方法を development.md に反映する。
Acceptance: 同一公開commitで tests/ の3テスト（test_utils 2件・test_extra_utils 1件）が全て ok で完走し、使用した実行コマンドと結果が本ファイルの Evidence に記録される。development.md の実行手順がその結果と一致する。

## Evidence

- WP-001 baseline observation (2026-12-15, revision `ae05379cc97bc4361ec8b4ec90193dab21be763f`): `uv run --no-project --python 3.11 --with numpy --with pillow --with opencv-python-headless python -c "import unittest; r=unittest.TextTestRunner(verbosity=2).run(unittest.defaultTestLoader.discover('tests')); raise SystemExit(0 if r.wasSuccessful() else 1)"` → Ran 3 tests, OK。
- 同revisionで `python -m unittest discover -s tests -v` は `args_manager` の import 時CLI解析 (`parse_args()`) がrunner引数を拒否して失敗する（ModuleNotFoundError/argparse衝突の観測済み）。`python -m unittest tests` は0件で完走し検証にならない。

## 停止時評価

- 外部依存の待機なし。WP-001 は上記観測で着手可能。
