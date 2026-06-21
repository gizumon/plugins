# plugins リポジトリ

Claude Code プラグインをまとめたリポジトリ。各ディレクトリが1つのプラグインに対応する。

## リポジトリ構成

```
plugins/
├── CLAUDE.md                          # このファイル
├── .gitignore                         # 機密ファイル除外設定
├── .claude-plugin/marketplace.json    # マーケットプレイス定義
└── analytics-insight/                 # GA分析プラグイン
    ├── .claude-plugin/plugin.json     # プラグインマニフェスト
    ├── .mcp.json                      # MCPサーバー設定（プレースホルダー使用）
    ├── README.md                      # セットアップ手順
    ├── commands/                      # スラッシュコマンド定義
    ├── agents/                        # エージェント定義
    └── skills/                        # スキル定義
```

## セキュリティ注意事項

### コミット前に必ず確認すること

- **GCP プロジェクト ID** をハードコードしない（`YOUR_GCP_PROJECT_ID` プレースホルダーを使用）
- **サービスアカウントキー**・**OAuth クライアント JSON** をコミットしない
- **GA プロパティ ID** をコードに埋め込まない（ユーザーがローカル設定で管理）
- **`.env` ファイル**・**`*.local.*` ファイル**はコミットしない（`.gitignore` で除外済み）

### ユーザー固有の設定はローカルで管理

プラグインを使用する際、ユーザー固有の値は以下のファイルに保存する（すべて `.gitignore` で除外済み）:

| ファイル | 用途 |
|---|---|
| `.claude/analytics-insight.local.md` | GA プロパティ ID などの個人設定 |

### `.mcp.json` と環境変数

`.mcp.json` には `GOOGLE_PROJECT_ID` を書かない。
Claude Code は起動シェルの環境変数を MCP サーバーに引き継ぐため、
ユーザーが `~/.zshrc` に `export GOOGLE_PROJECT_ID=your-project-id` を設定すれば自動的に反映される。
機密性の高い値はファイルではなく環境変数で管理する。

## プラグイン追加ガイドライン

1. `plugins/<plugin-name>/` ディレクトリを作成
2. `.claude-plugin/plugin.json` にマニフェストを記述
3. 機密情報は一切コミットしない（プレースホルダーを使用）
4. ユーザー設定が必要な場合は `README.md` にセットアップ手順を記載

## 認証フロー（analytics-insight）

このプラグインは Google Application Default Credentials (ADC) を使用。
API キーやサービスアカウントキーは不要。詳細は `analytics-insight/README.md` を参照。
