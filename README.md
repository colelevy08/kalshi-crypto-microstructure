# Kalshi Crypto Microstructure — sample pack & field report

**38 million Kalshi trade prints. 3 million orderbook snapshots. 472 real-money fills. One uncomfortable measurement: the gap between paper trading and live execution on Kalshi's crypto binary markets is ~4¢ per contract — and it eats exactly the edge most strategies think they have.**

This repo holds the **free sample pack** and the executive summary of the full dataset + report:
**[Get the full dataset + "The 4-Cent Haircut" report →](https://example.com/PRODUCT_LINK)** *(link goes live at launch)*

---

## What's in the sample (`sample/`)

| File | Rows | Contents |
|---|---|---|
| `kalshi_crypto_depth_trades_SAMPLE.csv.gz` | 200,000 | Exchange trade tape: price, size, taker side, block flag |
| `kalshi_crypto_depth_obs_SAMPLE.csv.gz` | ~1 day (2026-08-01) | Orderbook snapshots: top-of-book, depth totals, full ladder JSON |
| `kalshi_live_trades.csv` | 472 | The complete real-money execution record (decision px → fill → fee → settlement → PnL) |
| `kalshi_shadow_trades.csv` | 3,000 | The parallel paper-trading record for live-vs-shadow analysis |

Coverage of the full dataset: **2026-06-30 → 2026-08-15 UTC**, every active 15-minute and 1-hour BTC / ETH / SOL / XRP binary market on Kalshi (thousands of tickers).

Timestamps are unix epoch (float seconds, UTC). Prices are cents. See `sample/README.md` for the column dictionary.

---

## The headline findings (from the full report)

Measured, dated, sample-sized — every claim reproducible from the data:

- **The live-vs-shadow haircut is 3.4–4.2¢/contract** (three independent measurements; n=59–71, |t|≥4.76 on two). The full 1,164-trade paper tape runs +4.93¢/ct (t=3.91) raw → **+0.73¢/ct at the measured haircut**. The paper edge *is* the live friction.
- **Placement drift**: between decision and fill, the ask moved against the bot **+5.4¢ mean / +5¢ median (n=149)**. Gating on a cached quote means gating on a price that no longer exists.
- **Fees consumed 186% of gross PnL** on the full tape (gross +$7.50, fees $13.94 → net −$6.44). Breakeven win rate at a 78¢ ask: **~80%**.
- **The maker path fails on adverse selection, not fees**: join-the-touch backtest −2.5¢ to −12.0¢ per fill at $0 maker fees; a pre-registered 1.03M-fill markout study killed all six candidate cells; entire passive-MM ceiling across 8 cells ≈ **$13.70/day**.
- **Recalibrating the model showed 97% of live trades had negative honest EV** (predicted 0.813 vs realized 0.718; Brier 0.206; Spiegelhalter Z=4.29).
- **Nine market-efficiency tests**: real anomalies exist (favorite-longshot bias; a book-imbalance signal at clustered t=14.5) — **none survive round-trip costs**.
- **Four measurement bugs each manufactured fake edge** larger than most strategies' claimed alpha (one inflated apparent edge by ~10¢/contract on alt markets).

### The honest EV budget

| | Taker | Maker |
|---|---|---|
| Structural cost to overcome | ~2.7¢/ct (fee + half-spread) | ~3¢/ct adverse selection per 120s quote cycle |
| Measured reality tax | +3.4–4.2¢/ct live-vs-shadow | +2.5–12¢/ct queue haircut |
| **Bar a strategy must clear** | **~6¢/ct gross edge** | **~3¢/ct true capture** |

Observed base rate over three months: of ~16 strategy cells and 369 gate configurations, **zero** cleared the post-haircut significance bar at data cutoff.

---

## Why publish this?

Because "my bot's backtest is profitable" and "my bot makes money" are different claims, and the difference on these markets is measurable to the cent. This project measured it with real money, pre-registered the tests, and kept every row.

The full pack — complete dataset (38M prints / 3M snapshots with full ladders / live + shadow records / regime + balance logs), the 20-page report, and a notebook that reproduces every table — is here:

**[Full dataset + report →](https://example.com/PRODUCT_LINK)** — $49 launch price.

## License

- `sample/` data: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) — share freely with attribution, no commercial use, no redistribution of derivatives.
- Full dataset: commercial license, delivered with purchase (no redistribution).
- Report text © 2026. Not investment advice. Prediction-market trading involves risk of loss; this project's own live record is **−$6.44**, which is rather the point.
