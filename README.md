# スプリントレトロスペクティブ 付箋ボード

Keep/Problem/Tryの3列付箋ボードをブラウザ上で作成・管理するKPTツール。

## 機能
- Keep/Problem/Try（KPT）の3列レイアウト
- 付箋カード追加（テキスト入力→カード生成、Ctrl+Enterで追加）
- 色分け（カテゴリ別またはユーザー選択4色）
- 👍 Upvote機能（クリックで投票数増加・得票数順ソート）
- カードをアクションアイテムに昇格（担当者/期限入力）
- JSONエクスポート / Markdownエクスポート
- ドラッグ&ドロップで列間移動
- localStorage保存（ページ再読み込みでもデータ保持）

## 技術
- HTML/CSS/JavaScript（静的SPA）
- Tailwind CSS CDN
- localStorage永続化
