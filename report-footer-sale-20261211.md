# フッターにセールカレンダーポチを追加（2026-12-11、マル）

- セールカレンダーポチ（sale.netaful.jp）の公開に伴うポチフル連携3か所のうち、道の駅ポチのフッター追加をマルが担当。
- `app.py` の `SERIES_SITES` 末尾（キャンペーンポチの直後）に `("セールカレンダーポチ", "セールとお得な日", "https://sale.netaful.jp/")` を追加。
- `test_app.py` のフッター順序アサーションに `"sale"` を追加。
- `scripts/build_static.py` で `docs/` を再生成（1290ファイル、フッターのリンク1行追加）。`docs/feed.json` は生成時刻だけの差分だったため元に戻した。
- テスト35件OK。`docs/index.html` に sale.netaful.jp へのリンクが1件あることを確認。
