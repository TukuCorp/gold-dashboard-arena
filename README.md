# gold-dashboard-arena

Vietnam market dashboard for SJC gold, the black-market USD/VND rate, Bitcoin, the VN30 index, land prices and gasoline. Python collectors write a single `data.json`; a static Firebase site renders it and a GitHub Actions job refreshes the file every 30 minutes. A Rich terminal dashboard remains for local use.

```mermaid
flowchart LR
    SJC["DOJI XML API"] --> Repo
    FX["chogia.vn"] --> Repo
    BTC["CoinMarketCap<br/>CoinGecko history"] --> Repo
    VN30["Vietstock<br/>VPS TradingView history"] --> Repo
    Land["Land price sources"] --> Repo
    Fuel["PVOIL and gasoline sources"] --> Repo
    Repo["src/gold_dashboard/repositories"] --> Data["DashboardData"]
    Data --> Gen["generate_data.py"]
    Gen --> JSON["public/data.json"]
    Actions["GitHub Actions cron<br/>every 30 minutes"] --> Gen
    JSON --> FB["Firebase Hosting"]
    Data --> Term["Rich terminal dashboard"]
    Store[".cache/history.json"] <--> Repo
```

## Data sources

| Asset | Primary source | History |
|---|---|---|
| SJC gold | DOJI XML API | webgia.com, chogia.vn fallback, local store seeded from verified news prices |
| USD/VND | chogia.vn AJAX JSON (black market) | chogia.vn, local store seeded from verified rates |
| Bitcoin | CoinMarketCap | CoinGecko market chart, local store seeded from verified BTC/VND prices |
| VN30 | Vietstock | VPS TradingView API (1W, 1M, 1Y, 3Y) |
| Land | Land price sources | Local history store |
| Gasoline | PVOIL with fallback source | Seeded historical series |

Each collector is independent. One source failing does not stop the others, and the cache decorator returns the last known value when a source is unavailable.

## Repository layout

| Path | Contents |
|---|---|
| `src/gold_dashboard/repositories/` | One collector per asset |
| `src/gold_dashboard/generate_data.py` | Fetches all assets, appends history, writes `public/data.json` |
| `src/gold_dashboard/main.py` | Rich terminal dashboard, 10-minute refresh loop |
| `src/gold_dashboard/models.py` | Dataclasses for market data |
| `src/gold_dashboard/utils.py` | Number sanitising for Vietnamese and international formats, caching |
| `src/gold_dashboard/history_store.py` | `.cache/history.json` snapshot store |
| `public/` | `index.html`, `styles.css`, `app.js` and the generated `data.json` |
| `tests/` | Parser, repository, history and generation tests |
| `.github/workflows/update-dashboard.yml` | Scheduled refresh and deploy |
| `firebase.json` | Hosting config and cache headers |
| `README_DEPLOYMENT.md` | Step-by-step Firebase setup |

## Local use

```bash
pip install -r requirements.txt

# Generate public/data.json once
gold-generate

# Rich terminal dashboard
gold-dashboard

# Tests
pytest
```

The web page reads `public/data.json`; open it through a local server rather than `file://`:

```bash
python -m http.server 8000 --directory public
```

## Deploy

The scheduled workflow runs `gold-generate` and deploys with the Firebase CLI. For a manual deploy:

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

Set the Firebase project in `.firebaserc` first. `README_DEPLOYMENT.md` covers project creation, the service account used by Actions, and the cache headers for `data.json`.

## Notes

- Vietnam uses `.` for thousands and `,` for decimals. `utils.py` accepts both Vietnamese and international formats before casting.
- SJC gold carries a premium over world spot, so world-price APIs are not a substitute for the local quote.
- Bank USD/VND rates differ from the black-market rate; the dashboard tracks the latter unless a bank rate is requested.
- Generated `public/data.json` and the local history store are build artifacts, not source.
