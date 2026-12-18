# Creator Fee, Tax, Seller & Delivery Calculators

[![Live demo — GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-1e7a58?style=for-the-badge)](https://pixelnotestudio.github.io/seller-delivery-calculators/)
[![itch.io — Calculator #1](https://img.shields.io/badge/itch.io-Seller%20%26%20Freelancer%20Calculator-fa5c5c?style=for-the-badge)](https://pixelnotestudio.itch.io/seller-margin-freelancer-calculator)
[![itch.io — Calculator #2](https://img.shields.io/badge/itch.io-Delivery%20App%20Fee%20Calculator-fa5c5c?style=for-the-badge)](https://pixelnotestudio.itch.io/delivery-app-fee-calculator)
[![itch.io — Calculator #3](https://img.shields.io/badge/itch.io-VAT%20%26%20Income%20Tax%20Estimator-fa5c5c?style=for-the-badge)](https://pixelnotestudio.itch.io/tax-vat-freelancer-calculator)
[![itch.io — Calculator #4](https://img.shields.io/badge/itch.io-Creator%20Fee%20%26%20Profit%20Calculator-fa5c5c?style=for-the-badge)](https://pixelnotestudio.itch.io/creator-fee-profit-calculator)
[![Gumroad — Excel & Notion $7–$9](https://img.shields.io/badge/Gumroad-Excel%20%26%20Notion%20%247--%249-ff90e8?style=for-the-badge)](https://pixelnotestudio.gumroad.com)
[![Ko-fi Shop — $4.99–$9](https://img.shields.io/badge/Ko--fi%20Shop-templates%20%244.99--%249-ff5e5b?style=for-the-badge)](https://ko-fi.com/pixelnotestudio/shop)

Four free, single-file HTML calculators: creator fees and net profit for Gumroad, Etsy, Payhip, Ko-fi, Stripe and PayPal — plus Korean VAT (general & simplified), 3.3% freelancer income tax and estimated refund, platform fees, withholding tax, delivery-app commissions and break-even math. No sign-up, no tracking, no dependencies: open the file in any browser, or use the hosted versions below.

## ▶ Live calculators

| # | Calculator | GitHub Pages | itch.io | Source |
|---|---|---|---|---|
| 1 | **Seller Margin & Freelancer Take-Home Calculator** — Naver Smart Store / Coupang platform fees, VAT-included price, net margin, break-even ROAS, target-margin price, plus Korean freelancer 3.3% withholding and 10% VAT invoicing | [Open](https://pixelnotestudio.github.io/seller-delivery-calculators/seller-margin-calculator/) | [itch.io](https://pixelnotestudio.itch.io/seller-margin-freelancer-calculator) | [`seller-margin-calculator/index.html`](seller-margin-calculator/index.html) |
| 2 | **Delivery App Fee & Owner Take-Home Calculator** — Baemin / Coupang Eats / Yogiyo commission plans, card payment fees, owner-paid delivery fee, VAT, break-even order amount, per-order payout and monthly order targets | [Open](https://pixelnotestudio.github.io/seller-delivery-calculators/delivery-fee-calculator/) | [itch.io](https://pixelnotestudio.itch.io/delivery-app-fee-calculator) | [`delivery-fee-calculator/index.html`](delivery-fee-calculator/index.html) |
| 3 | **2027 VAT & Freelancer Income Tax Estimator** — general VAT (sales VAT − purchase VAT, refund), simplified VAT (industry value-added rate 15–40%, 0.5% purchase credit, exemption / conversion checks), and 3.3% freelancer comprehensive income tax (simplified expense rate presets, basic deduction, 6–45% brackets, standard credit, local income tax, estimated refund) | [Open](https://pixelnotestudio.github.io/seller-delivery-calculators/tax-calculator/) | [itch.io](https://pixelnotestudio.itch.io/tax-vat-freelancer-calculator) | [`tax-calculator/index.html`](tax-calculator/index.html) |
| 4 | **2027 Creator Fee & Profit Calculator** (English) — Gumroad (10% + $0.50 direct, 30% Discover), Etsy (6.5% + $0.20 listing + Etsy Payments by country), Payhip (Free 5% / Plus 2% / Pro 0%), Ko-fi (Shop 5% / tips 0%), Stripe 2.9% + $0.30 and PayPal 3.49% + $0.49; net profit per sale, full fee breakdown, price for a target profit, all-platform comparison | [Open](https://pixelnotestudio.github.io/seller-delivery-calculators/creator-fee-calculator/) | [itch.io](https://pixelnotestudio.itch.io/creator-fee-profit-calculator) | [`creator-fee-calculator/index.html`](creator-fee-calculator/index.html) |

> Calculators 1–3 are in Korean because the rates and tax rules are for the Korean market (Naver Smart Store, Coupang, Baemin, Coupang Eats, Yogiyo, Korean VAT and 3.3% withholding). Calculator 4 is in English for global creator platforms. The code is plain HTML/CSS/JS and easy to translate.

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

### 3. 2027 VAT & Freelancer Income Tax Estimator

**Tab 1 — VAT (general / simplified taxpayer)**
- General: sales amount (VAT-included or VAT-exclusive toggle) → supply price and output VAT (10%) → subtract purchase VAT (tax invoices, card slips) → VAT payable or estimated refund
- Simplified: annual supply amount → choose the industry value-added rate (15% retail/food, 20% manufacturing/agriculture, 25% lodging, 30% construction/transport/IT/other services, 40% professional/real-estate) → `output VAT = supply amount × value-added rate × 10%` → subtract purchase credit (`purchase supply amount × 0.5%`) → VAT payable
- Checks: simplified taxpayers are exempt from payment below ₩48M annual supply amount (filing still required) and convert to general taxation from July 1 if ₩104M or more; no refund for simplified taxpayers
- Math: general `VAT = supply × 10% − purchase VAT`; simplified `VAT = supply × rate × 10% − purchase × 0.5%` (VAT Act art. 63, Enforcement Decree art. 111)

**Tab 2 — 3.3% freelancer comprehensive income tax & refund**
- Inputs: annual gross income, industry preset (18 occupations, 2025 Korean NTS simplified expense rates: computer programmer 64.1% / excess 49.7%, writer 58.7% / 42.2%, 1-person media creator 64.1% / 49.7%, instructor 61.7% / 46.4%, visual designer 78.8%, etc.), dependents (₩1.5M each), standard tax credit ₩70,000
- Math: `business income = gross − (gross × simplified expense rate)` → `− basic deduction (₩1.5M per person) = tax base` → `× 6–45% bracket − progressive deduction = output tax` → `− standard credit = national tax` → `+ local income tax 10% = total tax` → `− 3.3% withholding paid (3% income tax + 0.3% local)` → estimated refund or extra payment
- Warnings when gross income reaches ₩36M (simplified rate eligibility depends on prior-year income) or ₩75M (bookkeeping / standard expense rate required)

### 4. 2027 Creator Fee & Profit Calculator (English)

- Platforms: Gumroad direct (10% + $0.50 + Stripe/PayPal), Gumroad Discover (30% flat, processing included), Etsy (6.5% transaction + $0.20 listing + Etsy Payments processing by bank country: US 3% + $0.25, South Korea 6.5% + $0.30, UK, EU, Canada, Australia, other), Payhip Free 5% / Plus 2% ($29/mo) / Pro 0% ($99/mo), Ko-fi Shop 5% / one-time tips 0%, own-site Stripe and PayPal — all rates editable
- Inputs: sale price, product cost, other per-sale cost, monthly orders (to spread monthly plan fees), target net profit per sale, Stripe / PayPal processor switch, international +1.5% toggle, Etsy bank country
- Outputs: net profit per sale and margin, total fees and effective fee rate, net payout, price needed for the target profit (reverse-solved), fee breakdown bar and rows, monthly profit, comparison of 10 platform options at your price, and the published 2026–2027 rate table
- Math: `fees = price × (platform% + processing%) + platform fixed + listing + processing fixed + monthly fee ÷ monthly orders`;
  `net profit = price − fees − product cost − other cost`;
  `price for target = ceil((target + product cost + other cost + fixed fees) ÷ (1 − (platform% + processing%) ÷ 100))`
- Sources: Gumroad pricing & help centre, Etsy Help, Payhip pricing, Ko-fi Help, Stripe pricing, PayPal merchant fees (read December 2026, US rates)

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
tax-calculator/index.html
creator-fee-calculator/index.html
```

Or embed one in an iframe:

```html
<iframe src="https://pixelnotestudio.github.io/seller-delivery-calculators/tax-calculator/" width="800" height="720" style="border:0" loading="lazy"></iframe>
```

## Repo layout

```
index.html                        landing page (links to all calculators + store links)
seller-margin-calculator/
  index.html                      calculator #1 — seller margin + freelancer take-home
delivery-fee-calculator/
  index.html                      calculator #2 — delivery-app fees + owner take-home
tax-calculator/
  index.html                      calculator #3 — VAT (general/simplified) + 3.3% freelancer income tax & refund
creator-fee-calculator/
  index.html                      calculator #4 — creator fees & net profit (Gumroad, Etsy, Payhip, Ko-fi, Stripe, PayPal)
LICENSE                           MIT
```

## License

Code is released under the [MIT License](LICENSE). The PixelNoteStudio name and the paid products it links to belong to PixelNoteStudio.

---

Made by [PixelNoteStudio](https://pixelnotestudio.itch.io) — independent studio making Notion templates, Excel trackers, icon packs and free web tools for freelancers and small sellers.
