---
name: ga-trip-planner
description: >
  trip-planner サービス固有の Google Analytics コンテキスト。KPI定義・重要イベント名・分析観点。
  "trip-planner の分析", "旅行プランナーのデータ", "プラン作成率" などのフレーズで使用。
version: 1.0.0
---

# trip-planner GA 分析コンテキスト

## サービス概要

旅行プランを作成・共有できるWebアプリ（PWA）。
- スポット・ルート・タイムラインをビジュアルに管理
- Firebase Auth によるゲスト/ログインユーザー両対応
- モバイルファーストのPWA設計

## GAプロパティ

プロパティIDは `get_account_summaries` で "trip-planner" を含むプロパティを検索して特定する。
プロジェクトIDは `get_account_summaries` で確認するか、ユーザーのローカル設定を参照する。

## 重要KPI

| KPI | 説明 | 取得方法 |
|---|---|---|
| DAU/WAU/MAU | アクティブユーザー推移 | `activeUsers` × 期間変更 |
| プラン作成率 | `create_plan` イベント発火ユーザー数 / 全ユーザー | `eventName == create_plan` でフィルタ |
| スポット追加数/ユーザー | 旅行プランへの関与度 | `add_spot` イベント数 / activeUsers |
| プラン共有率 | `share_plan` イベント / `create_plan` イベント | 両イベントのカウント比較 |
| モバイル比率 | PWA利用状況 | `deviceCategory` ディメンション |
| オーガニック流入比率 | SEO効果 | `sessionDefaultChannelGroup == Organic Search` |

## 想定イベント名

実際のイベント名は `get_custom_dimensions_and_metrics` で確認すること。
以下は想定名（実装によって異なる場合あり）:

| イベント名 | 意味 |
|---|---|
| `create_plan` | 旅行プラン新規作成 |
| `add_spot` | スポット追加 |
| `delete_spot` | スポット削除 |
| `share_plan` | プラン共有 |
| `view_plan` | 他ユーザーのプラン閲覧 |
| `search_spot` | スポット検索 |
| `login` | ログイン |
| `signup` | 新規登録 |

## 重要ページ

| ページ | パス例 |
|---|---|
| トップ / LP | `/` |
| プラン一覧 | `/trips` |
| プランナー（メイン機能） | `/trips/[id]` |
| 共有プラン閲覧 | `/trips/[id]/view` |

## 分析観点

### ユーザー獲得
- 新規 vs リピーター比率
- 流入チャネル別ユーザー数（オーガニック、直接、参照元）
- 国・都市別分布（旅行者サービスなので地域多様性に注目）

### エンゲージメント
- プランナーページの平均滞在時間（長いほど機能を使っている）
- スポット追加数の分布（ヘビーユーザー vs ライトユーザー）
- ゲストユーザー → ログインへのコンバージョン

### SEO
- オーガニック流入のランディングページ（LP・ブログ記事等）
- 検索流入ユーザーのエンゲージメント率
- モバイルでの検索流入比率（PWAとして重要）

### 改善ヒントの観点
- 直帰率が高いページ → UI/UX改善候補
- 離脱が多い導線 → ファネル改善候補
- 特定デバイスでのエンゲージメント低下 → バグ・パフォーマンス問題の可能性
