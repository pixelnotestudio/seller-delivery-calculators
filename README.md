# Seller & Delivery Fee Calculators

[![Live demo — GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-1e7a58?style=for-the-badge)](https://pixelnotestudio.github.io/seller-delivery-calculators/)
[![itch.io — Calculator #1](https://img.shields.io/badge/itch.io-Seller%20%26%20Freelancer%20Calculator-fa5c5c?style=for-the-badge)](https://pixelnotestudio.itch.io/seller-margin-freelancer-calculator)
[![itch.io — Calculator #2](https://img.shields.io/badge/itch.io-Delivery%20App%20Fee%20Calculator-fa5c5c?style=for-the-badge)](https://pixelnotestudio.itch.io/delivery-app-fee-calculator)
[![Gumroad — Excel & Notion $7–$9](https://img.shields.io/badge/Gumroad-Excel%20%26%20Notion%20%247--%249-ff90e8?style=for-the-badge)](https://pixelnotestudio.gumroad.com)
[![Ko-fi Shop — $4.99–$9](https://img.shields.io/badge/Ko--fi%20Shop-templates%20%244.99--%249-ff5e5b?style=for-the-badge)](https://ko-fi.com/pixelnotestudio/shop)

Two free, single-file HTML calculators for Korean small-business owners, sellers and freelancers — platform fees, VAT, withholding tax, delivery-app commissions and break-even math. No sign-up, no tracking, no dependencies: open the file in any browser, or use the hosted versions below.

## ▶ Live calculators

| # | Calculator | GitHub Pages | itch.io | Source |
|---|---|---|---|---|
| 1 | **Seller Margin & Freelancer Take-Home Calculator** — Naver Smart Store / Coupang platform fees, VAT-included price, net margin, break-even ROAS, target-margin price, plus Korean freelancer 3.3% withholding and 10% VAT invoicing | [Open](https://pixelnotestudio.github.io/seller-delivery-calculators/seller-margin-calculator/) | [itch.io](https://pixelnotestudio.itch.io/seller-margin-freelancer-calculator) | [`seller-margin-calculator/index.html`](seller-margin-calculator/index.html) |
| 2 | **Delivery App Fee & Owner Take-Home Calculator** — Baemin / Coupang Eats / Yogiyo commission plans, card payment fees, owner-paid delivery fee, VAT, break-even order amount, per-order payout and monthly order targets | [Open](https://pixelnotestudio.github.io/seller-delivery-calculators/delivery-fee-calculator/) | [itch.io](https://pixelnotestudio.itch.io/delivery-app-fee-calculator) | [`delivery-fee-calculator/index.html`](delivery-fee-calculator/index.html) |

> The UI is in Korean because the rates and tax rules are for the Korean market (Naver Smart Store, Coupang, Baemin, Coupang Eats, Yogiyo, Korean VAT and 3.3% withholding). The code is plain HTML/CSS/JS and easy to translate.

## What the calculators do

### 1. Seller Margin & Freelancer Take-Home Calculator

**Tab 1 — Seller margin & settlement**
- Platform presets: Naver Smart Store (2%), Coupang (8%), own store (0%) — rate is editable
- Inputs: sale price (VAT included), product cost, seller-paid shipping, packaging, ad cost per unit, target margin %, monthly net-profit goal
- Outputs: net profit and margin per unit, platform fee, profit before ads, break-even ROAS, target-margin price, cost breakdown bar, monthly units needed
- Math: supply price = sale price ÷ 1.1; platform fee = sale price × fee rate;
  recommended price `P = (cost + shipping + packaging + ad) ÷ ((1 − target margin) / 1.1 − fee rate)`

**Tab 2 — Freelancer take-home pay**
- Freelance 3.3% withholding: income tax 3% + local income tax 0.3% → take-home pay and annualized figure
- VAT business mode: supply amount → 10% VAT → invoice total → income excluding VAT

### 2. Delivery App Fee & Owner Take-Home Calculator

- Platforms & plans (Korea, rates published Dec 2026): Baemin (7.8% / 6.8% / 2.0% / store delivery 6.8%), Coupang Eats (7.8% / 6.8% / 2.0% / pickup 6.8%), Yogiyo (9.7% / 8.7% / 7.7% / 4.7%) — all editable
- Inputs: commission rate, card payment fee (1.4% small / 2.0% / 3.0%), owner-paid delivery fee, discount, order amount, ingredients, packaging, ad cost per order, VAT on/off
- Outputs: net payout per order, profit per order, margin %, break-even order amount, orders needed to reach a monthly profit goal, full breakdown table
- Math: `supply = order ÷ 1.1`, `commission = order × rate`, `delivery VAT = (commission + payment fee + delivery fee) × 10%`,
  `net profit = supply − commission − payment fee − delivery fee − discount − ad − cost − packaging`,
  `break-even order = (delivery fee + discount + ad + cost + packaging) ÷ (1/1.1 − commission rate − payment rate)`

Every calculator is a reference tool; actual fees, taxes and payouts depend on your contract and tax rules.

## Full versions (paid — Excel & Notion, $7–$9)

The free web calculators are the funnel; the repeat-use workbooks and Notion templates live on Gumroad and Ko-fi:

| Product | Price | Gumroad | Ko-fi |
|---|---|---|---|
| **2027 Freelancer & Solopreneur Notion OS** — 5 linked databases (clients, projects, tasks, revenue & expenses, meeting notes), VAT & invoice formulas | $9 | [Gumroad](https://pixelnotestudio.gumroad.com/l/notion-freelancer-os) | [Ko-fi](https://ko-fi.com/s/edc1eb5b24) |
| **E-commerce Profit & Inventory Tracker + Seller Margin Pricing Guide** — Excel + printable PDF | $9 | [Gumroad](https://pixelnotestudio.gumroad.com/l/2027margin) | [Ko-fi Shop](https://ko-fi.com/pixelnotestudio/shop) |
| **2027 Budget & Expense Tracker** — Excel + printable PDF | $7 | [Gumroad](https://pixelnotestudio.gumroad.com/l/2027budget) | — |
| **Freelancer Invoice & Payment Tracker** — Excel + printable PDF | $7 | [Gumroad](https://pixelnotestudio.gumroad.com/l/2027invoice) | — |
| **2027 Habit & Routine Tracker** — Excel + printable PDF | $7 | [Gumroad](https://pixelnotestudio.gumroad.com/l/2027habit) | — |
| **2027 Project & Meeting Notes Dashboard** — Excel + printable PDF | $8 | [Gumroad](https://pixelnotestudio.gumroad.com/l/2027project) | — |
| **2027 Minimalist Planner** — 102 pages, A4 + US Letter PDF | $5 | [Gumroad](https://pixelnotestudio.gumroad.com/l/2027planner) | — |
| **Minimal UI & HUD Icon Pack — 72 line icons** (free 16-icon starter on GitHub) | $4.99 | — | [Ko-fi](https://ko-fi.com/s/22220f5e75) · [itch.io](https://pixelnotestudio.itch.io/minimal-ui-hud-icon-pack) |

More from PixelNoteStudio: [itch.io](https://pixelnotestudio.itch.io) · [Gumroad](https://pixelnotestudio.gumroad.com) · [Ko-fi Shop](https://ko-fi.com/pixelnotestudio/shop) · [Payhip](https://payhip.com/PixelNoteStudio)

## Run locally

No build step. Download or clone the repo and open either file:

```
seller-margin-calculator/index.html
delivery-fee-calculator/index.html
```

Or embed one in an iframe:

```html
<iframe src="https://pixelnotestudio.github.io/seller-delivery-calculators/delivery-fee-calculator/" width="800" height="720" style="border:0" loading="lazy"></iframe>
```

## Repo layout

```
index.html                        landing page (links to both calculators + store links)
seller-margin-calculator/
  index.html                      calculator #1 — seller margin + freelancer take-home
delivery-fee-calculator/
  index.html                      calculator #2 — delivery-app fees + owner take-home
LICENSE                           MIT
```

## License

Code is released under the [MIT License](LICENSE). The PixelNoteStudio name and the paid products it links to belong to PixelNoteStudio.

---

Made by [PixelNoteStudio](https://pixelnotestudio.itch.io) — independent studio making Notion templates, Excel trackers, icon packs and free web tools for freelancers and small sellers.
