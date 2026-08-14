# Nine Picks 実装提案書

| 項目 | 内容 |
| --- | --- |
| 文書バージョン | 0.2 |
| 作成日 | 2026-07-23 |
| 更新日 | 2026-08-10 |
| ステータス | ドラフト(提案) |
| 対象 | MVP(Phase 1) |
| 参照 | [要件定義書 v0.2](requirements.md) / [検討メモ](proposal-review.md) |

本書は、要件定義書 v0.2 を実現するための実装方式の提案である。v0.2 では、[検討メモ](proposal-review.md)の決定(D-1〜D-5)に基づき、システム構成を Cloudflare Developer Platform(PoC)へ更新した。v0.1 の PostgreSQL / Next.js 構成の検討経緯は Git 履歴を参照。

## 1. 全体方針

### 1.1 アーキテクチャ: Cloudflare Workers 上のモジュラーモノリス

単一の Worker アプリケーション(API + 静的アセット配信)を中心とし、MVP で使用する Cloudflare サービスを次の 5 つに限定する。

```text
[ブラウザ] ── HTTPS ──> [Cloudflare Access] ──> [Worker (Hono API + React SPA 配信)]
                          (社内 IdP で SSO)         │
                                                    ├──> [D1 (SQLite)]
                                                    ├──> [R2 (画像)]
                                                    └──< [Cron Triggers (毎分)]
```

- **使用する**: Workers、Access、D1、R2、Cron Triggers
- **MVP では使用しない**: Queues、Workflows、Vectorize、Workers AI、AI Gateway、Durable Objects

Queues / Workflows を使わないのは、マッチング・ランキングをオンデマンド SQL 計算(§5.1)とすることで「再計算パイプライン」自体が存在しないためである(要件 v0.2 の RESP-11 / NFR-PERF-04 はこの前提で書かれている)。Vectorize / Workers AI は要件の基本原則(意味的類似・AI 生成の不採用)により対象外。PoC としての各サービス評価はフェーズに割り当てる(§10)。

### 1.2 レンダリング方式

React SPA(Vite ビルド)を Worker の静的アセットとして配信し、データは同一 Worker 上の Hono API から取得する。認可判定はすべて API(サーバー)側で行い、SPA 側の表示制御は補助とする(NFR-SEC-02)。閲覧系画面の初期表示性能が問題になった場合のみ、主要画面の SSR 化(React Router の Workers 対応等)を検討する。

## 2. 技術スタック

| レイヤ | 技術 | 備考 |
| --- | --- | --- |
| ランタイム | Cloudflare Workers | wrangler で開発・デプロイ |
| API | Hono + TypeScript | Workers ネイティブ。ミドルウェアで認証・認可・レート制限 |
| フロントエンド | React + Vite + TypeScript | SPA。Tailwind CSS + Radix UI |
| DB | D1(SQLite) | Time Travel によるポイントインタイム復元 |
| ORM / マイグレーション | Drizzle ORM + drizzle-kit | D1 対応。マイグレーションは wrangler 経由で適用(NFR-OPS-04) |
| バリデーション | Zod | クライアント・サーバーでスキーマ共有 |
| DnD | dnd-kit(PointerSensor) | マウス・タッチのみ。移動ボタンを併設(NFR-UX-03) |
| 画像 | R2(+ 必要に応じて Images 変換) | 外部画像のキャッシュ保存。アップロード機能は持たない(TBD-05 決定) |
| 定期処理 | Cron Triggers | お題の自動受付終了ほか(§6) |
| テスト | Vitest(workerd 環境)+ Playwright | E2E はタッチ/マウス双方の操作を検証(AC-15) |
| CI/CD | GitHub Actions + wrangler | lint / 型検査 / テスト / 依存脆弱性検査(NFR-SEC-10)/ デプロイ |

v0.1 で推奨した Next.js + PostgreSQL から変更した理由: (1) Cloudflare PoC の決定、(2) Workers 上では Hono + Vite SPA が最も足回りが軽い、(3) 要件 v0.2 でフルキーボード DnD が将来候補となり、Next.js を選ぶ決め手だった要素が消えたため。TypeScript 単一言語・スキーマ共有・dnd-kit という判断は維持している。

