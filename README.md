# Kasane

社員が「知っていること」「できること」「好きなこと」をカードで見せる、社内向けプロフィールプラットフォームの構想です。

My9・検定作成・カード発行・プロフィールの4モジュールで構成し、次の一方向の連携を基本とします。

> My9 や検定で成果が生まれる → カードが発行される → 本人がプロフィールに配置する

**Nine Picks** は、9つのお題に答えて自分を表現する My9 モジュールの名称です。

## Documents

### プラットフォーム全体

- [統合検討メモ](docs/platform-integration-review.md) — 4モジュール構想と既存要件の統合検討。裁定待ちの D-6〜D-10 を含む
- [Cloudflare フル活用アーキテクチャ設計](docs/cloudflare-full-architecture.md) — フル活用を前提とした設計提案

### Nine Picks(My9 モジュール)

- [要件定義書](docs/requirements.md)
- [実装提案書](docs/implementation-proposal.md)
- [My9 提案・Cloudflare 構成 検討メモ](docs/proposal-review.md)

## Status

現時点では実装コードを含みません。

- **名称**: プラットフォームを Kasane、My9 モジュールを Nine Picks とする2階層構成で決定済み(TBD-09)。
- **Nine Picks(My9)**: 要件定義書・実装提案書は v0.2。MVP スコープと最小構成(Workers / Access / D1 / R2 / Cron Triggers)を確定。
- **プラットフォーム全体**: 統合方針は未確定。フェーズ順序(D-10)、公開範囲の粒度(D-6/D-7)、AI 利用の境界(D-8)、ロール(D-9)が裁定待ち。裁定後に要件定義書を再編します。
