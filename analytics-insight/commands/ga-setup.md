---
description: analytics-insight プラグインの初期設定を対話的に行う。ADC認証確認・GAプロパティID取得・設定ファイル生成まで一括で実施する。
user-invokable: true
---

# analytics-insight セットアップ

## 手順

### Step 0: GOOGLE_PROJECT_ID 確認

シェル環境変数 `GOOGLE_PROJECT_ID` が設定されているか確認する:

```bash
echo $GOOGLE_PROJECT_ID
```

未設定の場合はユーザーに案内する:
```
~/.zshrc または ~/.bashrc に以下を追加して再読み込みしてください:
  export GOOGLE_PROJECT_ID=your-gcp-project-id
その後、Claude を再起動してください。
```

### Step 1: ADC 認証確認

Bash ツールで以下を実行して ADC の状態を確認する:

```bash
gcloud auth application-default print-access-token 2>&1 | head -c 5 && echo "...OK" || echo "FAIL"
```

**FAIL の場合**: ユーザーに以下を案内する:
```
gcloud auth application-default login \
  --scopes https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/cloud-platform
```

**OK でも analytics スコープが不足している可能性がある**。次の Step で実際に API を呼び出して確認する。

### Step 2: analytics-mcp 接続確認

`get_account_summaries` を呼び出してプロパティ一覧を取得する。

- 成功: trip-planner 関連のプロパティが表示される → プロパティIDをメモ
- `403 PERMISSION_DENIED`: analytics.readonly スコープが不足

  **スコープ不足の場合**: OAuth クライアント JSON が必要。以下をユーザーに案内する:

  1. [GCP コンソール](https://console.cloud.google.com/apis/credentials) でOAuth 2.0 クライアント ID（デスクトップアプリ）を作成
  2. JSON をダウンロード
  3. 以下を実行:
     ```bash
     gcloud auth application-default login \
       --scopes https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/cloud-platform \
       --client-id-file=/path/to/downloaded-client.json
     ```
  4. セットアップを再実行

### Step 3: 設定ファイル生成

接続が確認できたら、`.claude/analytics-insight.local.md` を以下の内容で作成する:

取得したプロパティIDを `ga_property_id` に設定する（`properties/` プレフィックスを含む形式で）。

```markdown
---
ga_property_id: properties/XXXXXXXXX
---
```

ファイルが既に存在する場合は内容を確認してから更新する。

### Step 4: 完了確認

設定ファイルを表示して内容を確認し、ユーザーに次のコマンドを案内する:

```
/analytics-insight:ga-overview      — サービス全体のサマリーレポート
/analytics-insight:ga-realtime      — リアルタイムダッシュボード
```
