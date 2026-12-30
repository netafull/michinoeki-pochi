# フッターに食べ物の重さポチを追加（2026-12-30、マル）

- app.py の SERIES_SITES で SA・PAポチの次に ("食べ物の重さポチ", "食べ物の実測の重さ", "https://omosa.netaful.jp/") を追加。説明は他のポチのフッターと同じ「食べ物の実測の重さ」。
- test_app.py のフッターのホスト一覧に "omosa" を追加。
- scripts/build_static.py で docs/ を再生成（1,290ページ）。差分は app.py・test_app.py・docs のフッター1行のみ（feed.json は生成時刻と期限切れ項目の差分のみのため戻した）。
- PAGES_UPDATED はフッターだけの変更のため上げていない。
- テスト35件OK。
- 食べ物の重さポチは2026-12-30に公開済み。PR化とマージ確認はモルへ依頼。
