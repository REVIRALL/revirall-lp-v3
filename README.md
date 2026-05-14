# revirall-lp-v3

REVIRALL「クローズドASP運営事務局」LP v3 (community-monitor / messaging-v4)

JUN本人による「1時間ガチコミュニティ拡大コンサル(無料・今後もコンサル代0円)」への誘導を目的としたランディングページ。

## 構成

- `index.html` — 12ブロック構成の本体LP
- `thanks.html` — CompleteRegistration ページ
- `assets/`
  - `styles.css` — 全スタイル
  - `main.js` — Pixel/CAPI hook + scroll reveal + sticky CTA + exit intent
  - `images/` — Banana生成 編集写真 + Owner portraits

## ブロック構造

| Block | 内容 |
|-------|------|
| 1 | Hero (h1 + portrait + 実績pill + CTA) |
| 2 | Empathy / 7 checklist |
| 3 | Problem (Era ending) + 2-col with bg image |
| 4 | 3 Step (配る→喜ばれる→広がる) |
| 5 | Method (3章 zigzag) |
| 6 | Testimonials (3 cards) |
| 7 | Owner story (4 Acts, dark) |
| 7b| Track Record (代理店600社/総会員10万人/月最高2億円/3年) |
| 8 | Catalog Peek (LINE誘導) |
| 9 | OOS (Honest Note / 4 cards) |
| 10| FAQ (7 items) |
| 11| Final letter from JUN + No-fee promise + CTA |
| 12| Footer accordion (5 sections) |

## 主要メッセージ

- 「あなたのコミュニティに、福利厚生はありますか？」 (Hero 感情フック)
- 「JUNが無料で1時間ガチコンサル」 (主CTA、btn-oneline)
- 「今後も一切コンサル代はとりません」 (No-fee 約束)
- コンサル topic: 福利厚生 / メンバー定着 / LINE運用 / 紹介設計 / 退会率削減

## デプロイ

Static hosting (Netlify/Vercel/Cloudflare Pages) でリポ root をビルドルートに設定するだけで動作。
ビルド step 不要 (Pure HTML + CSS + JS + Tailwind CDN)。

## 残作業 (オーナー側)

- [ ] `{PIXEL_ID}` placeholder の差し替え (4箇所)
- [ ] testimonial-1/2/3 + owner-portrait の本物写真への差し替え
- [ ] 特商法表記の placeholder 差し替え (Block 12)
- [ ] `/privacy`, `/terms`, `/tokushoho`, `/contact` 各リンク先ページの整備
- [ ] CAPI endpoint の本番接続 (現状は console.debug)
- [ ] `https://line.me/R/` を実LINE誘導URLに差し替え
- [ ] OG画像 (1200x630) の差し替え (現状 owner-portrait.jpg)

## ブランド情報

- 法人: 合同会社リバイラル (代表 坂本純一)
- サービス名: クローズドASP運営事務局
- 公開名 (LP表示): JUN
- 〒150-0002 東京都渋谷区渋谷2-19-15 宮益坂ビルディング609
- TEL: 050-3593-7239 / Email: info@revirall.jp
- 公式: https://revirall.jp/
