# GoldBot Android PWA

GoldBot is a mobile-friendly Progressive Web App for learning about gold-market indicators and practicing with virtual trades.

## Included
- Indicative XAU/USD spot price from `https://api.gold-api.com/price/XAU` (refreshes about every 30 seconds)
- EMA 9, EMA 21 and RSI 14 indicators
- Price line chart based on observations collected while the app is open
- Manual simulated buy/sell and optional automatic paper trading
- Virtual account, stop-loss/take-profit simulation and local trade history
- PWA manifest and service worker for Android home-screen installation

## Important limitations
- Paper trading only. No broker integration, credentials, deposits, withdrawals or real orders.
- Price feed is indicative, may be delayed/unavailable and is not guaranteed to match a broker.
- The chart is built from live observations collected by this browser session. It is not historical exchange OHLC/candlestick data.
- Demo account data is saved in this browser's local storage. Clearing browser data can erase it.
- The strategy is a coding example, not a recommendation or a promise of profit.

## Publish on GitHub Pages
1. Create a public repository named `goldbot`.
2. Upload the *contents* of this folder to the repository root. `index.html` must be in the root.
3. In repository Settings → Pages, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then Save.
5. Wait for the GitHub Pages URL, usually `https://YOUR-USERNAME.github.io/goldbot/`.

GitHub Pages provides HTTPS. Open the URL in Android Chrome and use the browser menu → **Install app** or **Add to Home screen**.

## Run locally for development
Serve this folder from a local HTTPS host or use a development server. Service workers and PWA install support require HTTPS, except on localhost.
