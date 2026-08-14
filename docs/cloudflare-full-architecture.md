# 社内プロフィール・カードプラットフォーム Cloudflare フル活用アーキテクチャ設計

| 項目 | 内容 |
| --- | --- |
| 文書バージョン | 0.2 |
| 作成日 | 2026-08-14 |
| 更新日 | 2026-08-15 |
| ステータス | **不採用（サービス評価カタログとして保存）** |
| 前提 | 2026-08 時点の Cloudflare Developer Platform をフル活用する |
| 参照 | [アーキテクチャ方針](architecture.md) / [統合検討メモ](platform-integration-review.md) / [要件定義書 v0.2](requirements.md) / [実装提案書 v0.2](implementation-proposal.md) |

> **2026-08-15: 全体アーキテクチャとしては不採用。**
>
> 「フル活用」を前提に置いたことで目的と手段が転倒し、Phase 1（基本プロフィール＋管理者による手動カード発行）に 12 サービスを割り当てる構成になった。最も価値の薄い機能セットに最も多くのインフラを充てており、実用性の面でも PoC の評価解像度の面でも最適でない。詳細な評価は[アーキテクチャ方針 §1.2 および §7](architecture.md) を参照。
>
> 採用する構成は[アーキテクチャ方針](architecture.md)に定める。ただし本書の**個々のサービス評価は調査結果として有効**であり、次の 2 つの用途で参照する。
>
> 1. **検定モジュール（§6）はほぼそのまま採用する。** Workflows によるレビュー待ちを含むパイプライン、AI Search のチャンク引用による根拠紐づけ、AI Gateway の Access 統合によるコスト統制は、自前実装より明確に安く要件を素で満たす。
> 2. **それ以外のサービスは、導入トリガーに該当した時点での選択肢カタログとする。** トリガーは[アーキテクチャ方針 §7](architecture.md) に定義した。
>
> 以下、原文を記録として残す。§0 の D-2 再定義は撤回し、D-2（MVP は 5 サービスに限定）を維持する。

## 0. D-2 の再定義（撤回済み）

実装提案書 v0.2 の D-2 は「MVP は Workers / Access / D1 / R2 / Cron の 5 サービスに限定」だった。本設計はこれを次のように再定義する。

> PoC の目的を「最小構成での成立検証」から「Cloudflare Developer Platform のフル活用評価」へ変更する。ただし (1) プロダクト原則（社員個人の属性・嗜好・人物像を AI で推測しない）は維持し、(2) 各サービスは実際の機能要件を題材として持つフェーズで有効化する（評価のためだけにサービスを使わない、という v0.2 の思想はフェーズゲートとして残す）。

この再定義は撤回した。(2) のフェーズゲート自体は妥当だったが、本書の §10 では Phase 1 に Browser Run・Images・Analytics Engine・Queues・KV/Flagship を並べており、自らのゲートを満たしていない（§7 は「MVP ではクライアント側レンダリングでも成立する」と結論しながら Phase 1 で有効化している）。

## 1. 全体アーキテクチャ

```mermaid
flowchart TB
    subgraph edge["エッジ（Zero Trust）"]
        ACCESS["Cloudflare Access<br>社内IdP SSO"]
    end

    subgraph compute["コンピュート（Service Bindings で接続）"]
        GW["Gateway Worker<br>認証検証・ルーティング・SPA配信"]
        MY9["My9 Worker"]
        EXAM["検定 Worker"]
        CARD["カード Worker"]
        PROF["プロフィール Worker"]
    end

    subgraph async["非同期基盤"]
        Q["Queues<br>ドメインイベント＋DLQ"]
        WF["Workflows<br>検定生成パイプライン"]
        CRON["Cron Triggers"]
    end

    subgraph data["データ"]
        D1x4["D1 ×モジュール<br>リードレプリケーション"]
        R2["R2<br>資料・画像・エクスポート"]
        KV["KV / Flagship<br>設定・フィーチャーフラグ"]
        DO["Durable Objects<br>通知・未読件数"]
    end

    subgraph ai["AI（対象は資料コンテンツのみ）"]
        AIS["AI Search (AutoRAG)<br>資料インデックス・チャンク引用"]
        AIGW["Workers AI + AI Gateway<br>問題生成・検証（統合基盤）"]
    end

    subgraph media["メディア・分析"]
        BR["Browser Run<br>カード画像レンダリング"]
        IMG["Images<br>変換・配信"]
        AE["Analytics Engine<br>全社合算指標"]
        PIPE["Pipelines → R2 Data Catalog → R2 SQL<br>監査ログ・指標の長期分析"]
    end

    ACCESS --> GW
    GW --> MY9 & EXAM & CARD & PROF
    MY9 & EXAM -->|イベント発行| Q -->|購読| CARD -->|CardIssued| Q -->|購読| PROF
    EXAM --> WF --> AIS & AIGW
    CARD --> BR --> IMG
    compute --> D1x4
    EXAM & CARD --> R2
    PROF --> DO
```

