# Fooocus — マイルストーンと小作業

計画基準: 2026-12-16 / ae05379cc97bc4361ec8b4ec90193dab21be763f。
長期方針: [PLAN.md](PLAN.md)。専任ワーカー: [DOT.md](DOT.md)。テスト手順の正本: development.md。
状態はこの基準時点の観測であり、実行時にmain/PR/runから再確認する。

## 構造と実行する範囲

FooocusはLTS（bug fixes only）。今回の実行波は検証baselineの確立のみで、実装変更を含まない。

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|PLAN-FOOOCUS-001|[PLAN.md](PLAN.md) LTS維持のbaseline確立|WP-001|

Workカードの `Plan Ref` はこの表のPlan IDを一つだけ指す。

## マイルストーン

|ID|利用者が得る能力・成果|対象WP|完了ゲート|標準作業枠|
|---|---|---|---|---|
|MS-001|main上のユニットテスト合否が記録済みの状態|WP-001|WP-001のAcceptance充足|約30分|

依存: なし（WP-001単独）。独立して進められる作業: なし（単一WP）。

## 作業カード

### WP-001
Status: ready
Task: development.md の手順 `python -m unittest tests/` を main 上で実行し、tests/test_utils.py・tests/test_extra_utils.py の全テスト合否と exit code を報告する。テスト・実装ファイルは変更しない。
Acceptance: 実行コマンド・exit code・全テストの合否一覧（失敗時は最小の失敗理由）が報告され、作業後の `git status` で tests/ と実装に差分がないこと。

## 補足・完了と再計画

- WP-001 の `Plan Ref`: PLAN-FOOOCUS-001（「Plan ID と Work ID」表・[PLAN.md](PLAN.md) の計画ノード参照）。
- WP-001は検証専用。実行環境に依存する失敗は環境差異として記録し、修正はLTS bug fixの別Workとする。
- runtime進捗とraw証拠は実行報告にのみ残し、本ファイルへ日誌として追記しない。
- 実行時刻・commit/hash・run等は実行元から取得し、欠測を推測で埋めない。