## 3. データベース設計(D1 / SQLite)

### 3.1 方針

- 要件定義書 v0.2 の 10.1 の MVP エンティティをテーブルにマップする。Phase 2 エンティティ(Reaction / Comment / Notification)は MVP ではテーブルを作らない。
- SQLite 方言に合わせ、ID は `text`(UUID 文字列)、日時は ISO 8601 の `text`、真偽値は `integer` とする。
- 分析用属性(年齢・性別・部署等)はカラム自体を作らない(10.2)。所属表示は `users.affiliation_label`(表示専用の自由テキスト)。
- 規模(公開回答 5 万件 ≒ 45 万 response_items)は D1 の 10GB 上限に対して十分余裕がある。

### 3.2 主要テーブル(抜粋)

```sql
CREATE TABLE users (
  id TEXT PRIMARY KEY,
  organization_id TEXT NOT NULL,
  idp_subject TEXT NOT NULL,
  display_name TEXT NOT NULL,
  email TEXT NOT NULL,
  image_url TEXT,
  affiliation_label TEXT,               -- 表示専用。マッチング・集計に使わない
  role TEXT NOT NULL DEFAULT 'member',  -- member / admin(2 ロール)
  status TEXT NOT NULL DEFAULT 'active',-- active / suspended
  matching_enabled INTEGER NOT NULL DEFAULT 1,  -- USER-05 オプトアウト
  UNIQUE (organization_id, idp_subject)
);

CREATE TABLE topics (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  category TEXT,
  catalog_kind TEXT NOT NULL,
  allow_free_entry INTEGER NOT NULL,
  status TEXT NOT NULL,                 -- draft / open / closed / archived(公開は手動)
  closes_at TEXT                        -- NULL = 終了日時なし。Cron で自動 close
);

CREATE TABLE catalog_items (
  id TEXT PRIMARY KEY,
  kind TEXT NOT NULL,
  title TEXT NOT NULL,
  normalized_title TEXT NOT NULL,       -- NFKC・小文字・カナ統一(検索・同名警告用)
  image_url TEXT,
  source TEXT NOT NULL,                 -- external / user_created
  external_source TEXT,
  external_id TEXT,
  metadata TEXT,                        -- JSON
  status TEXT NOT NULL DEFAULT 'active',-- active / hidden
  merged_into_id TEXT REFERENCES catalog_items(id),
  UNIQUE (external_source, external_id)
);

CREATE TABLE item_aliases (
  id TEXT PRIMARY KEY,
  catalog_item_id TEXT NOT NULL REFERENCES catalog_items(id),
  alias TEXT NOT NULL,
  normalized TEXT NOT NULL
);

CREATE TABLE responses (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id),
  topic_id TEXT NOT NULL REFERENCES topics(id),
  status TEXT NOT NULL,                 -- draft / published / unpublished
  hidden_reason TEXT,                   -- 管理者非表示(ADMIN-04, BR-12)
  published_at TEXT,
  revision INTEGER NOT NULL DEFAULT 0,  -- 条件付き UPDATE 用の版数
  UNIQUE (user_id, topic_id)            -- RESP-01 / BR-02
);

CREATE TABLE response_items (
  id TEXT PRIMARY KEY,
  response_id TEXT NOT NULL REFERENCES responses(id),
  catalog_item_id TEXT NOT NULL REFERENCES catalog_items(id),
  position INTEGER NOT NULL CHECK (position BETWEEN 1 AND 9),
  comment TEXT CHECK (length(comment) <= 300),
  UNIQUE (response_id, position),
  UNIQUE (response_id, catalog_item_id) -- RESP-04
);

CREATE TABLE audit_logs (                -- 追記専用。アプリからは INSERT のみ
  id TEXT PRIMARY KEY,
  actor_id TEXT NOT NULL,
  action TEXT NOT NULL,
  target_type TEXT NOT NULL,
  target_id TEXT NOT NULL,
  summary TEXT NOT NULL,
  created_at TEXT NOT NULL
);

CREATE INDEX idx_response_items_item ON response_items (catalog_item_id);
CREATE INDEX idx_responses_topic ON responses (topic_id, status);
CREATE INDEX idx_catalog_items_norm ON catalog_items (normalized_title);
CREATE INDEX idx_item_aliases_norm ON item_aliases (normalized);
```

