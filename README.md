# 選手権お題ボット（うみ）

`odai_list.json` からお題を選び、画像を作って Buffer 経由で X に予約投稿します（毎日12時・20時JST頃）。Claude API は使いません。

## 設定
1. 公開リポジトリに配置する
2. Actions の Secrets に `BUFFER_API_KEY` と `BUFFER_CHANNEL_ID` を登録
3. Actions →「お題投稿」を `dry_run` ON で実行して確認
4. `dry_run` OFF で実行

お題は `odai_list.json`、投稿文は `odai_poster.py` の `POST_TEMPLATE` を編集します。
