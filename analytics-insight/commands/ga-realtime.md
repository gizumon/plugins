---
description: リアルタイムダッシュボード。現在のアクティブユーザー数・閲覧中ページ・流入元をリアルタイムで確認する。
user-invokable: true
---

# GA リアルタイムダッシュボード

## 手順

1. `.claude/analytics-insight.local.md` を Read ツールで読み込む（存在する場合）。`ga_property_id` フィールドが設定されていればそれを使用する。なければ `get_account_summaries` でプロパティIDを取得
2. 以下を並列で実行（`run_realtime_report` を使用）:
   - **アクティブユーザー × ページ**: `unifiedScreenName` × `activeUsers` (limit: 10)
   - **アクティブユーザー × 流入元**: `firstUserMedium` × `activeUsers`
   - **アクティブユーザー × デバイス**: `deviceCategory` × `activeUsers`
   - **アクティブユーザー × 国**: `country` × `activeUsers` (limit: 10)

## リアルタイムで使えるディメンション

- `unifiedScreenName` — 閲覧中ページ名
- `deviceCategory` — デバイス種別
- `country` — 国
- `city` — 都市
- `firstUserMedium` — 最初の流入メディア
- `eventName` — 直近のイベント

## 出力フォーマット

```
## リアルタイムダッシュボード ({現在時刻})

### 現在のアクティブユーザー: X人

### 閲覧中ページ
| ページ | ユーザー数 |
|---|---|
| / (トップ) | X |
| /trips/... (プランナー) | X |
| ... | |

### 流入元
| メディア | ユーザー数 |
|---|---|
| organic | X |
| direct | X |
| ... | |

### デバイス / 国
（デバイス種別・アクセス国の内訳）

### 状況コメント
- 通常時と比べて多い/少ないか（感覚値）
- 注目すべき動向があれば指摘
```