### 3.3 原子性の設計(NFR-REL-04)

D1 にはインタラクティブトランザクションがないため、書き込みは次のパターンで原子性を担保する。

1. **単一 batch**: 読み取り→検証はリクエスト処理内で行い、書き込みは `db.batch([...])`(単一トランザクションで実行される)にまとめる。
2. **条件付き UPDATE**: 検証と書き込みの間の競合は `UPDATE responses SET revision = revision + 1, ... WHERE id = ? AND revision = ?` の更新件数チェックで検出し、0 件なら再試行またはエラーを返す。
3. **制約による最終防衛**: 9 件・重複なし(BR-01, RESP-04)は CHECK / UNIQUE 制約でも守る。

回答公開の例: (1) 下書きを読み取り 9 件・重複なし・受付中を検証 → (2) `batch` で `response_items` 差し替え + `responses` を条件付き UPDATE で published 化。

## 4. 認証・認可

### 4.1 認証: Cloudflare Access

- Access アプリケーションとして本システムを保護し、社内 IdP(TBD-02)を接続する。未認証アクセスは Access が IdP ログインへ誘導するため、アプリ側にログイン画面・セッション管理の実装は不要(AUTH-01/02)。
- Worker は全リクエストで `Cf-Access-Jwt-Assertion` を Access の公開鍵(チーム証明書)で検証し、subject / email を取得する。**JWT 検証はミドルウェアで必須とし、Access を経由しない直接アクセスを排除する**。
- 初回リクエスト時に `users` へ upsert(AUTH-03)。
- 利用停止(AUTH-04)は二重化する: (1) アプリ側 `status = 'suspended'` チェック(即時)、(2) Access ポリシー / IdP グループからの除外(運用手順として文書化)。

### 4.2 認可

- `can(user, action, resource)` 形式の単一モジュールに判定を集約し、Hono ミドルウェアで適用する。ロールは member / admin の 2 種(AUTH-05)。
- 下書き・非公開回答は所有者のみ読み取り可。管理者にも返さない(4.2 権限ルール)。
- 管理操作(利用停止、統合、非表示、権限変更)は監査ログ INSERT を同一 batch に含める(ADMIN-06)。

## 5. 主要機能の実装方式

### 5.1 マッチング: オンデマンド SQL 計算

事前計算テーブル・再計算ジョブを持たず、閲覧時に SQL で計算する(v0.1 から維持)。D1(SQLite)でもこの規模なら適切なインデックスで十分速い。

```sql
-- me と同じお題で公開回答を持つ、マッチング参加中の社員を共通数順に
SELECT r2.user_id,
       COUNT(*) AS common_count,
       json_group_array(ri2.catalog_item_id) AS common_item_ids
FROM response_items ri1
JOIN responses r1  ON r1.id = ri1.response_id
JOIN response_items ri2 ON ri2.catalog_item_id = ri1.catalog_item_id
JOIN responses r2  ON r2.id = ri2.response_id
JOIN users u2      ON u2.id = r2.user_id
WHERE r1.user_id = ?1 AND r1.topic_id = ?2 AND r1.status = 'published'
  AND r2.topic_id = ?2 AND r2.status = 'published' AND r2.hidden_reason IS NULL
  AND r2.user_id <> ?1
  AND u2.status = 'active'
  AND u2.matching_enabled = 1              -- USER-05 オプトアウト
GROUP BY r2.user_id
ORDER BY common_count DESC, MAX(r2.published_at) DESC, u2.display_name ASC;
```

