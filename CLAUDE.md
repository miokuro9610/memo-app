# メモアプリ プロジェクトルール

## 目的
作業中にさっとメモを追加できる、日付ごとに整理されるシンプルなメモアプリ。

## 技術スタック
- HTML / CSS / JavaScript のみ（フレームワークなし）
- データは `data/memos.json` で管理
- GitHub Pages で動く構成

## カラーパレット
| 名前 | カラーコード | 用途 |
|------|------------|------|
| IVORY | `#FAFAEB` | 背景色 |
| MINT | `#AAD7CD` | アクセント（日付ラベル、フォーカス枠など） |
| SCARLET | `#F02300` | アクセント（追加ボタン、削除アクションなど） |

**ルール：このパレット外の色は使わない。**

## ルール
- 新機能を追加したら `README.md` も更新する
- メモデータは必ず `data/memos.json` で管理する
- GitHub Pages で動く構成を維持する（サーバーサイド処理なし）
- `data/memos.json` のスキーマを変更する場合は既存データとの互換性を保つ

## データスキーマ（data/memos.json）
```json
{
  "memos": [
    {
      "id": "一意のID（タイムスタンプ）",
      "date": "YYYY-MM-DD",
      "text": "メモ本文",
      "createdAt": "ISO 8601形式"
    }
  ]
}
```

## ファイル構成
```
index.html      — アプリ本体
data/
  memos.json    — メモデータ
README.md       — 使い方
CLAUDE.md       — このファイル
```