## 2. サービス割り当て一覧

| Cloudflare サービス | 用途 | 有効化フェーズ |
| --- | --- | --- |
| Access（Zero Trust） | 社内 SSO・利用停止の即時遮断 | 1 |
| Workers ＋ Service Bindings | モジュール別 Worker（RPC 接続のモジュラー「マルチ」モノリス） | 1 |
| D1（モジュール別 DB ＋ Sessions API） | 各モジュールが所有するデータ。リードレプリケーションで閲覧系を高速化 | 1（レプリケーションは 4） |
| R2 | 検定資料・カード画像・日次エクスポート | 1 |
| KV ＋ Flagship | 設定値・フィーチャーフラグ（パイロット段階リリース） | 1 |
| Secrets Store / Terraform | 秘密情報・IaC | 1 |
| Workers Logs ＋ Log Explorer | 構造化ログ・ダッシュボード調査 | 1 |
| Queues | ドメインイベントバス（outbox → 配信、DLQ、リトライ） | 1 |
| Browser Run ＋ Images | カード画像の HTML→PNG レンダリングと変換配信 | 1 |
| Analytics Engine | 成功指標の全社合算カウンタ | 1 |
| Durable Objects | Web 内通知（WebSocket Hibernation・未読件数） | 2 |
| Workflows | 検定生成パイプライン（人手レビュー待ちを含む多段耐久処理） | 3 |
| AI Search（旧 AutoRAG） | 資料のインデックス・チャンク引用・根拠検索 | 3 |
| Workers AI ＋ AI Gateway（統合基盤） | 問題生成・検証 LLM 呼び出し。Access 連携でユーザー別利用上限・可視化 | 3 |
| Vectorize | AI Search の内部ストア（資料チャンクのみ） | 3 |
| Containers | PDF/Office 抽出など重量級処理のフォールバック | 3（必要時のみ） |
| Cron Triggers | 締切処理・日次エクスポート・資料改訂チェック | 1 |
| Pipelines ＋ R2 Data Catalog ＋ R2 SQL | 監査ログ・イベントの長期アーカイブと全社合算バッチ分析 | 4 |
| Hyperdrive | 撤退プラン（D1 → PostgreSQL 移行時） | 予備 |

**使わないもの**: Workers for Platforms / Dynamic Workers（マルチテナントなし）、Realtime・Stream（映像なし）、Sandbox SDK、Web3、Turnstile（Access 内のため CAPTCHA 不要）、Agent Memory（社員に紐づく AI 記憶はプロダクト原則違反）。

## 3. コンピュート設計: Service Bindings によるモジュール分割

v0.2 の「単一 Worker のモジュラーモノリス」を、**モジュールごとの Worker ＋ Service Bindings（WorkerEntrypoint RPC）**へ発展させる。

