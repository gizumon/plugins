---
description: trip-planner の週次/月次サマリーレポートを生成する。DAU・セッション・エンゲージメント・流入チャネルの概観を提供。
argument-hint: "[7d|30d|90d] (デフォルト: 30d)"
user-invokable: true
---

# GA Overview レポート

## 設定

期間: $ARGUMENTS（未指定時は `30daysAgo`〜`today`）

## 手順

1. `.claude/analytics-insight.local.md` を Read ツールで読み込む（存在する場合）。`ga_property_id` フィールドが設定されていればそれを使用する。なければ `get_account_summaries` でtrip-plannerのプロパティIDを取得する
2. 以下のレポートを**並列**で実行する（最大3つ同時）:
   - **ユーザー推移**: `date` × `activeUsers`, `newUsers`, `sessions`
   - **流入チャネル**: `sessionDefaultChannelGroup` × `activeUsers`, `sessions`, `bounceRate`
   - **デバイス**: `deviceCategory` × `activeUsers`, `engagementRate`
3. 前期比較（同じ期間を1つ前にずらした dateRanges）でレポートを再実行する
4. 結果を以下のフォーマットでまとめる

## 出力フォーマット

```
## GA Overview: {期間}

### サマリー
| 指標 | 今期 | 前期 | 増減 |
|---|---|---|---|
| アクティブユーザー | X | X | +X% |
| 新規ユーザー | X | X | +X% |
| セッション数 | X | X | +X% |
| エンゲージメント率 | X% | X% | +Xpt |
| 平均セッション時間 | Xm Xs | Xm Xs | ±X% |

### 流入チャネル内訳
（上位5チャネルを表形式で）

### デバイス内訳
（desktop / mobile / tablet の割合）

### 注目ポイント
- 前期比で特に変化が大きい指標を3点
- 改善が必要な指標と推奨アクション
```
