# 2026年11月22日 静岡・焼津・藤枝・島田 パン巡り

- **Project ID:** `261121-2105`
- **Version:** `0.1`
- **Last updated:** 2026-11-21 21:05 JST
- **Date:** 2026-11-22 (Sun), JST (UTC+09:00)
- **Route:** 袋井・愛野 08:15 → petit a petit 09:30 → NaCha 10:30 → 月とマーニ 12:00 → BUN CLUB 13:20 → 袋井・愛野 15:20（目安）

## 目的

スマートフォンで日帰りパン巡りの予定、店舗情報、訪問順、ナビリンク、準備チェック、現在の予定を閲覧する静的Webサイト。

## 動作環境・使い方

- `index.html` をChrome、Safari、Firefox、Edgeの現行ブラウザで開く。
- 外部API・APIキー・外部ライブラリなし。CSS/JSは `index.html` 内に収録。
- 「日帰りタイムライン」および店舗別リンクから Google マップに移動。
- 準備チェックはブラウザ `localStorage` に保存（同じ端末・ブラウザのみ）。
- 時刻判定は ISO 8601 (`+09:00` を明記した絶対日時) で実装。端末のタイムゾーンに依存しない。
- 時刻が過ぎてもチェックは自動完了しない。期間終了後は「旅行日程は終了しました」。

## GitHub Pages 公開

1. GitHubで公開リポジトリ `261122_shizuoka_bakery_trip` を作成する。初期化時にREADMEを生成してもよい。
2. `index.html`、`README.md`、`CHANGELOG.md` を既定ブランチ（`main`）のルートにアップロードする。
3. Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: **main**、Folder: **/(root)** → Save。
4. `https://bluewindlife.github.io/261122_shizuoka_bakery_trip/` がHTTP 200で表示されることを確認する。

## 確認事項

- 営業時間は通常営業情報。2026-11-22固有の臨時休業は未確認。
- 月とマーニは日曜日の一般情報を掲載。公式の「11月営業日」ハイライトで要確認。
- 移動所要時間は暫定で、リアルタイム交通情報ではない。
- 人に公開するサイトなので個人の詳細住所は掲載せず「袋井・愛野」と記載。

## 情報源

- petit a petit: https://www.instagram.com/petit_a_petit2005/
- NaCha: https://www.instagram.com/cafe.nacha/ , https://www.at-s.com/life/article/ats/1984314.html
- 月とマーニ: https://www.instagram.com/mani.b.2020/ , https://tabelog.com/shizuoka/A2203/A220301/22045448/
- BUN CLUB: https://www.instagram.com/bunclub.jp/ , https://www.satv.co.jp/0300program/0010tobikkiri/0004syokudo/202611/tobishoku_theme_20261109/2026-1112-01.html