- Gateway Worker が Access JWT 検証・社員解決・ルーティングを一元化し、各モジュール Worker へ RPC で委譲する。認可判定は各モジュール内の `can()` に残す。
- Service Bindings の RPC はネットワークを経由しない（同一スレッド呼び出し）ため、モノリス相当のレイテンシのまま、**デプロイ・ロールバック・ログをモジュール単位に分離**できる。新構想 4.2 の「モジュール単位で独立サービスへ分離できる」を初日から物理的に満たす。
- モノレポ＋wrangler のマルチ Worker 構成（`wrangler deploy` をモジュールごとに実行、CI はパス差分でトリガー）。

## 4. データ設計

### 4.1 D1 をモジュールごとに分離

`platform-core`（社員・組織・監査）、`my9`、`exam`、`card`、`profile` の 5 データベース。

- **越境 JOIN が物理的に不可能**になり、「他モジュールのテーブルを直接更新しない」原則を DB レベルで強制できる。
- 社員参照はすべて共通基盤が発行する社員公開 ID（UUID）経由。表示名等は Gateway Worker の RPC で解決する。
- 閲覧系（プロフィール・ギャラリー）はリードレプリケーション（`read_replication: auto`）＋ Sessions API で一貫性を保ちつつスケールさせる。書き込み後の読み取りは commit token をセッションに引き回す。

### 4.2 ID 規約（code-design 準拠）

全テーブル共通:

```sql
id INTEGER PRIMARY KEY AUTOINCREMENT,   -- 内部 PK。FK は全て INT
public_id TEXT NOT NULL UNIQUE,          -- UUID v7。API・URL・イベントペイロードで使用
```

- イベントペイロードにも内部 PK を載せない（モジュール間は public_id で参照）。
- 作成 API のリクエストボディに PK・public_id を含めない。サーバー側で採番する。

### 4.3 原子性

v0.2 の設計（単一 `batch()` ＋条件付き UPDATE ＋ UNIQUE/CHECK 制約）をそのまま踏襲。モジュール間の整合はトランザクションではなく**イベント＋冪等性**で担保する（§5）。

## 5. イベント駆動設計: Queues

```text
[My9/検定 Worker]
  書き込み batch 内で outbox テーブルへ INSERT
       │  （Cron が毎分 outbox を掃き出し / 書き込み直後に即時 flush も試行）
       ▼
[Queues: domain-events]──配信保証・自動リトライ・DLQ
       ▼
[カード Worker consumer]
  UNIQUE(card_definition_id, user_id, source_event_id) で冪等発行
       ▼
[Queues: card-events] → [プロフィール Worker / 通知 DO]
```

- **outbox パターン**: D1 の batch にイベント記録を含め、「状態変更したのにイベントが出ない」を構造的に排除する。
- Queues の DLQ に落ちたイベントは Log Explorer でアラートし、再投入手順を運用文書化する。
- MVP 規模（社員 1,000 人）ではイベント量は僅少であり、Queues のコストはほぼゼロ。PoC 評価（遅延・リトライ・冪等・DLQ）の題材として最適。

## 6. 検定作成モジュール: Workflows ＋ AI Search ＋ AI Gateway

新構想の必須要件（根拠紐づけ・根拠不能問題の検出・資料改訂追従・AI 失敗の明示エラー）を、2026 年時点のマネージドサービスで最短実装する。

### 6.1 生成パイプライン（Workflows）

```text
step 1  資料登録        R2 へアップロード、資料バージョン記録
step 2  テキスト抽出     Workers AI toMarkdown（不足時のみ Containers で LibreOffice/OCR）
step 3  インデックス     AI Search が R2 を監視し自動チャンク・埋め込み（Vectorize）
step 4  構成提案         AI Gateway 経由で LLM: 検定名・級構成・出題範囲ドラフト
step 5  問題生成         級ごとに生成。各問題に AI Search のチャンク引用（file_id + チャンク）を必須添付
step 6  自己検証         別 LLM 呼び出し:「引用チャンクのみで正解が一意に導けるか」を判定。
                        不合格問題は「根拠不能」フラグ付きでレビューへ
step 7  レビュー待ち      waitForEvent で人手承認を待機（数日〜週単位でも耐久）
step 8  公開            ExamPublished イベント発行
```

