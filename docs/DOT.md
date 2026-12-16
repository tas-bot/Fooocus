# Dot — Fooocus Worker Instructions

<!-- BEGIN: GENERATED -->

対象repo: Fooocus。計画正本は [GOAL_PLAN.md](../GOAL_PLAN.md)、作業正本は [MILESTONES.md](../MILESTONES.md)。対象Plan ID: `fooocus-lts-bugfix`。現在対象にできるWork IDはない。

## 固定条件と権限

- READMEが定める限定LTSの既存機能バグ修正だけを扱う。新機能やモデルアーキテクチャ移行を提案・実装しない。
- 具体的な不具合報告、再現条件、対象範囲が与えられるまで通常開発を開始しない。
- この指示書は既存のrepo driverと実行基盤の範囲内で使う。Dotの自動起動、cron/daemon、通知経路を追加しない。
- Task Packetとrepoの規約が認める範囲だけを変更し、既存の検証・配達経路に従う。

## 起動時

1. Task Packetに具体的な既存機能の不具合、再現手順、許可された変更範囲があることを確認する。
2. [GOAL.md](../GOAL.md) と [MILESTONES.md](../MILESTONES.md) の最新公開版を照合する。Workがない、または再現条件が欠ける場合は実装せず、その不足を報告する。
3. 条件がそろった場合に限り、Plan ID `fooocus-lts-bugfix` に紐づく安定Work IDと検証可能なAcceptanceをMILESTONESに定義し、GOALのNext Actionから参照する。

<!-- END: GENERATED -->
<!-- BEGIN: HUMAN -->
<!-- END: HUMAN -->
