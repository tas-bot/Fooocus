# Fooocus — 長期方針

計画確認日: 2026-12-16。基準: Fooocus @ ae05379cc97bc4361ec8b4ec90193dab21be763f。
文書の役割: PLAN.md=長期方針、MILESTONES.md=実行Work正本、GOAL.md=次アクション入口、DOT.md=専任ワーカー指示書。

## 目的と変更してはいけない条件

- 目的: Fooocusは画像生成ソフトウェアであり、readme.mdの宣言通り **LTS（bug fixes only）** 状態。本repoのTAS上の目的は、このLTS方針を維持しつつ現状の動作保証に必要な最小の検証・修正だけを進めること。
- 最終的な成果と判定範囲: main上の既存ユニットテストのbaseline確立と、bug fixのみに限定した変更運用。
- 保護制約・資源・権限: スキル dot-milestone-loop 適用 (OI-20261216-114)。repoの公開状態・ブランチ運用・LTS方針は変更しない。新機能開発・アーキテクチャ移行はしない。
- 他担当/外部システムとの責務境界: 上流 lllyasviel/Fooocus は読み取り専用の正本。公開はtas-bot fork経由のPRのみ。
- 事業参照: Task Packetに許可済み事業参照がないため `none`（理由: 付与されていない）。readme.mdの既存目的（LTS bug fixes only）から計画する。事業ID・事業本文は本repoへ複製しない。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|PLAN-FOOOCUS-001|none|none|none|none|repo全体（readme.md LTS方針、tests/）|MS-001 / WP-001（[MILESTONES.md](MILESTONES.md)）|

Plan IDはrepo内で一意。文言・commit・再試行で変更しない（OI-20261215-138からの継続利用）。
計画キー = repository ID + Plan ID（未提供の事業IDはキーに含めない）。
当該計画を再評価する条件: LTS方針の変更、上流の新展開、Task Packetによる事業参照の付与、受入完了または失敗、計画スコープ内の新証拠、リンク欠落・重複の検出。

## 全体構造と現在地

|実際の経路/責務|コード・契約|実装/受入/運転の状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|画像生成製品本体|modules/, ldm_patched/, webui.py, launch.py|実装済み・運転実績あり|readme.md @ ae05379（2026-12-16観測）|—|
|ユニットテスト|tests/test_utils.py, tests/test_extra_utils.py|実装済み・実行証拠なし|development.md @ ae05379|main上の合否baselineが未記録|
|テスト実行手順|development.md|文書化済み（`python -m unittest tests/`）|development.md @ ae05379|—|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|維持/変更/後回し/終了|理由・影響先|
|---|---|---|---|
|（初回作成。OI-20261215-138の同一Plan IDによる成果は着地失敗で本線に未反映）|ae05379時点でGOAL.md/MILESTONES.md/DOT.mdは不存在|維持（同一Plan ID・Work IDで再作成）|着地失敗の原因は実行基盤のImportErrorであり、内容の不採用ではない|

## 到達状態から逆算した段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|
|MS-001: baseline確立|mainのユニットテスト合否が確認済み|WP-001の実行結果記録|未実行|WP-001完了|
|次段階: LTS bug fix対応|bug報告への最小修正|特定済みの失敗テストまたはbug報告|MS-001のbaseline|bug fixの必要性が確定した時点で分割|

現在の実行波は [MILESTONES.md](MILESTONES.md) に約30分単位で定義する。
遠い段階の実装詳細は、入力・必要性が確定した時に分割する。
