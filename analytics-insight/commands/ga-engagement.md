---
description: 機能エンゲージメント分析。プラン作成・スポット追加・共有などカスタムイベントの利用状況を把握する。
argument-hint: "[期間 例: 30d|90d] (デフォルト: 30d)"
user-invokable: true
---

# GA エンゲージメント分析

## 設定

期間: $ARGUMENTS（未指定時は `30daysAgo`〜`today`）

## 手順

1. `.claude/analytics-insight.local.md` を Read ツールで読み込む（存在する場合）。`ga_property_id` フィールドが設定されていればそれを使用する。なければ `get_account_summaries` でプロパティIDを取得
2. `get_custom_dimensions_and_metrics` でカスタムイベント一覧を確認し、trip-planner固有イベントを特定する
3. 以下を並列で実行:
   - **全イベント一覧**: `eventName` × `eventCount`, `totalUsers` (全イベントをユーザー数順に取得)
   - **ページ別滞在**: `pagePath` × `screenPageViews`, `averageSessionDuration`, `bounceRate` (limit: 20)
   - **コアイベント推移**: `date` × `eventCount` (create_plan, add_spot, share_plan など上位イベントをフィルタ)
4. イベント発火ユーザー数 / 全ユーザー で各機能の利用率を計算

## 出力フォーマット

```
## エンゲージメント分析: {期間}

### 機能利用率 (イベント別)
| イベント | 発火回数 | ユニークユーザー | 利用率 |
|---|---|---|---|
| create_plan | X | X | X% |
| add_spot | X | X | X% |
| share_plan | X | X | X% |
| ... | | | |

### 人気ページ TOP10
（ページパス・PV・滞在時間・直帰率）

### コアイベント推移
（過去N日の日次トレンド）

### インサイト
- 最も使われている機能は何か
- プラン作成 → スポット追加 → 共有 のファネル完遂率
- 直帰率が高いページと改善ポイント
- カスタムイベントで見えるユーザーの行動パターン
```
