# CHANGELOG

## Version 0.1 — 2026-11-21 21:05 JST

- 新規作成：2026年11月22日の静岡県中部パン巡りサイト。
- ユーザーの指定した8:15出発、訪問順（petit a petit → NaCha → 月とマーニ → BUN CLUB）を固定。
- スマートフォン優先の単一HTML（CSS・JavaScript埋め込み）。
- ISO 8601（JSTオフセット付き）で旅行前・旅行中・旅行終了後を判定し、30秒ごとに更新。
- 時刻の経過と作業完了を分離し、手動チェックをlocalStorage保存。
- 店舗別Googleマップ、Instagram、全行程リンクと前日準備リストを追加。
- 出典と臨時営業未確認事項を明記。

### 影響範囲
- 新規サイトのみ。既存のGitHubリポジトリへの変更なし。

### 検証結果
- JavaScript構文（Node.js）とHTML構造を確認済み。タイムライン9区間の日時連続性および4店舗掲載を確認済み。
- Chromium（390px幅）で横スクロールなし、旅行前・旅行中・旅行終了後の日時判定を確認済み。
- 準備チェックの画面操作を確認済み。ブラウザを再起動した際のlocalStorage永続性は未検証。
- GitHub公開リポジトリを作成し、mainに index.html / README.md / CHANGELOG.md を登録済み。
- GitHub PagesのSourceはGitHub Actions。`.github/workflows/deploy.yml` を追加し、2026-11-21 23:26 JST に初回デプロイ成功（run #1）。公開URLの実表示確認は未完了。

### 未検証・留保
- 2026-11-22の臨時営業・欠品情報、実走行時間、現地駐車場、公開Pagesでの実機表示。