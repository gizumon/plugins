---
name: ga-core
description: >
  Google Analytics MCP (analytics-mcp) のツール使い方・クエリパターン・ディメンション/メトリクス定義。
  "GAを調べて", "アナリティクス", "analytics-mcp", "run_report", "ユーザー数を取得" などのフレーズで使用。
version: 1.0.0
---

# Google Analytics MCP コアスキル

## 利用可能ツール

| ツール | 用途 |
|---|---|
| `get_account_summaries` | GAアカウント一覧・プロパティID取得 |
| `get_property_details` | プロパティ詳細情報 |
| `get_custom_dimensions_and_metrics` | カスタムディメンション・メトリクス一覧 |
| `run_report` | 過去データレポート実行 |
| `run_funnel_report` | ファネル分析レポート |
| `run_realtime_report` | リアルタイムレポート |

## プロパティID取得パターン

プロパティIDが不明な場合は必ず最初に取得する:
```
get_account_summaries → propertySummaries[].property ("properties/XXXXXXXXX")
```

## run_report 基本パターン

```json
{
  "property": "properties/XXXXXXXXX",
  "dateRanges": [{"startDate": "30daysAgo", "endDate": "today"}],
  "dimensions": [{"name": "date"}],
  "metrics": [{"name": "activeUsers"}, {"name": "sessions"}],
  "orderBys": [{"dimension": {"dimensionName": "date"}, "desc": false}],
  "limit": 100
}
```

## よく使うメトリクス

| メトリクス名 | 説明 |
|---|---|
| `activeUsers` | アクティブユーザー数 |
| `newUsers` | 新規ユーザー数 |
| `sessions` | セッション数 |
| `bounceRate` | 直帰率 |
| `averageSessionDuration` | 平均セッション時間(秒) |
| `engagedSessions` | エンゲージドセッション数 |
| `engagementRate` | エンゲージメント率 |
| `eventCount` | イベント数 |
| `conversions` | コンバージョン数 |
| `screenPageViews` | ページビュー数 |

## よく使うディメンション

| ディメンション名 | 説明 |
|---|---|
| `date` | 日付 (YYYYMMDD) |
| `deviceCategory` | デバイス種別 (desktop/mobile/tablet) |
| `country` | 国 |
| `city` | 市区町村 |
| `sessionDefaultChannelGroup` | 流入チャネル (Organic Search / Direct / Referral 等) |
| `sessionSourceMedium` | 流入元/メディア |
| `landingPage` | ランディングページパス |
| `pagePath` | ページパス |
| `eventName` | イベント名 |
| `platform` | プラットフォーム (Web / Android / iOS) |
| `operatingSystem` | OS |

## 日付範囲の書き方

- `"today"`, `"yesterday"`
- `"Ndaysago"` (例: `"7daysAgo"`, `"30daysAgo"`)
- `"YYYY-MM-DD"` (例: `"2026-01-01"`)

前週比・前月比を出すときは dateRanges を2つ指定する:
```json
"dateRanges": [
  {"startDate": "7daysAgo", "endDate": "today", "name": "今週"},
  {"startDate": "14daysAgo", "endDate": "8daysAgo", "name": "先週"}
]
```

## エラーハンドリング

- `403 PERMISSION_DENIED`: ADCに `analytics.readonly` スコープがない可能性あり
  → `gcloud auth application-default login --scopes https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/cloud-platform --client-id-file=<OAuth_CLIENT_JSON>` を案内する
- `404 NOT_FOUND`: プロパティIDが誤り → `get_account_summaries` で再取得
- レート制限: 短時間に多くのリクエストをしない。並列リクエストは最大3つまで
