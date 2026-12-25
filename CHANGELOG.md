# Changelog

## Unreleased

- Recheck MARKET orders against the current price right before submission. The planned reference price can be up to five minutes old, so a price rise could pass the buying-power check and the single-order cap. The order is blocked when the current price cannot be read or is stale.
- Hold the OAuth token during a live order POST. A background read that got a 401 or reached the refresh margin could issue a new token, which invalidates the one the order was using.
- Reconnect the price stream once with a new token when the handshake returns 401.
- Block further orders for the same symbol and side after an order whose result is unknown, until the program is restarted. A new ticket has a new client order ID when the reference price moved, so neither the program nor the broker recognised it as a repeat.

## 0.13.0

### Pre-trade facts and order-flow design

- Add a pure, immutable pre-trade facts projection for quote freshness, top-of-book spread, reference execution price, estimated notional, buying-power or conservative sellable context, and duplicate open orders.
- Redesign PAPER confirmation and final LIVE approval modals as compact, flat, high-contrast surfaces with explicit Korean `정상`/`주의`/`차단`/`정보 없음` states.
- Keep MARKET values explicitly estimated rather than a fill guarantee or execution cap, and preserve accepted-not-filled wording.
- Reuse only existing in-memory GET data and canonical risk/preflight decisions; add no endpoint, order mutation, automatic retry, or cumulative budget.
- Add deterministic Decimal/privacy/adversarial tests and wide/compact Textual layout checks with zero horizontal scroll.

## 0.12.0

### First-run onboarding

- Add an interactive `toss-market setup` flow with hidden Client Secret input, OAuth plus one read-only price verification, and no credential values in argv or output.
- Store new credentials atomically at `~/.config/toss-market-terminal/credentials.json` with private directories, exact `0600` file mode, ownership checks, and symlink/hardlink rejection.
- Preserve the secure legacy credential path as a compatibility fallback and add explicit status, migration, replacement, and confirmed removal commands.
- Make bare `toss-market` launch PAPER mode, running setup first only when credentials are missing and the terminal is interactive; non-interactive use fails without blocking for input.
- Securely initialize missing user-state lock directories as `0700` from a trusted existing parent so a completely fresh HOME reaches onboarding without weakening symlink or ownership checks.
- Add a credential-free, network-free `toss-market demo` Textual preview with LIVE disabled.

## 0.11.0

### AI direction support

- Add a dependency-free local k-nearest-neighbour direction classifier using only validated in-memory public candles.
- Show `BUY`, `HOLD`, `SELL`, or `INSUFFICIENT_DATA` as Korean display-only TUI state with model confidence, sample size, walk-forward balanced accuracy, evidence, counterpoints, risks, and invalidation conditions.
- Use horizon-embargoed chronological walk-forward validation and fail closed on stale/degraded data, malformed numbers, inadequate samples or class diversity, and validation below the required floor.
- Keep the model isolated from credentials, accounts, networking, PAPER preview, LIVE plans, and order transport; no AI result can create or submit an order.
- Throttle repeated inference for the same symbol/timeframe/candle while invalidating immediately on a new candle or stale-state transition.

## 0.10.1

### Safety

- Derive quote freshness from provider timestamps and reject missing, naive, stale, or implausibly future observations.
- Keep trade TICK freshness separate from orderbook freshness and block PAPER/LIVE order paths when the quote is stale.
- Validate market numeric domains, timezone-aware timestamps, request/response symbols, and snapshot currency consistency.
- Disable environment proxy inheritance for default REST and WebSocket clients.
- Preserve one-shot LIVE order submission, accepted-not-filled semantics, existing per-order caps, and no automatic retry.

### Runtime

- Increase WebSocket reconnect backoff across immediate closes and reset it only after subscription acknowledgement.
- Persist post-submit account/open-order reconciliation results and update full portfolio state when available.
- Distinguish actively monitored watchlist alerts from alerts waiting for snapshot/candle data.
- Expose a bounded, allowlisted, in-memory operational transition history without tokens, account identifiers, or provider bodies.

### Quality

- Add Python 3.12/3.13 CI for Ruff and pytest coverage, plus production-source Pyright, Bandit, runtime dependency audit, and package build checks.
