# メモアプリ プロジェクトルール

## 目的
作業中にさっとメモを追加できる、日付ごとに整理されるシンプルなメモアプリ。

## 技術スタック
- HTML / CSS / JavaScript のみ（フレームワークなし）
- 同期先は Supabase（PostgREST 経由・1メモ=1行）、端末内キャッシュは localStorage
- スキーマ参考として `data/memos.json` を維持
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
- メモデータのスキーマは `data/memos.json` を正とする
- 同期は必ず「取得 → マージ → 不足分のみ書き込み」の順で行う。
  ローカルの状態でリモートを全上書きしない（データ消失の原因になる）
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
      "createdAt": "ISO 8601形式",
      "imageIds": ["IndexedDB 上の画像ID（任意）"]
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

## Supabase テーブル（memos）

| 列 | 型 | 対応するメモのフィールド |
|----|----|------------------------|
| `id` | text (PK) | `id` |
| `date` | text | `date` |
| `text` | text | `text` |
| `created_at` | timestamptz | `createdAt` |
| `image_ids` | jsonb | `imageIds` |

RLS を有効にし、anon ロールに select / insert / update を許可する。
**delete は許可しない**（誤操作でのデータ消失を防ぐため）。
セットアップ SQL は `index.html` の `SETUP_SQL` が唯一の正とし、設定パネルに表示される。
