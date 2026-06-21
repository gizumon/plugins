---
description: ユーザー獲得・属性・行動パターンを深掘り分析する。国・都市・デバイス・新規/リピーター分布。
argument-hint: "[期間 例: 30d|90d] (デフォルト: 30d)"
user-invokable: true
---

# GA ユーザー分析

## 設定

期間: $ARGUMENTS（未指定時は `30daysAgo`〜`today`）

## 手順

1. `.claude/analytics-insight.local.md` を Read ツールで読み込む（存在する場合）。`ga_property_id` フィールドが設定されていればそれを使用する。なければ `get_account_summaries` でプロパティIDを取得
2. 以下を**並列**で実行:
   - **地域分布**: `country`, `city` × `activeUsers`, `sessions` (limit: 20)
   - **新規/リピーター**: `newVsReturning` × `activeUsers`, `sessions`, `engagementRate`
   - **デバイス × OS**: `deviceCategory`, `operatingSystem` × `activeUsers`, `engagementRate`
   - **時間帯**: `hour` × `activeUsers`, `sessions` (直近7日)
3. モバイル比率・海外ユーザー比率を計算して強調表示

## 出力フォーマット

```
## ユーザー分析: {期間}

### ユーザー構成
| 種別 | ユーザー数 | エンゲージメント率 |
|---|---|---|
| 新規 | X (X%) | X% |
| リピーター | X (X%) | X% |

### 地域TOP10
（国・都市を表形式で）

### デバイス / OS
（PWAとして mobile 比率を特に注目）

### アクセス時間帯
（ピーク時間帯のハイライト）

### インサイト
- 旅行サービスらしい地域特性はあるか
- モバイルとデスクトップでエンゲージメントに差はあるか
- リピーターの定着率の評価
```
