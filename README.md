# The Cybernetics Validator Dashboard

Static, zero-backend dashboard for The Cybernetics validator across six Cosmos networks, with in-page staking.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white)
![Cosmos](https://img.shields.io/badge/Cosmos_SDK-2E3148)
![Keplr](https://img.shields.io/badge/Keplr_%2F_Leap-2E3148)
![Playwright](https://img.shields.io/badge/Playwright_(tests)-2EAD33?logo=playwright&logoColor=white)

Networks: Cosmos Hub, Nolus, Osmosis, Juno, Chihuahua and Dymension.

## Features

- **Stake and rewards:** total stake, estimated daily staker and operator rewards, 90 days of history.
- **Flows:** delegations, undelegations and redelegations, with counterparty validator names.
- **Activity:** governance votes, unbonding completion dates, uptime grid of the last 50 blocks, uptime %.
- **In-page staking:** connect Keplr or Leap, see your balance, sign and broadcast a delegation. Ledger and Ethermint keys (Dymension) work. On phones without an extension it opens the page in the Keplr app.
- **No load on public nodes:** a snapshot is built every 15 minutes and served as one static file, so visitors make no chain API calls.
- **Shareable state:** the view lives in the URL hash, for example `#view=inflows&chain=osmosis&day=2026-11-02`.

## How it works

```
server (cosmos-apr-api), every 15 min       GitHub Actions, every 15 min        visitors
scripts/snapshot.mjs ──► /scraper/snapshot ──► data/snapshot.json ──► index.html
```

The snapshot generator in this repo runs on the server behind [`cosmos-apr-api`](https://github.com/tonyler/cosmos-apr-api), which also records daily APRs and token prices. GitHub Actions downloads that one snapshot, validates it, and deploys the site to GitHub Pages. Malformed or stale snapshots are refused, so the published page never goes blank.

Without a snapshot, the page reads the chains itself (slower, same result).

## Getting started

```bash
git clone https://github.com/tonyler/cybernetics-dashboard.git
cd cybernetics-dashboard
node scripts/snapshot.mjs        # optional: writes data/snapshot.json
python3 -m http.server 8000      # open http://localhost:8000
```

### Publish on GitHub Pages

1. Settings → Pages → Source: **GitHub Actions**.
2. Push to `main`, or run the *Snapshot and deploy* workflow by hand. The site then redeploys every 15 minutes.

GitHub pauses scheduled workflows after 60 days without repository activity. Re-enable it under Actions if that happens.

## Configuration

`config.js` is the only file to edit: validator identity and the list of networks. Each network is named by its chain-registry name. Set `valoper` to pin the validator address, otherwise it is found by Keybase identity or moniker. A network where the validator can't be found is hidden.

Optional environment variables for the snapshot job:

| Variable | Purpose |
|---|---|
| `SNAPSHOT_API_URL` | Where to download the server-built snapshot |
| `APR_COLLECTOR_URL` | Override the APR collector URL |
| `COINGECKO_API_KEY` | Higher CoinGecko limits (repository secret) |
| `NUMIA_API_KEY` | Higher Numia limits for Osmosis APR (repository secret) |
| `SITE_URL`, `API_BASE`, `OUT` | Site address, API base and output path |

## Where the numbers come from

| Shown | Source |
|---|---|
| Total staked | Validator `tokens` from chain REST, times USD price |
| Prices | `cosmos-apr-api`, which batches CoinGecko prices every 10 minutes and keeps daily history |
| APR | Osmosis: Numia. Nolus: official Nolus governance APR API. Others: cosmos.directory. Staking Explorer is the fallback for Osmosis and Nolus. Shown net of validator commission |
| Rewards per day | Estimated: stake × gross APR ÷ 365, split by commission, valued at that day's price |
| Flows | On-chain `delegate`, `unbond` and `redelegate` events |
| Votes | `proposal_vote` events from the validator account |
| Uptime | Last 50 block commits, and `missed_blocks_counter` over `signed_blocks_window` |

### Known limits

- History covers 90 days by default and is limited by what public nodes keep indexed.
- Rewards are estimates from chain-wide APR, not measured withdrawals. Days before APR tracking started show as gaps, not zero.
- APR never falls back to inflation-only estimates. A verified rate is kept for up to 72 hours, then shown as unavailable.
- A network whose endpoints fail is left out and logged in the console as `[cybernetics]`.

## Tests

```bash
npm install && npm test                                           # encoding test against CosmJS
node --test tests/provider-apr.test.mjs tests/remote-apr.test.mjs
pip install playwright && playwright install chromium
python3 tests/snapshot_test.py                                    # snapshot to site, zero visitor chain calls
python3 tests/e2e.py                                              # fallback mode against mocked chain APIs
```

## Project structure

| Path | What it is |
|---|---|
| `config.js` | Validator identity and networks |
| `data.js` | Fetches public Cosmos data and shapes it into `{ chains, events, daily }` |
| `wallet.js` | Keplr and Leap staking: build, sign, broadcast |
| `index.html` | UI: markup, styles, rendering, state |
| `scripts/` | Snapshot job, snapshot download, APR providers |
| `.github/workflows/snapshot.yml` | 15-minute snapshot and deploy |
| `assets/` | Brand mark, wordmark, network icons |
| `tests/` | Node and Python tests |

For agents and debugging: `cybernetics.state`, `cybernetics.set(key, value)` and `cybernetics.data` in the browser console expose everything rendered.

## License

No license file yet. All rights reserved by the author.
