# analytics-insight

Google Analytics MCP を使って trip-planner サービスのユーザー動向・SEO・機能エンゲージメントを分析する Claude Code プラグイン。

---

## 必要な認証情報

このプラグインは **Google Application Default Credentials (ADC)** を使用します。
API キーやサービスアカウントキーをファイルに配置する必要はありません。

### ADC に必要なスコープ

標準の `gcloud auth application-default login` では **`analytics.readonly` スコープが含まれない**ため、
以下のいずれかの方法で ADC を設定してください。

#### 方法A: OAuth クライアント JSON を使う（推奨）

1. [GCP コンソール > 認証情報](https://console.cloud.google.com/apis/credentials) で **OAuth 2.0 クライアント ID**（種類: デスクトップアプリ）を作成
2. JSON ファイルをダウンロード
3. 以下を実行:

```bash
gcloud auth application-default login \
  --scopes https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/cloud-platform \
  --client-id-file=/path/to/downloaded-client.json
```

#### 方法B: 既存の ADC に analytics スコープがある場合

```bash
# スコープ確認（analytics が含まれているか確認）
cat ~/.config/gcloud/application_default_credentials.json | python3 -c \
  "import sys,json; d=json.load(sys.stdin); print(d.get('scopes', 'N/A'))"
```

---

## セットアップ手順

### 1. 前提確認

```bash
# pipx がインストールされているか確認
pipx --version

# ADC が設定されているか確認
gcloud auth application-default print-access-token
```

### 2. GA APIs の有効化

ご自身の GCP プロジェクトで以下の API を有効化する:

- [Google Analytics Admin API](https://console.cloud.google.com/apis/library/analyticsadmin.googleapis.com)
- [Google Analytics Data API](https://console.cloud.google.com/apis/library/analyticsdata.googleapis.com)

### 3. プラグインのセットアップコマンドを実行

Claude を再起動後:

```
/analytics-insight:ga-setup
```

このコマンドが:
- ADC 接続を確認
- GA プロパティ一覧を取得
- `.claude/analytics-insight.local.md` を自動生成

---

## userConfig: `.claude/analytics-insight.local.md`

プロジェクトルートの `.claude/analytics-insight.local.md` にプラグイン設定を記述します。
`/analytics-insight:ga-setup` が自動生成しますが、手動で作成することも可能です。

```markdown
---
ga_property_id: properties/XXXXXXXXX
---
```

| フィールド | 説明 | 必須 |
|---|---|---|
| `ga_property_id` | GA4 プロパティID（`properties/` プレフィックス付き） | 任意（未設定時は自動取得） |

> **注意**: このファイルは `.gitignore` に追加してください:
> ```
> .claude/*.local.md
> ```

---

## コマンド一覧

| コマンド | 説明 |
|---|---|
| `/analytics-insight:ga-setup` | 初期設定（ADC確認・プロパティID取得・設定ファイル生成） |
| `/analytics-insight:ga-overview [30d]` | 週次/月次サマリーレポート（DAU・セッション・流入チャネル・前期比） |
| `/analytics-insight:ga-users [30d]` | ユーザー獲得・属性・行動分析（地域・デバイス・新規/リピーター） |
| `/analytics-insight:ga-engagement [30d]` | 機能エンゲージメント分析（イベント別利用率・人気ページ・ファネル） |
| `/analytics-insight:ga-seo [30d]` | SEOトラフィック分析（オーガニック流入・ランディングページ・前期比） |
| `/analytics-insight:ga-realtime` | リアルタイムダッシュボード（現在のアクティブユーザー・閲覧ページ） |

### 引数について

期間引数は `Ndaysago〜today` 形式に変換されます:
- `7d` → 直近7日
- `30d` → 直近30日（デフォルト）
- `90d` → 直近90日

---

## MCP サーバー構成

`.mcp.json` で `analytics-mcp` を定義しています。
認証は ADC 自動検出（`~/.config/gcloud/application_default_credentials.json`）を使用するため、
`GOOGLE_APPLICATION_CREDENTIALS` の明示的な設定は不要です。

`analytics-mcp` が GCP プロジェクトを特定するには、シェル環境変数 `GOOGLE_PROJECT_ID` が必要です。
`.zshrc` / `.bashrc` に追加してください:

```bash
export GOOGLE_PROJECT_ID=your-gcp-project-id
```

> **注意**: プロジェクト ID をファイルにハードコードしないでください。環境変数で管理することで、コミット履歴への機密情報の混入を防げます。

---

## トラブルシューティング

| エラー | 原因 | 対処 |
|---|---|---|
| `403 PERMISSION_DENIED` | ADC に `analytics.readonly` スコープなし | 方法Aの手順で再認証 |
| `404 NOT_FOUND` | プロパティIDが誤り | `/analytics-insight:ga-setup` を再実行 |
| `analytics-mcp が見つからない` | pipx 未インストール | `brew install pipx && pipx ensurepath` |
| コマンドが表示されない | Claude 再起動が必要 | Claude Code を再起動 |

---

## プラグイン構成

```
analytics-insight/
├── .claude-plugin/plugin.json       # マニフェスト
├── .mcp.json                        # analytics-mcp 設定
├── commands/
│   ├── ga-setup.md                  # /analytics-insight:ga-setup
│   ├── ga-overview.md               # /analytics-insight:ga-overview
│   ├── ga-users.md                  # /analytics-insight:ga-users
│   ├── ga-engagement.md             # /analytics-insight:ga-engagement
│   ├── ga-seo.md                    # /analytics-insight:ga-seo
│   └── ga-realtime.md               # /analytics-insight:ga-realtime
├── agents/
│   ├── ga-analyst.md                # データ取得専門
│   └── ga-reporter.md               # インサイト生成専門
└── skills/
    ├── ga-core/SKILL.md             # MCPツール・クエリパターン
    └── ga-trip-planner/SKILL.md     # サービス固有KPI・イベント定義
```
