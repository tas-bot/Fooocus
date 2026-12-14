# DOT — Fooocus worker instructions

[PURPOSE.md](../PURPOSE.md)（LTS・バグ修正のみ）・[AGENTS.md](../AGENTS.md)・
[development.md](../development.md) から導出した現行作業者用手順。対象Workは
[GOAL.md](GOAL.md) の `## Next Action` 参照。

## 作業者の入口

1. [GOAL.md](GOAL.md) の `## Next Action` が指す Work を読む。
2. [MILESTONES.md](MILESTONES.md) の該当 `### Work <id>` の Task と Acceptance を確認する。
3. 最小diffで実装し、Acceptance を同一commitで検証して証拠を MILESTONES.md の Evidence に追記する。

## 利用可能なコマンド

- ユニットテスト（numpy・pillow・opencv が必要）。`python -m unittest discover` は
  `args_manager` の import 時CLI解析と衝突するため、クリーンなargvで実行する:

  ```bash
  python -c "import unittest; r=unittest.TextTestRunner(verbosity=2).run(unittest.defaultTestLoader.discover('tests')); raise SystemExit(0 if r.wasSuccessful() else 1)"
  ```

- 依存の最小導入例:
  `uv run --no-project --python 3.11 --with numpy --with pillow --with opencv-python-headless python ...`
  （フル環境は `requirements_versions.txt` 参照）
- `launch.py` の起動はモデルダウンロードを伴うため通常の巡回では実行しない。

## 安全境界

- 新モデル対応・機能追加・大規模リファクタは非目標（PURPOSE.md）。
- 履歴書き換え（rebase / force-push）禁止。専用work branchから非draft PRを作り、
  既存TAS merge scope に渡す。local commit単体を完了扱いにしない。
- `requirements_versions.txt` のpin変更・新規依存追加はバグ修正に不可欠な場合のみ。
- 実在顧客情報をリポジトリに格納しない。

## 受け渡し

- 変更は対象Workに対する最小diffとし、検証コマンドと結果を報告に含める。
- Work完了時は MILESTONES.md の該当Workに証拠を記録し、GOAL.md の
  `## Next Action` を次の作業へ更新する。
