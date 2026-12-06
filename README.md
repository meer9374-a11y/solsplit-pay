# SolSplitPay — Jargon-Free Solana Group Bill Splitter & Solana Pay Blink Generator

> **Live Consumer App:** https://meer9374-a11y.github.io/solsplit-pay/  
> **Track:** CoinGecko × Superteam Long Tail Hackathon — *Consumer Apps with CoinGecko Data*  
> **Market Data Attribution:** All cryptocurrency & multi-currency FX rates are **Powered by [CoinGecko API](https://www.coingecko.com/en/api)**.

SolSplitPay turns splitting group dinners, travel Airbnbs, and shared subscriptions into a 5-second scan-to-pay experience on Solana. Enter any bill in **USD, KRW, EUR, JPY, or GBP**, lock live CoinGecko rates into **SOL, USDC, JUP, or BONK**, and share an instant **Solana Pay QR code** or **Solana Blink URL**.

---

## Screenshots

### 1. Live Group Dinner Split & Solana Pay QR Generator
![SolSplitPay Overview](./solsplit_overview.png)

### 2. Multi-Currency FX Split (KRW / EUR -> USDC & JUP)
![SolSplitPay Multi-Currency](./solsplit_krw_split.png)

---

## How CoinGecko API Is Used

1. **Multi-Currency Spot & FX Engine (`/api/v3/simple/price`):**
   - Queries `ids=solana,usd-coin,jupiter-exchange-solana,bonk` across `vs_currencies=usd,krw,eur,jpy,gbp` with `include_24hr_change=true`.
   - Converts real-world group receipts (e.g., `₩420,000 KRW` Airbnb or `$148 USD` dinner) directly into exact per-person SPL/SOL token shares without manual FX math.
2. **Smart 60-Second Client Caching & Volatility Cushion:**
   - Caches responses in `localStorage` (`solsplit_cg_prices_v1`, 60s TTL) to stay well within free-tier rate limits and allows hosts to add an optional 1% 24h volatility cushion on volatile assets.
3. **Attribution:**
   - Displays prominent **"Market Data Powered by CoinGecko API"** badges and live hyperlinks (`https://www.coingecko.com`) in both the header ticker bar, conversion breakdown, and footer.

---

## How Solana Is Used

1. **Standards-Compliant Solana Pay URI & QR Generation:**
   - Encodes native SOL and SPL token (`USDC`, `JUP`, `BONK` mints) payment requests using official `solana:<recipient>?amount=...&spl-token=...&label=SolSplitPay&message=...` URIs for 1-scan settlement in Phantom, Solflare, and Backpack.
2. **Browser Wallet Connect & Intent Signing (`window.solana`):**
   - Connects Phantom / Solflare to auto-populate the host's recipient wallet or sign split payment intents directly in-browser.
3. **Live Solana Mainnet RPC Settlement Verification + `actions.json`:**
   - Queries `getSignaturesForAddress` on Solana Mainnet (`https://solana-rpc.publicnode.com`) to verify incoming split transfers and exposes `actions.json` + URL-hydrated Blink parameters for 1-click group chat sharing.

---

## Local Setup Steps

Zero build step or secret keys required:

```bash
git clone https://github.com/meer9374-a11y/solsplit-pay.git
cd solsplit-pay
cp .env.example .env
# Serve with any static server (e.g. npx serve or python -m http.server 8080)
npx serve .
```