- **Workflows が最適な理由**: 各 step が独立にリトライされ、LLM 呼び出しの失敗は step 単位のエラーとして可視化される（フォールバックで隠さない、の実装形）。人手レビュー待ちの長時間停止も hibernation で成立する。
- **AI Search のチャンク引用**は標準機能（検索結果に file_id・filename・チャンク本文・スコアが付く）であり、「すべての問題に根拠となる資料箇所を紐づける」要件を自前実装なしで満たせる。
- **資料改訂追従**: R2 の資料更新を AI Search が再インデックス。Cron で資料バージョンと検定の突き合わせを行い、`ExamVersionExpired` を発行して該当検定へ警告/失効を表示する。

### 6.2 AI ガバナンス（AI Gateway ＋ Access 統合）

2026-08 の Workers AI / AI Gateway 統合により、単一の binding・課金で複数プロバイダを扱える。

- 全 LLM 呼び出しを AI Gateway 経由に強制（直接の外部 API 呼び出しをコードレビューで禁止）。ログ・コスト・レイテンシを一元可視化。
- **Access 統合により、検定作成者ごとの利用上限（スペンドリミット）と利用者別の可視化**を設定できる。社内サービスとしての AI コスト統制がプラットフォーム側で完結する。
- モデル選択の二段構え:
  - **既定**: 外部フロンティアモデル（Claude 等）を AI Gateway 経由で利用（日本語の問題生成品質を優先）
  - **代替**: 社内資料の外部送信が不可と裁定された場合、Workers AI のオンプラットフォームモデルへ切替（データが Cloudflare 内で完結）。切替は AI Gateway のルーティング設定のみで、アプリコードは不変
- 生成失敗時は step エラーとして Workflow に記録し、部分結果で補完しない。

### 6.3 プロダクト原則との境界

AI Search / Vectorize / Workers AI の適用対象は**資料コンテンツのみ**とする。社員の回答・カード・プロフィールを埋め込み・推論の入力にしない。この境界を wrangler 設定レベルで担保する（AI バインディングを持つのは検定 Worker のみ）。

## 7. カード発行モジュール: Browser Run ＋ Images

- カードは HTML/CSS テンプレートとしてデザインし、**Browser Run**（軽量ブラウザ Kitesurf がベータ提供中。安定性重視なら Chromium レンダリング）で PNG 化して R2 へ保存する。カードデザインの追加が「HTML テンプレートの追加」になり、デザイナーが直接メンテできる。
- 配信は **Images** でサイズ変換（一覧用サムネイル / 詳細用 / 共有用 OG 画像）。R2 起点の変換でオリジンは 1 枚のみ保持。
- 画像生成は `CardIssued` の consumer で非同期実行。生成失敗はカード発行自体を妨げず、プレースホルダー表示＋リトライ（v0.2 の ITEM-07 と同じ思想）。
- 発行の冪等性は §5 の UNIQUE 制約。取消・失効は状態遷移＋ `CardRevoked` / `CardExpired` イベント。

## 8. プロフィール・通知: Durable Objects

- Web 内通知を **社員ごとの Durable Object**（WebSocket Hibernation）で実装する。未読件数はヘッダーの WebSocket でリアルタイム更新され、v0.2 で想定していたポーリングより簡素かつ低コスト（hibernation 中は課金されない）。
- DO は通知の「配信状態」（未読件数・接続管理）のみを持ち、通知本文は profile DB（D1）に置く。DO ストレージを一次データにしない。
- 検索は D1 FTS5（社員名・カード名・テーマ・相談可能領域）。**社員の意味的検索は行わない**（原則維持）。

## 9. 指標・分析: Analytics Engine ＋ Pipelines/R2 SQL

- 成功指標（プロフィール作成率・My9 公開率・受検率など）は **Analytics Engine** へ書き込む。書き込み時に社員 ID を含めず、イベント種別＋全社合算のみ（「個人の行動傾向分析をしない」を書き込み時点で担保）。
- 監査ログとドメインイベントのアーカイブは **Pipelines → R2（Data Catalog / Iceberg）**へ流し、保持期間の裁定（TBD-07）後の長期保存と、**R2 SQL** による全社合算のバッチ分析に使う。D1 を分析クエリで汚さない。