- 呼び出し側で、自身が `matching_enabled = 0` の場合はマッチ画面自体を出さない(USER-05)。
- 主表示は `N / 9個が共通`(MATCH-09)。順位・レア度は MVP では使わない(Phase 2 判断: MATCH-11)。
- マッチングクエリはリポジトリ層の 1 モジュールに閉じ、将来の第 2 ソートキー追加や DB 移行の変更点を局所化する。

### 5.2 ランキング・運用集計

人気アイテム(RANK-01〜03)は `COUNT(DISTINCT r.user_id)` + `RANK()` のオンデマンド SQL。表示頻度が高い場合はお題 ID キーで 60 秒程度の Cache API キャッシュを挟み、キャッシュ生成時刻を「最終更新」(RANK-05)として表示する。運用集計(OPS-01/02)は管理画面での集計クエリのみ。

### 5.3 アイテム検索

- pg_trgm の代替として、**正規化カラム(NFKC・小文字・カナ統一)への LIKE 検索**を基本とする: `normalized_title LIKE '%' || ?1 || '%'`(item_aliases も UNION)。カタログ数千〜数万件規模ならフルスキャンでも NFR-PERF-03(p95 1 秒)を満たせる。
- ヒット品質・速度が不足した場合の拡張プランは、(a) SQLite FTS5、(b) n-gram 分解カラムの自作、の順で検討する。
- 同名警告(ITEM-04)は `normalized_title` の完全一致で判定。類似名候補(ITEM-11, Should)は LIKE 検索の結果流用で実装できる範囲に留める。

### 5.4 外部カタログ連携

`CatalogSource` インターフェース(検索・詳細取得)を定義し、MVP は「保存済みカタログ + 自由登録」のみで動く実装から始める(TBD-04)。外部 API(IGDB 等)はアダプタ追加で対応し、呼び出しは Worker 側のみ・タイムアウト 2〜3 秒・失敗時は保存済み結果へフォールバック(ITEM-08, NFR-REL-05)。API キーは Worker secrets で管理する。

### 5.5 アイテム統合

BR-07 の v0.2 変更(重複が生じる統合はエラー)により、統合は同期処理で完結する。

1. 統合先・統合元を検証し、**統合元を含む回答に統合先が既に含まれるものがないか**を事前クエリで確認。存在すれば対象回答 ID を添えてエラーを返し、実行しない(BR-07)。
2. 問題なければ単一 `batch` で: `response_items` の付け替え + `catalog_items.merged_into_id` 設定 + エイリアス移動 + 監査ログ INSERT。
3. マッチング・ランキングはオンデマンド計算のため、batch 完了 = 反映完了(NFR-PERF-05 は即時に満たされる)。

### 5.6 回答エディター

- エディター全体を 1 つのクライアントコンポーネントとし、9 スロット配列 + 検索候補を保持。
- **自動保存**(RESP-02): 変更をデバウンス(1〜2 秒)して API へ PATCH。1 件目の選択時に draft の Response を作成。保存 API は `revision` を受け取り、条件付き UPDATE の更新件数 0 なら 409 を返して再読込を促す(§3.3)。
- **配置変更**(RESP-05): dnd-kit の PointerSensor(マウス・タッチ)+ 各マスの「移動ボタン」。`prefers-reduced-motion` 時はアニメーション無効化(NFR-UX-06)。
- **公開**: サーバー側で 9 件・重複なし・受付中を検証し、`batch` で公開化(AC-04)。
- **プレビュー**(RESP-08): 閲覧用グリッドコンポーネントを再利用し、「閲覧時と同じ」を実装レベルで保証する。

### 5.7 比較画面

2 人の公開回答(同一お題)を取得し、共通アイテムを枠線 + アイコン + 「共通」ラベルで強調(MATCH-07, NFR-UX-04)。デスクトップは横並び、スマートフォンはタブ切替 + 共通アイテムリスト(AC-08)。双方のアイテムコメントを共通アイテムごとに並置する(MATCH-08)。

