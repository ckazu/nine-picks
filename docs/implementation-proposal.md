# Nine Picks 実装提案書

| 項目 | 内容 |
| --- | --- |
| 文書バージョン | 0.1 |
| 作成日 | 2026-07-23 |
| ステータス | ドラフト(提案) |
| 対象 | MVP |
| 参照 | [要件定義書 v0.1](requirements.md) |

本書は、要件定義書 v0.1 を実現するための実装方式の提案である。技術スタックの選択肢と推奨案、データ設計、主要機能ごとの実装方針、フェーズ分割を示す。

## 1. 全体方針

### 1.1 アーキテクチャ: モジュラーモノリス

マイクロサービスではなく、単一アプリケーション(モジュラーモノリス)を推奨する。

理由:

- 想定規模が社員 1,000 人以下・同時 100 人以下(NFR-PERF-01)であり、分散構成が必要な負荷ではない。
- 回答公開・アイテム統合・コメント投稿はトランザクション整合性が必須(NFR-REL-04)であり、単一 DB のトランザクションで実現するのが最も確実。
- 運用体制が未確定(TBD-06)の段階では、デプロイ・監視対象は 1 つに絞るべき。

構成要素は次の 3 つに限定する。

```text
[ブラウザ] ── HTTPS ──> [Web アプリケーション (1 プロセス種別)]
                              │
                              ├──> [PostgreSQL]
                              ├──> [オブジェクトストレージ (画像)]
                              └──> [バックグラウンドジョブワーカー] ──> [PostgreSQL]
```

- 検索エンジン(Elasticsearch 等)、キャッシュサーバー(Redis 等)、メッセージブローカーは MVP では導入しない。検索は PostgreSQL の機能で賄い(後述 5.3)、ジョブキューも PostgreSQL ベースのものを使う。可動部品を減らすことが 99.5% 稼働率(NFR-REL-01)への最短経路である。

### 1.2 レンダリング方式

サーバーサイドレンダリング(SSR)を基本とし、回答エディターと比較画面のみリッチなクライアント側インタラクションを持たせる。SPA 全面採用はしない。閲覧系画面(ホーム、お題詳細、プロフィール等)は SSR の方が初期表示が速く、認可判定もサーバーで完結しやすい(NFR-SEC-02)。

## 2. 技術スタック候補

### 2.1 候補比較

| 観点 | 案A: Ruby on Rails + Hotwire | 案B: Next.js (TypeScript) フルスタック | 案C: Go API + React SPA |
| --- | --- | --- | --- |
| 言語数 | 1 (Ruby + 少量 JS) | 1 (TypeScript) | 2 (Go + TypeScript) |
| CRUD 管理画面の開発速度 | ◎ 最速 | ○ | △ API/画面を二重に書く |
| 9 マスエディターの DnD・キーボード操作 | ○ SortableJS + Stimulus | ◎ dnd-kit (キーボードセンサー内蔵) | ◎ 同左 |
| OIDC 認証 | ◎ omniauth_openid_connect | ◎ Auth.js (OIDC 汎用プロバイダ) | ○ 自前実装寄り |
| ジョブキュー | ◎ Solid Queue (DB ベース、標準) | ○ pg-boss / Graphile Worker | ○ River 等 |
| 型安全性 | △ (Sorbet 等は任意) | ◎ | ◎ |
| デプロイ単位 | 1 コンテナ | 1 コンテナ | 2 コンテナ |

### 2.2 推奨: 案B (Next.js フルスタック TypeScript)

推奨理由:

1. **本システムで最も複雑な UI は回答エディター**(9 マス、DnD、キーボードによる配置変更、下書き自動保存、プレビュー)である。AC-15 は「マウスなしで選択・配置変更・コメント・公開を完了できる」ことを受入条件としており、キーボード操作対応の DnD を最初から備える dnd-kit(React)を使えるメリットが大きい。
2. フロントからバックエンドまで単一言語・単一リポジトリ・単一デプロイで完結し、バリデーションスキーマ(Zod)を画面とAPIで共有できる。
3. App Router の Server Components / Server Actions により、閲覧系画面は SSR、エディターのみクライアントコンポーネントという 1.2 の方針を自然に実装できる。

具体構成:

