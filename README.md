# Study Log

HTML/CSS/JavaScriptとlocalStorageだけで動く、学習記録アプリです。

日付ごとに科目・テーマ、学習時間、理解度、学習メモを保存できます。保存した記録はブラウザのlocalStorageに残るため、同じブラウザでページを開き直せば履歴を確認できます。

個人を特定できる情報は保存しません。

## デモ

🔗 [https://gigaschool.github.io/tiny-diary/](https://gigaschool.github.io/tiny-diary/)

![スクリーンショット](image.png)

## 動かし方

`index.html` をブラウザで開くだけで使えます。ビルドやサーバー起動は不要です。

```text
my-study-log/
├── index.html
├── styles.css
├── app.js
├── README.md
└── LICENSE
```

## 機能

- 今日の日付を自動セット
- 科目・テーマを記録
- 学習時間を分単位で記録
- 理解度を5段階から選択
- 学習メモを保存
- 日付ごとに1件の記録として保存
- 同じ日付で保存すると上書き
- 学習履歴の一覧表示
- 保存済み記録の編集
- 保存済み記録の削除
- 科目やメモ検索
- 理解度フィルター
- 最近7件の理解度の推移を表示

## 使用技術

- HTML
- CSS
- JavaScript
- localStorage

外部ライブラリは使っていません。

## localStorage

保存キーは `study-log.entries.v1` です。

データは次のような配列で保存されます。

```json
[
  {
    "id": "example-id",
    "date": "2026-04-29",
    "subject": "JavaScript",
    "minutes": 30,
    "mood": "good",
    "note": "配列とオブジェクトの使い分けを練習した",
    "createdAt": "2026-04-29T10:00:00.000Z",
    "updatedAt": "2026-04-29T10:00:00.000Z"
  }
]
```

## 理解度データ

理解度は次の5段階です。

| 値 | 表示 | スコア |
| --- | --- | --- |
| `mastered` | できる | 5 |
| `good` | ほぼ理解 | 4 |
| `learning` | 練習中 | 3 |
| `hard` | まだ難しい | 2 |
| `review` | 復習必要 | 1 |

理解度の推移では、最近7件の記録をスコアに変換してSVGの折れ線グラフとして表示します。

## ファイル構成

- `index.html`: 画面の構造
- `styles.css`: レイアウトと見た目
- `app.js`: 保存、表示、編集、削除、検索、理解度の推移
- `README.md`: この説明ファイル
- `LICENSE`: MITライセンス

## ライセンス

MIT License
