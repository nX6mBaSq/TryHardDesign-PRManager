# PR投稿マネージャー（モックアップ）

イベントの登録から投稿・レポートまでを1つのWebアプリで完結させる、PR業務効率化ツールの画面イメージです。
実際の投稿・保存・AI連携は行いません。表示している数値はすべてサンプルです。

## 画面

| ファイル | 画面 |
| --- | --- |
| `docs/index.html` | ホーム（承認待ち・素材待ち・今日明日の投稿） |
| `docs/events.html` | イベント一覧 |
| `docs/event-new.html` | ① イベント登録（AIによる項目整理） |
| `docs/event-sennan.html` | 投稿管理タブ（Sennan Park Lightup） |
| `docs/event-suzakumon.html` | 投稿管理タブ（朱雀門カルチャーナイト） |
| `docs/post-edit.html` | 投稿詳細・承認（媒体ごとの投稿文編集） |
| `docs/event-sennan-schedule.html` | タイムスケジュールタブ |
| `docs/event-sennan-production.html` | 制作リストタブ |
| `docs/event-sennan-analytics.html` | アナリティクス・レポートタブ |
| `docs/quick.html` | 臨時投稿 |
| `docs/settings-accounts.html` | 設定・投稿アカウント（イベントごとに使うアカウントの元になる一覧） |

## GitHub Pages での公開

Settings › Pages › Build and deployment で、Source を「Deploy from a branch」、Branch を `main`、フォルダを `/docs` にして保存します。

Pages の公開元をルート（`/`）にしている場合も、ルートの `index.html` から `docs/` のモックアップへ自動で移動します。