| レイヤ | 技術 |
| --- | --- |
| フレームワーク | Next.js (App Router) + TypeScript |
| DB | PostgreSQL 16+ |
| ORM / マイグレーション | Prisma または Drizzle(マイグレーションはロールバック手順込みで管理 / NFR-OPS-04) |
| 認証 | Auth.js + OIDC 汎用プロバイダ(IdP 未決定 = TBD-02 のため、特定 IdP に依存しない設定型にする) |
| バリデーション | Zod(クライアント・サーバー共有) |
| DnD | dnd-kit(PointerSensor + KeyboardSensor) |
| ジョブキュー | pg-boss(PostgreSQL ベース。Redis 不要) |
| UI | Tailwind CSS + Radix UI(アクセシビリティ要件 NFR-UX-05 に有利) |
| テスト | Vitest(単体)+ Playwright(E2E、キーボード操作の受入テスト含む) |

チームが Ruby に習熟している場合は案 A(Rails 8 + Hotwire + Solid Queue)でも全要件を満たせる。決定要因は要件よりもチームのスキルセットであり、着手前に確定させる。以降の章はどの案でも共通に適用できる方式を述べ、必要な箇所のみ案 B 前提で補足する。

## 3. データベース設計

### 3.1 方針

- 要件定義書 10.1 の主要エンティティをほぼそのままテーブルにマップする。
- マッチング・ランキングは**正規化アイテム ID の完全一致**(MATCH-02, BR-05)だけで行うため、`response_items.catalog_item_id` に正しいインデックスがあれば SQL で完結する。専用の類似度計算基盤は不要。
- 分析用属性(年齢・性別・部署等)は**カラム自体を作らない**(10.2)。所属表示は `users.affiliation_label`(自由テキスト、表示専用)とし、検索・集計クエリから構造的に参照できないようにする。

### 3.2 主要テーブル定義(抜粋)

```sql
-- 社員
users (
  id uuid PK,
  organization_id uuid NOT NULL,
  idp_subject text NOT NULL,        -- IdP の sub。organization_id と複合一意
  display_name text NOT NULL,
  email text NOT NULL,
  image_url text,
  affiliation_label text,           -- 任意の所属「表示」。マッチング・集計には使わない
  role text NOT NULL DEFAULT 'member',  -- member / content_admin / system_admin
  status text NOT NULL DEFAULT 'active', -- active / suspended
  UNIQUE (organization_id, idp_subject)
)

-- お題
topics (
  id uuid PK,
  title text NOT NULL,
  description text,
  category text,
  catalog_kind text NOT NULL,       -- game / manga / movie / ...
  ranked boolean NOT NULL,          -- 順位あり/なし。初回公開回答後は変更禁止 (TOPIC-07)
  allow_free_entry boolean NOT NULL,
  status text NOT NULL,             -- draft / scheduled / open / closed / archived
  opens_at timestamptz,
  closes_at timestamptz             -- NULL = 終了日時未設定 (TOPIC-04)
)

-- 正規化アイテム
catalog_items (
  id uuid PK,
  kind text NOT NULL,
  title text NOT NULL,
  image_url text,
  source text NOT NULL,             -- external / user_created
  external_source text,             -- 提供元識別子
  external_id text,
  status text NOT NULL,             -- provisional / approved / hidden (ITEM-10)
  merged_into_id uuid REFERENCES catalog_items(id),  -- 統合先 (ITEM-06)
  UNIQUE (external_source, external_id)              -- ITEM-05
)

item_aliases (
  id uuid PK,
  catalog_item_id uuid NOT NULL,
  alias text NOT NULL,
  normalized text NOT NULL          -- NFKC 正規化 + 小文字化した検索キー
)

-- 回答
responses (
  id uuid PK,
  user_id uuid NOT NULL,
  topic_id uuid NOT NULL,
  status text NOT NULL,             -- draft / published / unpublished
  published_at timestamptz,
  current_revision int NOT NULL DEFAULT 0,  -- 楽観ロック兼版数 (RESP-13)
  UNIQUE (user_id, topic_id)                -- RESP-01 / BR-02
)

response_items (
  id uuid PK,
  response_id uuid NOT NULL,
  catalog_item_id uuid NOT NULL,
  position int NOT NULL CHECK (position BETWEEN 1 AND 9),
  comment text CHECK (char_length(comment) <= 300),
  spoiler boolean NOT NULL DEFAULT false,
  UNIQUE (response_id, position),
  UNIQUE (response_id, catalog_item_id)     -- RESP-04
)

-- 公開時スナップショット (RESP-12)
response_revisions (
  id uuid PK,
  response_id uuid NOT NULL,
  revision int NOT NULL,
  snapshot jsonb NOT NULL,          -- 公開時点の items 一式
  published_at timestamptz NOT NULL
)
```

