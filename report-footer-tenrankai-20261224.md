# フッターに展覧会ポチを追加（2026-12-24、マル）

- app.py の SERIES_SITES 末尾に ("展覧会ポチ", "展覧会の会期", "https://tenrankai.netaful.jp/") を追加。文言はマサト確定のフッターラベル「展覧会の会期」に合わせた。
- test_app.py のフッターのホスト一覧に "tenrankai" を追加。
- scripts/build_static.py で docs/ を再生成。差分は app.py・test_app.py・docs 1,287ページのフッター1行のみ（feed.json は生成時刻差分のみのため戻した）。
- テスト35件OK。
- マージは展覧会ポチ公開後（リンク先が開くようになってから）。PR化はモルへ依頼。