## 10. 段階導入計画

| フェーズ | 機能 | 新規に有効化するサービス |
| --- | --- | --- |
| 1: プロフィール＋カード | 基本プロフィール、手動カード発行、掲載 | Access, Workers(Service Bindings), D1×n, R2, KV/Flagship, Queues(outbox), Browser Run, Images, Analytics Engine, Cron, Secrets Store, Log Explorer |
| 2: My9 | Nine Picks 実装の移植（お題・回答・マッチング） | Durable Objects（通知）, D1 FTS5 |
| 3: 検定 | 資料→AI 生成→レビュー→受検→自動カード発行 | Workflows, AI Search, Workers AI＋AI Gateway, Vectorize, （必要時 Containers） |
| 4: 発見・分析 | 検索強化、共通点表示、通知拡充 | D1 read replication, Pipelines, R2 Data Catalog, R2 SQL |

フェーズ 3 着手前に **AI 生成品質スパイク**（実在資料 2〜3 本で step 5–6 のみを試作し Go/No-Go 判断）を挟む。AI Search＋AI Gateway はマネージドのため、スパイク自体が 1〜2 週で構築できる。

## 11. コスト概算（社員 1,000 人・同時 100 人）

| 項目 | 目安（月額） |
| --- | --- |
| Workers Paid ＋ Queues/Workflows/DO/D1/R2/KV | $5〜20（この規模では大半が最低料金内） |
| Browser Run | 発行枚数依存。数千枚/月で数ドル |
| Images | 変換・配信量依存。数ドル |
| AI Search ＋ Vectorize | 資料数十〜数百本規模で数ドル |
| LLM（AI Gateway 経由の外部モデル） | 検定 1 本の生成＋検証で $1〜5 程度 × 作成数。**支配的コスト。Access 統合の上限設定で統制** |

インフラは月数十ドル、変動要因は LLM 利用量のみ、という構造になる。

## 12. リスクと撤退プラン

| リスク | 対応 |
| --- | --- |
| AI 生成品質が要件（根拠一意性）に届かない | フェーズ 3 前のスパイクで Go/No-Go。No-Go でもフェーズ 1・2 は独立に価値を持つ |
| 社内資料の外部 LLM 送信が不許可 | AI Gateway のルーティング変更のみで Workers AI（プラットフォーム内完結）へ切替 |
| Browser Run（Kitesurf）がベータ品質 | Chromium レンダリングへフォールバック。カード画像は非同期生成のため障害が発行を止めない |
| D1 の制約（分析・検索品質） | 分析は Pipelines/R2 SQL へ逃がす設計を最初から採用。CRUD 側で限界が出れば Hyperdrive ＋ PostgreSQL（v0.2 の撤退プランを維持） |
| サービス数増による運用複雑化 | Terraform で全リソースを IaC 化。フェーズゲート（§10）により「使っていないのに設定だけあるサービス」を作らない |
| ベンダーロックイン | ドメインロジックは Worker 非依存の TypeScript モジュールに分離。イベントスキーマ・SQL は標準的な形式を維持 |

## 13. v0.2 実装提案からの主な変更点まとめ

1. 単一 Worker → **Service Bindings によるモジュール別 Worker**（新構想のモジュール境界を物理化）
2. 単一 D1 → **モジュール別 D1**（データ所有権の物理分離）＋ ID 規約を「内部 INT PK ＋公開 UUID」へ統一
3. イベントは outbox ＋ **Queues**（v0.2 では不要だったが、カード発行ハブの導入で必須化）
4. 検定生成は **Workflows ＋ AI Search ＋ AI Gateway** のマネージド構成（自前 RAG を作らない）
5. 通知はポーリング想定 → **Durable Objects WebSocket Hibernation**
6. カード画像は **Browser Run ＋ Images**
7. 指標は **Analytics Engine**、長期分析は **Pipelines ＋ R2 SQL**（個人分析をしない書き込み設計）