Reaction / Comment / Notification / Report / AuditLog は 10.1 の属性どおりの素直なテーブルとする。特記事項のみ:

- `reactions` は `UNIQUE (user_id, response_item_id, kind)`(COMM-02)。
- `comments` は `parent_comment_id` を持つが、**親コメントは深さ 1 に制限**(COMM-05)。返信への返信はアプリ側で親コメント ID に付け替えて保存する。
- `notifications` は対象データを複製せず `target_type` + `target_id` の参照のみ保持し、表示時に対象を引いて閲覧可否を判定する(NOTIF-05, 10.3)。
- `audit_logs` は追記専用とし、アプリの DB ユーザーに UPDATE/DELETE 権限を与えない(NFR-SEC-08)。

### 3.3 「公開回答 9 件ちょうど」の担保

BR-01(公開は 9 件ちょうど、下書きは 0〜9 件)は DB 制約だけでは表現しにくいため、次の 2 段で守る。

1. アプリ層: 公開操作のトランザクション内で件数と重複を検証し、違反時は理由付きで拒否(AC-04)。
2. DB 層: `response_items` の position 範囲 CHECK と 2 つの UNIQUE 制約で「9 件以下・重複なし」を保証。

## 4. 認証・認可

### 4.1 認証

- Auth.js の汎用 OIDC プロバイダを使い、issuer / client_id / client_secret を環境変数化する。IdP が未決定(TBD-02)でも OIDC 準拠なら設定変更のみで接続できる。SAML しか使えない IdP だった場合に備え、認証層はライブラリ差し替え可能なモジュールとして分離しておく。
- 初回ログイン時に `(organization_id, idp_subject)` で upsert し、表示名・メール・画像を取り込む(AUTH-03)。
- セッションは HttpOnly / Secure / SameSite=Lax の Cookie(NFR-SEC-03)。セッションレコードを DB に持ち、**利用停止時は該当ユーザーのセッションを即時失効**させる(AUTH-04)。JWT のみのステートレスセッションは即時失効ができないため採用しない。

### 4.2 認可

- 全ての Server Action / Route Handler の入口で共通ミドルウェアにより「認証済み・在籍(active)・組織一致」を検証し、その上で各操作のロール判定を行う(AUTH-05, NFR-SEC-02)。
- 認可判定は `can(user, action, resource)` 形式の単一モジュールに集約し、画面側の表示制御にも同じ関数を使う。判定の真実はサーバー側のみ。
- 管理操作(権限変更、利用停止、統合、非表示)は監査ログ書き込みと同一トランザクションで行う(ADMIN-06)。

## 5. 主要機能の実装方式

### 5.1 マッチング: オンデマンド SQL 計算

事前計算テーブルを持たず、閲覧時に SQL で計算する方式を推奨する。

理由: 規模上限(公開回答 5 万件)では、適切なインデックスがあれば共通数計算は数十 ms で終わる。事前計算方式は「公開・編集・非公開・削除・統合のたびに再計算」(RESP-11)の整合性維持が最大の複雑性源になるが、オンデマンド計算なら**常に最新データを見るため再計算という概念自体が消え**、NFR-PERF-04(公開後 5 秒以内の反映)は自動的に満たされる。

共通数の基本クエリ:

```sql
-- me と同じお題で公開回答を持つ社員を共通数順に
SELECT r2.user_id,
       COUNT(*) AS common_count,
       ARRAY_AGG(ri2.catalog_item_id) AS common_item_ids
FROM response_items ri1
JOIN responses r1 ON r1.id = ri1.response_id
JOIN response_items ri2 ON ri2.catalog_item_id = ri1.catalog_item_id
JOIN responses r2 ON r2.id = ri2.response_id
JOIN users u2 ON u2.id = r2.user_id
WHERE r1.user_id = $me AND r1.topic_id = $topic AND r1.status = 'published'
  AND r2.topic_id = $topic AND r2.status = 'published'
  AND r2.user_id <> $me
  AND u2.status = 'active'                    -- MATCH-06
GROUP BY r2.user_id
ORDER BY common_count DESC, MAX(r2.published_at) DESC, MAX(u2.display_name) ASC;
```

