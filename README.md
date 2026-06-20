# ApexWealth — Portfolio Management

A full-stack portfolio management app with Flask + yfinance backend and a dark, premium UI.

## Features
- **Login/Signup** with session management, change password
- **Dashboard** — Stock holdings count, gainers/losers today, top gainer/loser, avg portfolio change
- **Portfolio** — Total invested, current value, unrealised P&L, return %, holdings count
  - **Holdings Tab** — Add/Edit/Sell positions, live LTP from NSE via yfinance
  - **Asset Allocation** — Industry/stock donut charts, invested vs value bar, P&L by stock
  - **Performance Report** — Completed trades history, cumulative P&L chart, win rate
- **Watchlist** — Track stocks with live prices
- **Analysis** — Price chart, volume, daily returns for any NSE stock
- **Markets** — NIFTY 50, SENSEX, NIFTY BANK indices + top gainers/losers

## Tech Stack
- **Backend:** Flask + yfinance (NSE live data via `.NS` suffix)
- **Frontend:** Vanilla HTML/CSS/JS + Chart.js
- **Storage:** Neon PostgreSQL on Vercel via `DATABASE_URL`; JSON fallback for local development
- **Stock Universe:** 2388 NSE equities (from EQUITY_completed_with_Industry.csv)

## Local Development

```bash
pip install -r requirements.txt
cd api
python index.py
# Open http://localhost:5000
```

## Vercel Deployment

1. Install Vercel CLI: `npm i -g vercel`
2. From project root: `vercel`
3. Follow prompts — it auto-detects Python backend + static frontend

### Notes for Vercel + Neon persistence
- Vercel serverless files are temporary, so this build uses Neon PostgreSQL when `DATABASE_URL` is configured.
- Create a free Neon database and add the pooled connection string in Vercel Environment Variables:
  `DATABASE_URL=postgresql://USER:PASSWORD@HOST.neon.tech/DBNAME?sslmode=require`
- Tables are created automatically on first API request.
- Test storage after deploy: `/api/health/storage`
- Local development still uses JSON fallback if `DATABASE_URL` is not set.

## Project Structure
```
apexwealth/
├── index.html          # Full frontend SPA
├── vercel.json         # Vercel deployment config
├── requirements.txt    # Python dependencies
├── api/
│   └── index.py        # Flask API (all endpoints)
├── static/
│   └── tickers.json    # 2388 NSE tickers with industry
└── data/               # Auto-created, stores JSON data
    ├── users.json
    ├── portfolios.json
    ├── watchlists.json
    └── trades.json
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/signup | Create account |
| POST | /api/login | Login |
| POST | /api/change-password | Change password |
| GET | /api/holdings/:uid | Get holdings with live prices |
| POST | /api/holdings/:uid | Add holding |
| PUT | /api/holdings/:uid/:id | Edit holding |
| DELETE | /api/holdings/:uid/:id | Delete holding |
| POST | /api/sell/:uid/:id | Sell holding (records trade) |
| GET | /api/watchlist/:uid | Get watchlist |
| POST | /api/watchlist/:uid | Add to watchlist |
| DELETE | /api/watchlist/:uid/:symbol | Remove from watchlist |
| GET | /api/trades/:uid | Get trade history |
| GET | /api/quote/:symbol | Get live quote |
| GET | /api/market/indices | NIFTY/SENSEX indices |
| GET | /api/market/top-movers | Top gainers/losers |
| GET | /api/chart/:symbol?period=1mo | Historical OHLCV data |

## Admin Page

Open the admin panel after deployment at:

```text
https://your-app.vercel.app/Admin
```

Default super user login:

```text
UID: superuser
Password: June021999
```

The Admin panel includes a **Create Members** tab with:

- Create New User: User Name, Password
- Managing User Accounts: search, list users, edit password/user name, delete user

Passwords are stored as SHA-256 hashes for app compatibility and are shown as masked values in the Admin table. Use the edit icon to reset a user password.

## Zerodha Kite Execution Layer

This package adds Zerodha Kite as a broker execution and sync layer without replacing Apex manual portfolio logic.

### Environment variables
Set these in Vercel Project Settings → Environment Variables:

```env
KITE_ENABLED=true
KITE_API_KEY=your_kite_api_key
KITE_API_SECRET=your_kite_api_secret
KITE_REDIRECT_URL=https://your-vercel-domain.vercel.app/api/kite/callback
KITE_LIVE_TRADING=false
```

Keep `KITE_LIVE_TRADING=false` while testing login/status/sync. Change it to `true` only when you are ready to place real CNC equity orders.

### Kite app redirect URL
In the Zerodha developer console, set the redirect URL to:

```text
https://your-vercel-domain.vercel.app/api/kite/callback
```

### Supported broker actions
- Connect/disconnect Zerodha session
- View Kite connection status in Portfolio → Add Position
- Sync current Zerodha holdings into Apex holdings
- Place BUY CNC LIMIT orders from the Add Position form
- Place SELL CNC LIMIT orders from the Sell modal
- Log all Kite order attempts into `kite_orders`
- Update Apex holdings/trade history only when Kite order status is `COMPLETE`

### Safety design
- Manual Add/Sell remains available separately.
- Zerodha buttons require explicit browser confirmation.
- Only NSE CNC equity MARKET/LIMIT backend logic is enabled; the UI uses LIMIT orders.
- Apex is not updated for `OPEN`, `REJECTED`, `CANCELLED`, or `FAILED` broker states.
- Pending Kite orders can be reconciled using `/api/kite/order/sync/:user_id/:order_id`.
