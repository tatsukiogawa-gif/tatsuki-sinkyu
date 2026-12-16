# たつき鍼灸マッサージ ホームページ

https://tatsuki-sinkyu.com のソースです。Jekyll（テーマ: [YAT](https://github.com/jeffreytse/jekyll-theme-yat)）で作り、GitHub Actions でビルドして GitHub Pages で公開しています。

## ブログを書く

`_posts/` に `YYYY-MM-DD-英数字の名前.md` というファイルを追加します。

```markdown
---
title: 記事のタイトル
---

本文を書きます。
```

`main` ブランチに push すると、数分でサイトに反映されます（GitHub の画面で「Add file」から作っても同じです）。

## 手元でプレビューする

```bash
bundle install
bundle exec jekyll serve
# http://127.0.0.1:4000/
```

背景写真: [Pexels](https://www.pexels.com/photo/close-up-photo-of-burning-moxa-cone-8139405/)（Pexels License）
