# 関西就活ラボ

関西の優良企業と就活生をつなぐ就活メディアの静的サイトです。

## 構成

| ファイル | 内容 |
| --- | --- |
| `index.html` | トップページ |
| `interviews.html` | 企業インタビュー一覧 |
| `interview-detail.html` | 企業インタビュー詳細 |
| `events.html` | イベント情報 |
| `about.html` | ラボについて |
| `contact.html` | お問い合わせ |
| `styles.css` | 全ページ共通スタイル |
| `mascot.jpg` | マスコット画像 |

ビルド不要の静的HTMLです。ローカルで確認する場合は次を実行してください。

```bash
python3 -m http.server 8000
```

## 公開（GitHub Pages）

リポジトリの **Settings → Pages** で Source に `Deploy from a branch` を選び、
公開したいブランチと `/ (root)` を指定すると公開されます。