### 5.8 Phase 2 機能の受け口

リアクション・コメント・通知は MVP ではテーブルごと作らないが、次だけ先回りしておく。

- 回答詳細画面のレイアウトに Phase 2 のリアクション・コメント領域を想定した余白を確保する。
- 通知はポーリング方式(ヘッダーの未読件数を 30〜60 秒間隔で取得)を想定し、SSE / Durable Objects は使わない前提で API 設計する。
- Phase 2 実装時に Queues(通知の非同期化を題材)と Workflows(締切処理を題材)の PoC 評価を行う(§10)。

## 6. 定期処理(Cron Triggers)

毎分の Cron Trigger で次を実行する。すべて冪等な UPDATE として実装し、多重実行に耐える。

| 処理 | 内容 |
| --- | --- |
| お題自動終了 | `UPDATE topics SET status = 'closed' WHERE status = 'open' AND closes_at <= now`(TOPIC-04, AC-02) |
| 画像検証 | 新規登録アイテムの外部画像 URL を検証し、取得不能ならプレースホルダー確定(ITEM-07)。R2 へのキャッシュ保存もここで実施 |
| 日次エクスポート | 日次(時刻判定)で D1 エクスポートを R2 へ保存(NFR-REL-02) |

公開予約は将来候補のため、公開系の Cron 処理は持たない。

## 7. インフラ・デプロイ・運用

- **環境**: wrangler の environment で preview / production を分離。D1・R2 も環境ごとに用意する。
- **デプロイ**: GitHub Actions で lint / 型検査 / Vitest / Playwright / `npm audit` を通し、main マージで preview へ、タグで production へ `wrangler deploy`。D1 マイグレーションはデプロイ前ステップで適用(後方互換な変更のみ許可 / NFR-OPS-04)。
- **バックアップ・復旧**: D1 Time Travel(30 日間のポイントインタイム復元)+ 日次エクスポート(§6)。復元手順を文書化し、パイロット前に 1 回リハーサルする(NFR-OPS-03, NFR-REL-02/03)。
- **監視**: Workers Logs / Analytics でエラー率・応答時間を監視。リクエスト ID を構造化ログに付与し、コメント本文はログに出さない(NFR-OPS-01/02, NFR-SEC-09)。Cron 失敗はログベースのアラートで検知。

## 8. セキュリティ実装チェックリスト

| 要件 | 実装方式 |
| --- | --- |
| 認証境界 (NFR-SEC-02) | 全 API で Access JWT 検証を必須化。静的アセット以外に未認証経路を作らない |
| CSRF (NFR-SEC-04) | SameSite Cookie に依存せず、API は JSON + カスタムヘッダー必須 + Origin 検証 |
| XSS (NFR-SEC-04/05) | React の自動エスケープ。`dangerouslySetInnerHTML` を lint で禁止。コメントはプレーンテキストのみ |
| SQL インジェクション | Drizzle のパラメタライズドクエリ。生 SQL はマッチング・検索モジュールに限定しレビュー必須 |
| 画像 (NFR-SEC-02) | R2 は非公開バケットとし、Worker 経由(認証済み)で配信 |
| レート制限 (NFR-SEC-06) | 書き込み系 API にユーザー ID キーのレート制限ミドルウェア |
| 秘密情報 (NFR-SEC-07) | Worker secrets / Secrets Store。クライアントバンドルへの混入を CI で検査 |
| 監査 (NFR-SEC-08) | audit_logs は INSERT のみ。管理操作の batch に必ず含める |

## 9. テスト戦略

- **単体(Vitest, workerd 環境)**: マッチング計算(共通数・同点ソート・オプトアウト除外)、公開バリデーション(9 件・重複)、統合の重複拒否(BR-07)、正規化関数。AC-04/06/11/16 をここで固める。
- **E2E(Playwright)**: ログイン(Access はローカルではヘッダー注入でモック)→ 回答作成 → 公開 → 見つける → 比較の主要フロー。タッチエミュレーションとマウスの双方で配置変更を検証(AC-15)。非公開後の閲覧不可(AC-10)。
- **認可テスト**: 一般社員が管理 API を叩けない、他人の下書き・非公開回答が管理者にも見えない、利用停止社員の遮断(AC-01/13)。
- **分析制限(AC-14)**: 属性カラム・該当 API が存在しないことを設計で担保(§3.1)。

