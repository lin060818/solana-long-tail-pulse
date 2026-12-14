# Solana Long-Tail Pulse

Built for the CoinGecko x Superteam **Long Tail** hackathon (Analytics, Data & Media track), December 2026.

A lightweight radar for Solana ecosystem long-tail tokens. It pulls CoinGecko market data (price, 24h change, market cap) for SOL, JUP, RAY, PYTH, JTO, BONK, WIF and HNT, and turns the 24h move into a simple 0–100 Pulse Score so non-traders can read the ecosystem at a glance.

## Run
Open `index.html` in any browser, or serve the folder:
```bash
python3 -m http.server 8000
```
For live data, set a free CoinGecko demo API key in the browser console:
```js
localStorage.setItem('CG_KEY','YOUR_DEMO_KEY')
```
Without a key the page shows a clearly-labelled demo fallback.

## Solana usage
The product is built entirely around Solana ecosystem tokens and Solana onchain market data via CoinGecko.

## Stack
Vanilla HTML/CSS/JS, CoinGecko API v3 `coins/markets`.
