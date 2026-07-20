# One QR, Every Wallet?

**Viability memo — qr-code-generator**

Prepared for Nigel · 20 Jul 2026 · Scope: current repo + market/regulatory scan

> **Verdict: Conditional go — narrow the scope.** The full multi-gateway vision is not a coding project.

---

## 1. The question you asked this morning

Can one scannable object settle a payment through Alipay, WeChat Pay, LINE Pay, UPI and a card network, so a traveller pays with whatever app they already have? Short answer: **yes, technically — and it already exists** — but not in a form this repo, or any client-side web app, can produce.

### What's technically real

EMVCo's Merchant Presented Mode (MPM) spec lets one QR carry several "merchant account information" templates side by side — one per network. The customer's app reads the whole payload, picks out the template it recognises, and ignores the rest. Singapore proved this at national scale in 2018 with **SGQR**, folding 27 separate wallet QR codes into one sticker.

### It's already live for exactly your scenario

**Thailand ↔ China, since 30 Oct 2025:** Chinese travellers scan an ordinary Thai PromptPay QR with Alipay, WeChat Pay, or UnionPay in their own app — no separate Chinese merchant QR needed. The Bank of Thailand linked its national PromptPay rail directly to Ant International (Alipay) and Tenpay (WeChat) on the back end.

### The catch

The interoperability happens at the **scheme and bank layer** — PromptPay's operator (NITMX) and Alipay/WeChat settle between themselves. The merchant's QR doesn't get cleverer; the pipes behind it do. To reach the same result yourself you'd need a real merchant ID issued by a **licensed acquirer** for each network — providers like Citcon, Soft Space, 2C2P, or Airwallex already sell exactly this as "accept Alipay/WeChat/UPI through one integration." A generator that draws a nicer QR code has no way to fabricate a merchant ID that Alipay's servers will actually honour.

---

## 2. What's actually in the repo

Honest inventory. Two of five payment/data QR types are shipped and solid; two are orphaned stubs that don't compile; the payment form's "platforms" are single-network deep links wearing a multi-platform selector.

| Component | Status | Note |
|---|---|---|
| `QRForm` (vCard) | ✅ Working | Plain data encoding — no backend needed, no gaps. |
| `QRFormWiFi` | ✅ Working | Solid: validation, show/hide password, encryption modes. |
| `QRFormPayment` | ⚠️ Working, but narrower than it looks | Each "platform" is one hardcoded deep-link format (`paypal.me/…`, `upi://pay`, a Stripe checkout link, `bitcoin:`/`ethereum:`). Real, scannable — but single-network per code, same as the multi-select suggests it isn't. |
| `QRFormSEPA` | ❌ Broken, unused | No imports (`useState`, `QRPreview` missing), JSX is a comment placeholder, not referenced by any page. `sepa://` also isn't a real standard — actual SEPA QR is EPC069-12 ("Girocode"), a fixed-format text block, not a URI scheme. |
| `QRFormCrypto` | ❌ Broken, unused | Same missing-imports issue; not imported by any page. |
| `affiliate.ts` / `seo.ts` | ⚠️ Scaffolding, unused | Referral-link and SEO-metadata helpers exist but nothing calls them yet — this is the one thread already pointed at a monetizable, buildable model (see 4A). |

---

## 3. Why "generate the universal QR" isn't a coding problem

Every network in your list — Alipay, WeChat Pay, LINE Pay, UPI, PromptPay — will only settle a payment against a merchant identifier *it issued*. Getting one means an acquiring relationship: KYC on the business, a settlement bank account, usually a local entity or a licensed overseas acquirer standing in for one. None of that is something a QR-styling tool can shortcut, no matter how well the app renders the code.

> Concretely: a merchant in Canada wanting to accept Alipay today goes through an authorized acquirer (e.g. Citcon, the largest in North America) or a reseller of one — not a QR generator. The QR is the last, easiest step; the acquiring relationship is the actual product.

That reframes the ambitious version of your idea: it's a **regulated payments/fintech business** (or a reseller of one), not a Next.js feature.

---

## 4. Three roads forward

### A. QR utility + content/affiliate site
*Effort: low · Differentiation: low · Ships: weeks*

Fix the broken components, keep the polish (styling, logos, WiFi/vCard/payment-link generation), and lean on the `affiliate.ts`/`seo.ts` scaffolding already sitting in the repo: earn via referral links to real PSPs/wallets rather than touching money yourself. Crowded market (dozens of free QR generators exist) — viability rests on SEO and content, not the payment angle.

### B. "Bring your own merchant ID" multi-code kit
*Effort: moderate · Differentiation: real · Ships: 2–4 weeks*

Merchant pastes IDs they already hold — PayNow/PromptPay number, UPI VPA, PayPal.me handle, an Alipay/WeChat QR image they were issued — tool lays them out as one printable poster or a tab-selectable digital display for the counter. No acquiring relationship required from you; you're formatting, not processing. Genuinely useful for a market stall or small guesthouse in a high-tourist area, and honestly scoped to what a website can do.

### C. Integrate an existing licensed aggregator
*Effort: high · Differentiation: closest to your original idea · Ships: months, needs a partner*

Wrap an API from a provider that already holds the acquiring relationships (Citcon, Soft Space, dtcpay, 2C2P) so their real EMVCo MPM multi-scheme QR renders through your product. This is the version that matches "one object, every gateway" — but it's a business-development and compliance track (partner onboarding, revenue share, possibly your own KYC as a reseller) before it's a coding track.

---

## 5. Recommendation

Don't spend more time chasing a self-service "universal payment QR" inside this codebase — that exact capability already shipped, at the Bank of Thailand/Ant/Tenpay level, three months ago, and it required central-bank-grade plumbing, not better QR styling. Building toward it here would be re-implementing a settlement network as a side project.

Two paths are actually sized right for where this repo is today:

- Ship **Road A** now — it's mostly cleanup of what exists, and the monetization hooks (`affiliate.ts`, `seo.ts`) are already half-built.
- If the travel-payment angle is the part you actually care about, build **Road B** as the flagship feature: real utility for SME/market-stall merchants, no fintech license needed, and it's the most honest version of "one scannable object, several apps" achievable from a browser.
- Only pursue **Road C** if you're willing to treat this as a fintech-adjacent business (partner conversations, compliance, revenue-share terms) rather than a side project — worth a scoping call with one aggregator (Citcon or Soft Space) before committing engineering time.

---

## Sources

- [EMVCo — The What, Why and How of EMV QR Codes](https://www.emvco.com/knowledge-hub/the-what-why-and-how-of-emv-qr-codes/)
- [MAS — Singapore Introduces World's First Unified Payment QR Code (SGQR)](https://www.mas.gov.sg/news/media-releases/2018/singapore-introduces-worlds-first-unified-payment-qr-code)
- [Bank of Thailand — Launch of Cross-border QR Payment Linkage, Thailand–China](https://www.bot.or.th/en/news-and-media/news/news-20251030.html)
- [The Thaiger — Chinese tourists can now use Alipay, WeChat Pay to scan Thai QR codes](https://thethaiger.com/guides/finance/chinese-tourists-can-now-use-alipay-wechat-pay-to-scan-thai-qr-codes-for-payments)
- [Shift4 / Citcon — Alipay and WeChat Pay acceptance for North American merchants](https://www.shift4.com/news/shift4-payments-announces-availability-of-alipay-and-wechat-pay-acceptance-for-north-american-merchans)
- [How businesses can accept Alipay and WeChat Pay in the UK](https://www.mobiletransaction.org/how-to-accept-alipay-wechat-pay-in-uk/)