- 順位ありのお題は、上記に `1 - abs(ri1.position - ri2.position) / 8.0` の平均を第 2 ソートキーとして加える(MATCH-04)。
- 「見つける」画面の全お題横断表示(MATCH-10)も同型のクエリで、`topic_id` の絞り込みを外し `COUNT(DISTINCT topic_id)` を併記する(BR-16 のお題ごと 1 件カウントは GROUP BY topic_id の内訳で満たす)。
- 必要インデックス: `response_items (catalog_item_id)`, `responses (topic_id, status)`, `responses (user_id, topic_id)`。
- 将来規模が拡大して遅くなった場合のみ、マテリアライズドビューまたは集計テーブルへの切替を検討する(切替可能なよう、マッチングクエリはリポジトリ層の 1 モジュールに閉じ込める)。

### 5.2 ランキング・運用集計

人気アイテム集計(RANK-01〜03)もオンデマンド SQL(`COUNT(DISTINCT r.user_id)` + `RANK()` ウィンドウ関数)で開始する。表示頻度が高くなった場合に備え、60 秒程度のアプリ内キャッシュ(お題 ID キー)を挟めるようにしておく。RANK-05 の「最終更新日時」はキャッシュ生成時刻を表示する。

### 5.3 アイテム検索: PostgreSQL pg_trgm

- `pg_trgm` 拡張 + GIN インデックスを `catalog_items.title` と `item_aliases.normalized` に張り、部分一致・軽度の表記揺れ検索を実現する(ITEM-01)。日本語は登録時に NFKC 正規化・小文字化・カタカナ統一した `normalized` カラムを検索対象にする。
- 検索候補 p95 1 秒(NFR-PERF-03)はこの規模の pg_trgm で十分達成できる。専用検索エンジンは導入しない。
- 検索前・検索結果への人気候補表示(ITEM-09)は、お題内の選択数上位を 5.2 と同じクエリで取得。
- 自由登録(ITEM-03/04)は、登録フォーム表示時に同名・類似名を trgm 類似度で引き当てて「既存候補」として提示し、それでも登録する場合のみ `status = 'provisional'` で作成する。

### 5.4 外部カタログ連携

- MVP のカタログ提供元は未決定(TBD-04)のため、`CatalogSource` インターフェース(検索・詳細取得)を定義し、提供元ごとのアダプタとして実装する。最初は「保存済みカタログのみ」アダプタで動く状態を作り、外部 API はアダプタ追加で対応する。
- 外部 API 呼び出しはサーバー側のみ(API キー非配布)、タイムアウト短め(2〜3 秒)+ 失敗時は保存済みカタログの結果のみ返す(ITEM-08, NFR-REL-05, AC-12)。検索結果として取り込んだアイテムは `catalog_items` に保存し、以後は外部 API 障害の影響を受けない。

### 5.5 アイテム統合

統合(ADMIN-02, ITEM-06, BR-06/07)は次の順序のトランザクション + 後続ジョブで実装する。

1. トランザクション内: `merged_into_id` を設定し、統合元のエイリアスを統合先へ移し、監査ログを記録。
2. ジョブ(pg-boss): 統合元を参照する `response_items.catalog_item_id` を統合先へ一括更新。**このとき同一回答内で重複が生じる場合は付け替えを保留し**、対象回答に「要修正フラグ」を立てて所有者への修正要求通知を作成する(BR-07。回答は非公開にしない)。要修正フラグが立った回答は再公開時に重複解消を必須とする。
3. マッチング・ランキングはオンデマンド計算(5.1/5.2)のため、付け替え完了 = 反映完了。NFR-PERF-05(5 分以内)はジョブ 1 回の実行で満たせる件数規模である。

### 5.6 回答エディター

MVP で最も作り込む画面。実装要点:

- **状態管理**: エディター全体を 1 つのクライアントコンポーネントとし、9 スロット配列 + 選択候補を保持。
- **自動保存**(RESP-02): 変更をデバウンス(1〜2 秒)して Server Action へ PATCH。1 件目の選択時に `status = 'draft'` の Response を作成。保存 API は毎回 `current_revision` を受け取り、サーバー側と不一致なら 409 を返して「別のタブで編集されています」と表示する(RESP-13)。
- **DnD**: dnd-kit の `PointerSensor`(マウス・タッチ)+ `KeyboardSensor`(Space で持ち上げ、矢印で移動)を併用。加えて各マスに「上下左右へ移動」ボタンを付け、NFR-UX-03 / AC-15 を確実に満たす。`prefers-reduced-motion` 時はアニメーションを無効化(NFR-UX-06)。
- **公開**: 公開操作はサーバー側で 9 件・重複なし・受付中を検証し、`response_revisions` にスナップショットを作成、`published_at` と版数を更新する(単一トランザクション)。
- **プレビュー**: 閲覧用グリッドコンポーネントをエディターから再利用し、「閲覧時と同じ」を実装レベルで保証する(RESP-08)。

