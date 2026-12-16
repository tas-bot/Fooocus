# Fooocus — LTS Plan

<!-- BEGIN: GENERATED -->

計画基準: `ae05379cc97bc4361ec8b4ec90193dab21be763f`。事業参照: none（Task Packetに許可済み事業IDなし）。

## 目的と固定条件

- 目的: Stable Diffusion XLを基盤とするFooocusを限定LTSとして維持し、確認できたバグを修正する。
- 根拠: `readme.md` の Project Status は “Limited Long-Term Support (LTS) with Bug Fixes Only” とし、新しいモデルアーキテクチャの導入予定はないとしている。
- 範囲: 既存機能の実在する不具合修正。新機能、モデル移行、一般的な保守・調査は含めない。
- 実行制約: この計画更新はDotを起動せず、実装を開始しない。既存のrepo設定・権限・公開状態を変更しない。

## 計画ノード

|Plan ID|事業参照|対象|成果|
|---|---|---|---|
|fooocus-lts-bugfix|none（事業参照なし）|Fooocus既存機能|再現可能なバグ報告が与えられた場合に限り、原因を修正し回帰受入を示す|

計画キー: `Fooocus + fooocus-lts-bugfix`。再評価条件: Task Packetで具体的な不具合・再現条件・許可範囲が示された場合、または所有者が目的/制約を変更した場合。

## 現状と次の段階

|段階|成果|必要な証拠|未達原因|進行条件|
|---|---|---|---|---|
|限定LTS|具体的な既存機能のバグ修正|再現条件、修正、対象回帰確認|このTask Packetに具体的なバグ報告がない|対象機能と再現可能な不具合が与えられる|

現時点でreadyな修正作業はない。新しい不具合を推測してbacklog化しない。GOALのNext Actionは `none` とし、MILESTONESにもready Workを作らない。

## 文書の接続

- 作業状態とNext Action: [GOAL.md](GOAL.md)
- Work一覧: [MILESTONES.md](MILESTONES.md)
- 将来の実行境界: [docs/DOT.md](docs/DOT.md)

<!-- END: GENERATED -->
<!-- BEGIN: HUMAN -->
<!-- END: HUMAN -->