## 10. 実装フェーズと PoC 評価項目

### Phase 0: 基盤(〜1.5 週)

- wrangler プロジェクト、CI/CD、preview/production 環境
- Access 設定 + JWT 検証ミドルウェア、users upsert、2 ロール認可
- D1 スキーマ初版 + マイグレーション、監査ログ

### Phase 1a: コア体験(〜4 週)

- お題管理(作成・手動公開・自動終了)
- カタログ検索(正規化 LIKE)・自由登録・同名警告
- 回答エディター(自動保存・DnD + 移動ボタン・コメント・プレビュー・公開)
- お題詳細・回答詳細・プロフィール・ホーム

### Phase 1b: 発見・管理(〜3 週)

- マッチング(共通数)・オプトアウト・「見つける」・比較画面
- 人気アイテムランキング、運用集計
- 管理画面(アイテム統合・非表示・利用停止・監査ログ閲覧)
- **ここで要件 v0.2 の Must を満たし、パイロット開始(計 8〜9 週)**

### Phase 2: 交流(パイロット後)

- リアクション・コメント(フラット)・通報通知・Web 内通知(ポーリング)
- 順位・レア度の判断(MATCH-11, TOPIC-07)
- PoC 評価: Queues(通知非同期化を題材に遅延・retry・冪等・DLQ)、Workflows(締切処理を題材に多段処理・再実行)

### Phase 3: 高度化(採用判断が出た場合のみ)

- 外部カタログアダプタ(IGDB 等)、共有画像、限定的 AI 利用の再検討
- PoC 評価: Vectorize / Workers AI / AI Gateway(原則の範囲内の用途に限る)、Hyperdrive(D1 に制約が出た場合の PostgreSQL 比較)

### PoC 評価項目(MVP 期間中)

| 対象 | 評価内容 |
| --- | --- |
| Workers | API 応答、DX、デプロイ・ログ・ロールバック |
| Access | SSO UX、IdP 接続、利用停止反映の即時性、社員管理の運用負荷 |
| D1 | CRUD 性能、batch の原子性、migration 運用、Time Travel、LIKE 検索の品質と速度 |
| R2 / Images | 画像配信、キャッシュ、コスト |
| Cron Triggers | 精度、失敗検知 |

### 撤退プラン

D1 の制約(原子性パターンの複雑化、検索品質、集計性能)が実害になった場合の代替は PostgreSQL + Hyperdrive。スキーマは標準 SQL の範囲で維持し、DB アクセスをリポジトリ層に閉じることで移行コストを抑える。この比較自体も PoC の成果物とする。

## 11. 本提案の要点(まとめ)

1. **Cloudflare 5 サービス(Workers / Access / D1 / R2 / Cron)に限定した最小構成**。Queues・Workflows・AI 系は Phase 2 以降の評価対象とし、MVP を「実用的な社内サービス」として複雑化させない。
2. **Access が認証実装をほぼ不要にする**。アプリは JWT 検証 + 2 ロール認可 + 利用停止チェックのみ。
3. **マッチング・ランキングはオンデマンド SQL 計算を維持**。再計算パイプラインが存在しないため、Queues 不要・整合性問題なし・即時反映。
4. **D1 の制約には設計パターンで対応**: batch の原子性 + 条件付き UPDATE + 制約、正規化 LIKE 検索、Time Travel + 日次エクスポート。撤退プランは PostgreSQL + Hyperdrive。
5. **禁止事項は構造で担保**: 分析用属性カラムなし、総合スコアなし、AI 生成なし、監査ログ追記専用、非公開回答は管理者にも非公開。
6. Phase 0〜1b(約 8〜9 週)でパイロット到達を目標とする。
