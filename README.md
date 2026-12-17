# ⚡ 迅雷タップラッシュ

画面をタップし続けるだけで、雷の少年「ライコ」が怒れる巨獣「バクエン」を一方的に圧倒するブラウザゲーム（キャラクターはオリジナル）。

- 連打でコンボ → ゲージMAXで **迅雷モード**（6秒間の自動ラッシュ）
- 長押しでも連撃し続ける / 撃破ごとにボスが強化形態で復活（無限ループ）
- 効果音はWeb Audioで合成、画像なし・1ファイル完結（`public/index.html`）
- Cloudflare Web Analytics 計測タグ入り

## 公開
- **GitHub Pages**: `main` に push すると `.github/workflows/pages.yml` で自動デプロイ
- **Cloudflare Workers**: `wrangler.jsonc`（Static Assets: `./public`）。Cloudflare ダッシュボード → Workers & Pages → Import a repository でこのリポを選べば `raiko-tap-rush.<subdomain>.workers.dev` に公開
