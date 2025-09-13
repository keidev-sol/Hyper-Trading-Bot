# Hyperliquid Perpetual Trading Bot (Rust)

Hyperliquid Perpetual (Perp) Trading Bot is an experimental, high-performance trading system built in **Rust** using the [`hyperliquid_rust_sdk`](https://github.com/0xTan1319/hyperliquid-rust-sdk). It allows you to manage multiple markets on the Hyperliquid exchange and place trades based on customizable indicator-based strategies.

The repository includes a **React/TypeScript UI** and an **Actix Web server** for monitoring and controlling the bot.

---

## 🔗 Contact

For questions, updates, or support:

- [Telegram](https://t.me/Kei4650)  
- [Twitter](https://x.com/kei_4650)  

---

## ⚡ Features

- Connect to **Hyperliquid mainnet, testnet, or localhost**.
- Manage multiple markets concurrently with **configurable margin allocation**.
- Fully **customizable trading strategies** (risk, style, stance).
- **Indicator engine** with support for multiple timeframes.
- Built with **asynchronous Rust** using `tokio` and `flume` channels for performance and concurrency.

---

## 🚀 Getting Started

Follow these steps after cloning the repository:

1. Install a recent Rust toolchain:  
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

2. Create a `.env` file in the root directory`:

   ```env
   PRIVATE_KEY=<your API private key> -> https://app.hyperliquid.xyz/API
   AGENT_KEY=<optional agent api public key>
   WALLET=<public wallet address>
   ```

3. Run the app:

   ```bash
   ./run.sh
   ```

## Strategy

The bot uses `CustomStrategy` (see `src/strategy.rs`). It combines indicators
such as RSI, StochRSI, EMA crosses, ADX and ATR. Risk level (`Low`, `Normal`,
`High`), trading style (`Scalp` or `Swing`) and market stance (`Bull`, `Bear` or
`Neutral`) can be set. Signals are generated when multiple indicator conditions
agree—for example an oversold RSI with a bullish StochRSI crossover may trigger a
long trade.

## Indicators

Indicators are activated with `(IndicatorKind, TimeFrame)` pairs. Available kinds
include:

- `Rsi(u32)`
- `SmaOnRsi { periods, smoothing_length }`
- `StochRsi { periods, k_smoothing, d_smoothing }`
- `Adx { periods, di_length }`
- `Atr(u32)`
- `Ema(u32)`
- `EmaCross { short, long }`
- `Sma(u32)`

Each pair is wrapped in an `Entry` together with an `EditType` (`Add`, `Remove` or
`Toggle`). The snippet below (from `enginetest.rs`) shows how a market can be
created with a custom indicator configuration:

```rust
let config = vec![
    (IndicatorKind::Rsi(12), TimeFrame::Min1),
    (IndicatorKind::EmaCross { short: 21, long: 200 }, TimeFrame::Day1),
];

let market = AddMarketInfo {
    asset: "BTC".to_string(),
    margin_alloc: MarginAllocation::Alloc(0.1),
    trade_params,
    config: Some(config),
};
```

## Project structure

- `src/bot.rs` – orchestrates markets and keeps margin in sync.
- `src/market.rs` – handles a single market: data feed, signal engine and order
  execution.
- `src/signal/` – indicator trackers and strategy logic.
- `src/executor.rs` – sends orders via the Hyperliquid API.
- 'src/strategy.ra' - Implements strategies followed by the signal engine.
- `src/trade_setup.rs` – trading parameters and trade metadata.
- `config.toml` – example strategy configuration.

Supported trading pairs can be found in `src/assets.rs` (`MARKETS`).

## Disclaimer

This code is experimental and not audited. Use at your own risk when trading on
live markets.
