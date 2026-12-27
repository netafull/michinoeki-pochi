# フッターにSA・PAポチを追加（2026-12-27、マル）

- app.py の SERIES_SITES 末尾に ("SA・PAポチ", "高速道路の駐車場と設備", "https://sapa.netaful.jp/") を追加。文言はマサト承認のフッターラベル「高速道路の駐車場と設備」に合わせた。
- test_app.py のフッターのホスト一覧に "sapa" を追加。
- scripts/build_static.py で docs/ を再生成。差分は app.py・test_app.py・docs 1,287ページのフッター1行のみ（feed.json は生成時刻と期限切れ項目の差分のみのため戻した）。
- PAGES_UPDATED はフッターだけの変更のため上げていない。
- テスト35件OK。
- SA・PAポチは2026-12-27に公開済み。PR化とマージ確認はモルへ依頼。
