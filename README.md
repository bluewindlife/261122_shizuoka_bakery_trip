# 2026年11月22日 静岡・焼津・藤枝・島田 パン巡り

- **Project ID:** `261121-2105`
- **Version:** `0.2`
- **Last updated:** 2026-11-22 JST
- **Date:** 2026-11-22 (Sun), JST (UTC+09:00)
- **Route:** 袋井・愛野 08:15 → petit a petit 09:30 → NaCha 10:30 → 月とマーニ 12:00 → BUN CLUB 13:20 → HARVESTA 新嘗祭（浜岡砂丘なごみ）14:55 → 袋井・愛野 16:35（目安）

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

- **公開設定:** Settings → Pages → Source: **GitHub Actions**。
- **ワークフロー:** `.github/workflows/deploy.yml`。
- `main` にpushすると静的ファイルをGitHub Pagesへ自動デプロイする。Actionsタブから手動実行も可能。
- **GitHub Actions初回デプロイ:** 2026-11-21 23:26 JST に成功（run #1）。
- **公開URL:** https://bluewindlife.github.io/261122_shizuoka_bakery_trip/
- 公開URLのブラウザ実表示とHTTP 200応答は未検証。

## 追加イベント（v0.2）

- HARVESTA 新嘗祭：2026年11月22日（日）12:00開始、会場は浜岡砂丘なごみ（御前崎市池新田9122-1）。
- 目的は ohesocafe__aico の米粉マフィンとスコーン。投稿画像に出店告知あり。
- BUN CLUB後の移動約60分、会場到着14:55、滞在25分、袋井帰着16:35を暫定計画に設定。
- 終了時刻・午後の売り切れ情報と実走行時間は未確認。到着前にInstagramで確認すること。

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
- HARVESTA出店者： https://www.instagram.com/ohesocafe__aico/
- 浜岡砂丘なごみ（公式所在地）： https://nagomi-hamaokasakyu.com/information/
