# Astrolabe — 出生図アプリ

生年月日・出生時刻・場所から出生図（ホロスコープ）を描き、配置の読み解き・いまの運勢（トランジット）・開運の土地（アストロカートグラフィー）まで案内する、React 製の1ページアプリです。天体計算はすべてブラウザ内で完結し、サーバーもデータ収集もありません。

## 必要なもの
- Node.js 18 以上（推奨 20）

## ローカルで動かす
```bash
npm install
npm run dev
```
表示された `http://localhost:5173` を開く。

## 本番ビルド
```bash
npm run build      # dist/ に静的ファイルが出力される
npm run preview    # ビルド結果をローカル確認
```

## 公開（どちらか一つでOK・どちらも無料枠あり）

### A. Vercel（一番かんたん）
1. このフォルダを GitHub リポジトリにpush。
2. vercel.com でそのリポジトリを Import。
3. Framework は自動で「Vite」を検出。Build: `npm run build` / Output: `dist`。そのままDeploy。
4. あとは Settings → Domains で独自ドメインを追加。

### B. Cloudflare Pages
1. GitHub にpush。
2. Cloudflare Pages で「Connect to Git」。
3. Build command: `npm run build` / Build output directory: `dist`。

GitHub を使わない場合は、`npm run build` で出た `dist/` フォルダを Vercel / Cloudflare / Netlify に手動ドラッグ＆ドロップでもデプロイできます。

## 構成
- `src/App.jsx` … アプリ本体（天体計算エンジン＋UI）。
- `src/main.jsx` … エントリーポイント。
- フォントは Google Fonts（Cormorant Garamond / Shippori Mincho / Zen Kaku Gothic New）を CSS から読み込み。

## 注意
- 占星術はエンターテインメント／自己理解のためのものです。断定的な予言ではありません（フッターに明記済み）。
- 天体位置は Paul Schlyter の低精度法で算出。星座判定に十分な精度で、主要な占星術サイトと12天体一致を確認済み。