### 5.7 比較画面

- 2 人の公開回答(同一お題)を取得し、共通アイテム集合を計算して双方のグリッドに強調表示。強調は色 + 枠線 + チェックアイコン + 「共通」ラベルの併用(MATCH-07, NFR-UX-04)。
- デスクトップは横並び、スマートフォンはタブ切替 + 共通アイテムリストの表示(AC-08)。
- 主表示は `N / 9個が共通`。順位近似度はソートにのみ使用し、パーセント表示しない(7.6)。

### 5.8 通知

- 通知はリアクション・コメント・返信のトランザクション内で `notifications` に INSERT(NOTIF-01)。
- 配信はポーリング方式: ヘッダーの未読件数バッジを 30〜60 秒間隔 + 画面遷移時に取得する。SSE / WebSocket は同時 100 人規模では過剰であり、MVP では導入しない(将来 Web Push を足す場合も通知テーブルが起点になるため作り直しは発生しない)。
- 表示時に対象(回答・コメント)の現在の閲覧可否を判定し、非表示・削除済みなら本文を出さない(NOTIF-05)。
- NOTIF-06(新規共通 3 件以上の通知)は Should であり、日次ジョブで前日比の共通数差分を計算して発行する方式を Phase 3 で検討する。

### 5.9 ネタバレコメント

- `spoiler = true` のコメントは、サーバーレンダリング時から本文を伏せたマークアップで出力し、閲覧者のクリックで開示する(BR-10)。開示状態は閲覧者のローカル状態のみとし、サーバーに保存しない。

## 6. バックグラウンドジョブ

pg-boss(PostgreSQL ベース)で以下を実行する。専用ワーカープロセスとして同一イメージから起動する。

| ジョブ | トリガー | 内容 |
| --- | --- | --- |
| お題状態遷移 | 毎分スケジュール | `scheduled → open`、`closes_at` 超過で `open → closed`(TOPIC-03/04) |
| アイテム統合反映 | 統合操作 | 5.5 の付け替え・要修正フラグ・通知 |
| 共通点ダイジェスト通知 | 日次(Phase 3) | NOTIF-06 |
| 画像取得・検証 | アイテム登録 | 外部画像の取得可否確認、失敗時プレースホルダー確定(ITEM-07) |

ジョブ失敗は監視対象とし(NFR-OPS-01)、リトライ上限超過で管理者向けログに記録する。

## 7. インフラ・デプロイ

- **構成**: 単一コンテナイメージ(Web + ワーカーを起動コマンドで切替)+ マネージド PostgreSQL + オブジェクトストレージ。社内基盤の制約(TBD 相当)が許すなら、Cloud Run + Cloud SQL / ECS Fargate + RDS / 社内 k8s のいずれでも同じイメージで動く形にする。
- **バックアップ**: マネージド DB の自動バックアップ(日次以上・7 日保持)+ 復元手順の文書化と定期リハーサル(NFR-REL-02, NFR-OPS-03)。
- **監視**: 構造化ログ(リクエスト ID 付与、コメント本文は記録しない / NFR-SEC-09, NFR-OPS-02)、エラー率・p95 応答時間・ジョブ失敗・外部 API 失敗のメトリクス化。
- **CI/CD**: GitHub Actions で lint / 型検査 / 単体テスト / E2E / 依存脆弱性スキャン(NFR-SEC-10)を実行し、main マージでステージングへ自動デプロイ。

## 8. セキュリティ実装チェックリスト

| 要件 | 実装方式 |
| --- | --- |
| CSRF (NFR-SEC-04) | Server Actions の Origin 検証 + SameSite Cookie |
| XSS (NFR-SEC-04/05) | React の自動エスケープに委ね、`dangerouslySetInnerHTML` を lint で禁止。コメントはプレーンテキストのみ(Markdown 不採用) |
| SQL インジェクション | ORM のパラメタライズドクエリのみ。生 SQL はマッチングモジュールに限定しレビュー必須 |
| オープンリダイレクト | ログイン後遷移先を相対パスのみ許可 |
| レート制限 (NFR-SEC-06) | ミドルウェアでユーザー ID キーのレート制限(ログイン・検索・投稿・通報) |
| 画像配信の認可 (NFR-SEC-02) | オブジェクトストレージは非公開とし、署名付き URL をサーバーで発行 |
| 秘密情報 (NFR-SEC-07) | 環境変数 + シークレットマネージャー。ログのマスキング設定 |

