---
description: SEOトラフィック分析。オーガニック検索流入・ランディングページパフォーマンス・検索経由ユーザーの行動を把握する。
argument-hint: "[期間 例: 30d|90d] (デフォルト: 30d)"
user-invokable: true
---

# GA SEO 分析

## 設定

期間: $ARGUMENTS（未指定時は `30daysAgo`〜`today`）

## 手順

1. `.claude/analytics-insight.local.md` を Read ツールで読み込む（存在する場合）。`ga_property_id` フィールドが設定されていればそれを使用する。なければ `get_account_summaries` でプロパティIDを取得
2. 以下を並列で実行（`sessionDefaultChannelGroup == Organic Search` フィルタを使用）:
   - **オーガニック流入推移**: `date` × `activeUsers`, `sessions`, `bounceRate` (チャネルフィルタ)
   - **オーガニック流入ランディングページ**: `landingPage` × `activeUsers`, `sessions`, `engagementRate`, `bounceRate` (limit: 20)
   - **チャネル全体比較**: `sessionDefaultChannelGroup` × `activeUsers`, `sessions`, `engagementRate`
   - **オーガニック × デバイス**: `deviceCategory` × `activeUsers`, `sessions` (チャネルフィルタ)
3. 前期比でオーガニック流入の増減を計算

## フィルタ記法

```json
"dimensionFilter": {
  "filter": {
    "fieldName": "sessionDefaultChannelGroup",
    "stringFilter": {"matchType": "EXACT", "value": "Organic Search"}
  }
}
```

## 出力フォーマット

```
## SEO分析: {期間}

### オーガニック流入サマリー
| 指標 | 今期 | 前期 | 増減 |
|---|---|---|---|
| オーガニックユーザー | X | X | +X% |
| 全体に占める割合 | X% | X% | ±Xpt |
| エンゲージメント率 | X% | X% | ±Xpt |
| 直帰率 | X% | X% | ±Xpt |

### オーガニック流入チャネル全体比較
（Organic Search / Direct / Referral / Social 等の割合）

### SEO流入ランディングページ TOP10
（パス・ユーザー数・エンゲージメント率・直帰率）

### SEO × デバイス
（モバイル vs デスクトップのオーガニック流入）

### インサイト
- オーガニック流入の増減トレンドと要因考察
- SEO効果が高いページ・低いページ
- モバイルSEO（PWAとして重要）の状況
- 改善推奨アクション（直帰率が高いランディングページ等）
```
