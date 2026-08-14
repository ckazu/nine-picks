# Kasane

社員が「知っていること」「できること」「好きなこと」をカードで見せる、社内向けプロフィールプラットフォームの構想です。

My9・検定作成・カード発行・プロフィールの4モジュールで構成し、次の一方向の連携を基本とします。

> My9 や検定で成果が生まれる → カードが発行される → 本人がプロフィールに配置する

**Nine Picks** は、9つのお題に答えて自分を表現する My9 モジュールの名称です。

## Documents

### プラットフォーム全体

- [アーキテクチャ方針](docs/architecture.md) — 構成の基準文書。段階計画、モジュール境界、採用しなかったサービスと導入トリガー
- [統合検討メモ](docs/platform-integration-review.md) — 4モジュール構想と既存要件の統合検討。裁定待ちの D-6〜D-9 を含む
- [サービス評価カタログ](docs/cloudflare-full-architecture.md) — Cloudflare フル活用設計（全体構成としては不採用。個々のサービス評価と検定モジュールの構成を参照用に保存）

### Nine Picks(My9 モジュール)

- [要件定義書](docs/requirements.md)
- [実装提案書](docs/implementation-proposal.md)
- [My9 提案・Cloudflare 構成 検討メモ](docs/proposal-review.md)

## Status

現時点では実装コードを含みません。

- **名称**: プラットフォームを Kasane、My9 モジュールを Nine Picks とする2階層構成で決定済み(TBD-09)。
- **構成**: 単一 Worker / 単一 D1 のモジュラーモノリス。Workers / Access / D1 / R2 / Cron Triggers の5サービスで開始し、検定モジュール(Phase 3)で Workflows / AI Search / AI Gateway を追加します。詳細は[アーキテクチャ方針](docs/architecture.md)。
- **段階計画**: フェーズ順序は折衷案C で決定済み(D-10)。Nine Picks(My9)を先行リリースしてパイロットへ到達し、その結果を見て Phase 2 以降の投資規模を判断します。
- **Nine Picks(My9)**: 要件定義書・実装提案書は v0.2。MVP スコープを確定。スキーマの ID 規約はアーキテクチャ方針 §4.2 への差し替えが必要です。
- **裁定待ち**: 公開範囲の粒度(D-6/D-7)、AI 利用の境界(D-8)、ロール(D-9)。裁定後に要件定義書を二層構成へ再編します。