## 9. テスト戦略

- **単体テスト**: マッチング計算(共通数・順位近似度・同点ソート)、公開バリデーション(9 件・重複)、統合時の重複検出は網羅的にテストする。受入条件 AC-04/06/07 はここで固める。
- **E2E テスト(Playwright)**: 主要フロー(ログイン → 回答作成 → 公開 → 比較 → コメント → 通知)と、**キーボードのみでの回答完了**(AC-15)、非公開後の閲覧不可(AC-10)を自動化する。
- **認可テスト**: 「一般社員が管理 API を叩けない」「他人の下書きが見えない」「利用停止社員のセッションが失効する」を API レベルで網羅(AC-01/13/14)。
- 分析制限(AC-14)は「該当 API・画面が存在しないこと」のテストであり、属性カラム自体を作らない設計(3.1)で構造的に担保する。

## 10. 実装フェーズ

パイロット(要件 15.1: 30〜100 人、お題 2〜3 件)までを Phase 1〜2 で到達する計画とする。

### Phase 0: 基盤(〜2 週)

- リポジトリ・CI/CD・環境構築、DB スキーマ初版、OIDC ログイン、ロール判定、監査ログ基盤

### Phase 1: コア体験(〜6 週)

- お題管理(作成・状態遷移・予約公開)
- カタログ検索(pg_trgm)+ 自由登録 + 重複候補提示
- 回答エディター(下書き自動保存・DnD・キーボード操作・コメント・ネタバレ・プレビュー・公開)
- お題詳細・回答詳細・プロフィールの閲覧系
- **ここまでで「選ぶ」が完結し、社内デモ可能**

### Phase 2: 発見・会話(〜4 週)

- マッチング(順位なし → 順位あり)、「見つける」画面、比較画面
- リアクション・コメント・返信・通報
- Web 内通知(ポーリング)
- 人気アイテムランキング、運用集計
- **ここまでで受入条件の Must を満たし、パイロット開始可能**

### Phase 3: 運用強化(パイロット並行、〜3 週)

- アイテム統合と BR-07 の修正要求フロー
- 管理画面の充実(通報対応・非表示・利用停止・監査ログ閲覧)
- Should 要件(注目のお題、通知設定、公開履歴閲覧、共通点ダイジェスト通知)
- 性能計測とチューニング、復元リハーサル

### 着手前に解消すべき未決定事項(ブロッカーのみ)

| TBD | 影響 | 暫定案 |
| --- | --- | --- |
| TBD-02 (IdP) | 認証実装・利用停止同期 | OIDC 前提で汎用実装。同期は手動停止から開始 |
| TBD-03/04 (お題・カタログ) | カタログアダプタの初期実装対象 | 自由登録のみで開始可能な設計とし、外部連携は後付け |
| TBD-05 (カスタム画像) | ストレージ・アップロード実装 | MVP は外部画像 URL + プレースホルダーのみとし、アップロードは見送る提案 |

その他の TBD(保持期間・運用担当・名称等)は実装と並行して決定できる。

## 11. 本提案の要点(まとめ)

1. **モジュラーモノリス + PostgreSQL のみ**の最小構成。検索は pg_trgm、ジョブは pg-boss、通知はポーリングで賄い、可動部品を増やさない。
2. **マッチング・ランキングはオンデマンド SQL 計算**。再計算パイプラインを持たないことで RESP-11 / NFR-PERF-04/05 の整合性問題を構造的に消す。
3. **技術スタックは Next.js フルスタック TypeScript を推奨**。決め手は回答エディターのアクセシブルな DnD(AC-15)と単一言語構成。ただしチームが Ruby 主体なら Rails + Hotwire も全要件を満たせるため、チームスキルで最終決定する。
4. **禁止事項は構造で担保**: 分析用属性カラムを作らない、順位近似度をパーセント表示しない、通知に本文を複製しない、監査ログは追記専用。
5. Phase 1〜2(約 10〜12 週)でパイロット到達を目標とする。
