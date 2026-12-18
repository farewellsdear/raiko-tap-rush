# ⚡ 迅雷タップラッシュ

画面をタップし続けるだけで、雷の少年「ライコ」が怒れる巨獣「バクエン」を一方的に圧倒するブラウザゲーム（キャラクターはオリジナル）。

- 連打でコンボ → ゲージMAXで **迅雷モード**（6秒間の自動ラッシュ）
- 長押しでも連撃し続ける / 撃破ごとにボスが強化形態で復活（無限ループ）
- アニメ品質の描き下ろしイラスト（背景・ライコ3ポーズ・バクエン3ポーズ・必殺カットイン・フィニッシュ一枚絵、`public/img/`、全9枚で約1MB）
- 演出: 反転インパクトフレーム／カメラズーム＆揺れ／雷撃・斬撃・衝撃波・瓦礫／25コンボごとの必殺カットイン＋スロー／K.O.一枚絵
- 効果音とバトルBGMはWeb Audioでリアルタイム合成
- Cloudflare Web Analytics 計測タグ入り

## 公開
- **GitHub Pages**: `main` に push すると `.github/workflows/pages.yml` で自動デプロイ
- **Cloudflare Workers**: `wrangler.jsonc`（Static Assets: `./public`）。Cloudflare ダッシュボード → Workers & Pages → Import a repository でこのリポを選べば `raiko-tap-rush.<subdomain>.workers.dev` に公開
