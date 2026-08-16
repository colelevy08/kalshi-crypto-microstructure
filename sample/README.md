# Sample — Kalshi Crypto Trading Data Product

This directory contains a free evaluation sample of the full data product.
Full product: https://colelevy08.github.io/kalshi-crypto-microstructure/

## Contents

- `kalshi_crypto_depth_trades_SAMPLE.csv.gz` — the **first 200,000 rows** of the
  full depth_trades export (38M+ trade prints on Kalshi BTC/ETH/SOL/XRP markets,
  2026-06-30 → 2026-08-15 UTC). Same schema as the full file.
- `kalshi_crypto_depth_obs_SAMPLE.csv.gz` — **one full UTC day (2026-08-01)** of
  order-book depth snapshots (55,605 rows out of 3M+ in the full file).
  Same schema as the full file.
- `kalshi_live_trades.csv` — **complete** live-bot trade log (472 rows).
- `kalshi_shadow_trades.csv` — **complete** shadow (paper) trade log (3,001 rows).

## Notes

- All CSVs are UTF-8 with a header row; `.gz` files are gzip-compressed.
- NULLs are empty fields. Timestamps are raw unix epoch seconds (UTC).
- Column-by-column documentation: see `SCHEMA.md` in the full product's `data/`
  directory (also included with purchase).
- The full product additionally includes: the complete depth_trades and
  depth_obs exports, live trade lifecycle events, market regime log, balance
  log, shadow trade events, and per-agent signal reliability stats, plus a
  `MANIFEST.txt` with row counts, sizes, and SHA-256 checksums for every file.
