# CrossX Arbitrage Scanner

A static, manual-trading spot arbitrage dashboard for Binance, MEXC, WEEX and Bitget. It compares public best bid/ask quotes for USDT pairs and shows cross-exchange spreads at or above the configured threshold (default 1%).

## Run locally
Open `index.html` in a modern browser with an internet connection. If the browser blocks direct exchange API requests, deploy through GitHub Pages or use a local static server. Some networks/browsers may still restrict exchange APIs through CORS.

## Deploy on GitHub Pages
1. Create a public GitHub repository, e.g. `crossx-arbitrage`.
2. Upload `index.html` and `README.md` to the repository root (not inside another folder).
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
5. Open `https://YOUR-USERNAME.github.io/crossx-arbitrage/` after GitHub finishes publishing.

## Notes
- Public market data only; no API keys, order placement, or withdrawal permissions.
- Spread is calculated from lowest ask to highest bid, not last-traded prices.
- Estimated net subtracts the configured fee on both sides. It excludes slippage, depth impact, withdrawal/network costs and transfer delays.
- A >1% displayed spread is only a signal to investigate, not guaranteed executable profit. Check liquidity, order-book depth, deposit/withdrawal availability and matching networks manually.
- Exchange APIs may be blocked by CORS, rate limits, regional restrictions or temporary outages. A static GitHub Pages site cannot control those restrictions; the status panel reports unavailable feeds.
