# dominoooon

ドミニオン第二版風のブラウザカードゲーム実装（人間 vs AI）。GitHub description: 「偽ドミニオン」。

- **本番**: https://yushin0319.github.io/dominoooon/

## スタック

- React + TypeScript + Vite
- Tailwind CSS + framer-motion + lucide-react
- 状態管理: Zustand（`persist` で localStorage に途中保存）
- テスト: vitest + @testing-library/react + jsdom
- Lint: Biome / Husky + lint-staged
- パッケージマネージャ: bun

## ドキュメント

- `docs/cards.md`: カード効果一覧（基本第二版・全カード）
- `docs/card-art.md`: カードの絵の作り方（ComfyUI の設定・各カードの題材）

## 操作

- タイトル → 「ゲーム開始」/「遊び方」
- セットアップでキングダム 10 枚（手で選ぶ or ランダム）と AI 戦略（お金重視 / お金重視＋鍛冶屋）を選ぶ
- ゲーム画面: アクション実行 → サプライからカード購入（直前の 1 枚は取り消せる）→ ターン終了で AI ターン。「遊び方」（? の印）で説明、「メニュー」からゲームをやめる
- リザルト画面で勝敗と勝利点の内訳。「同じキングダムでもう一度」/「キングダムを選び直す」/「タイトルに戻る」
- 途中のゲームは自動で localStorage に保存され、ページを閉じても次に開いたときに続きから遊べる
- キーボード操作（Tab / Enter / Space / 1〜9 で手札 / Esc）に対応。OS の「動きを減らす」設定（`prefers-reduced-motion`）に従ってアニメーションを減らす

## 開発

```bash
bun install
bun run dev          # Vite :5173
bun run build        # tsc -b && vite build
bun run test         # vitest run
bun run lint         # Biome
bun run preview      # vite preview（build 結果の確認）
```

- `bun install` で Husky が有効になり（`prepare`）、pre-commit で lint-staged（Biome）が走る

## CI / デプロイ

- CI: `.github/workflows/ci.yml`（lint → `tsc -b` → test → build）/ PR レビュー: `gemini-review.yml` / Dependabot の patch・minor は `dependabot-automerge.yml` で自動マージ
- GitHub Pages: `deploy.yml` が main push（と手動実行）で build して `dist` を配信
- `vite.config.ts` の `base: '/dominoooon/'` でサブパス配信
