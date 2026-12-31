# TradingInTheZone — Feature Details (`v1.05`)

## 1. Home Hub
- **Quick-Access Menu**: One-tap shortcuts for **Heatmap**, **Screener**, **Alerts**, **52W H/L**, and **Div/Split** corporate actions.
- **Universal Search & Option Chain**: Fast symbol search across NSE, Indices, US equities, and quick **Option Chain** launcher.
- **Live Market Feeds**: Tabbed market watchlists for **Watchlist**, **Indices**, **Gainers**, **Losers**, **A+ Setups**, **NIFTY 50**, **US Stocks**, **Dollar Index**, and **Commodity** with sortable Name, Last Price, and % Change columns.

---

## 2. Markets Browser & GTC Screener
- **Sector Heatmap**: Visual sector performance tiles with constituent drill-down.
- **Clean GTC Screener**:
  - Single-row quick controls: **Market (`NIFTY 500`, `NIFTY 50`, `US Stocks`, `Watchlist`)**, **Distance (`Any`, `In Zone`, `≤ 1%`, `≤ 2%`, `≤ 5%`)**, and **Sort (`Closest`, `Best A+`, `Score`, `Gainers`, `Losers`)**.
  - **Filters Sheet**: Quick presets (`Ready ≤2%`, `Confirmed`, `All Zones`), Direction (`All`, `Buy`, `Sell`), Timeframe (`1M+1WK`, `1M`, `1WK`, `1D`, `All`), Monthly Curve (`Any`, `Low`, `High`), and simple switches (`Fresh 0R`, `Score ≥ 6.0`, `HTF Confirmed`, `M+W Confluence`).
- **Indices Overview**: Clean snapshot of **NIFTY 50**, **BANK NIFTY**, **SENSEX**, and **FINNIFTY** with 52-week Price Scale bars and nearest zone status.
- **NIFTY 50 / NIFTY 500 / US Stocks / 52W H/L**: Sortable stock lists with 52W range gauges and quick GTC setup badges.

---

## 3. Automated GTC Supply & Demand Engine
- **Pattern Recognition**: Detects `RBR`, `DBR`, `RBD`, `DBD`, and Monthly zero-base `DR`/`RD` institutional zones.
- **Zone Scoring & Freshness**: Computes 7-point GTC quality scores (departure strength, freshness `0R`/`1R`..., base candle count) and automatically refines target `TP` against nearby opposing zones.
- **Top-Down Confluence**: Evaluates Monthly curve location (`LOW`, `EQUILIBRIUM`, `HIGH`), HTF/ITF alignment, and confluence match percentage (`BUY DEMAND ZONE`, `SELL SUPPLY ZONE`, `BULLISH WATCH`, `BEARISH WATCH`).

---

## 4. Interactive Candlestick Chart
- **Multi-Timeframe Support**: Quick timeframe switching (`15m`, `75m`, `125m`, `1h`, `D`, `W`, `M`, `3M`, and more) with **HTF Zones Overlay** toggle.
- **Technical Indicators & Overlays**: EMA (20/50/200), SMA, Bollinger Bands, RSI (14), and Volume bars.
- **Drawing Tools**: Trendline, Horizontal Line, Rectangle, Fibonacci Retracement, and Text callouts saved per symbol & timeframe.
- **Corporate Actions (`Div/Split`)**: In-chart `D` (Dividend), `S` (Split), `B` (Bonus), and `E` (Earnings) timeline markers plus a dedicated upcoming corporate actions & symbol report view.
- **Live Paper Trade Chart Overlay**: Displays open `ENTRY`, `SL`, and `TP` price levels with a floating live P&L pill and 1-tap `BE SL` (move SL to breakeven) and `Close` actions.
- **Tap-to-Inspect & Sharing**: Cursor mode inspects OHLCV, overlapping zones, and corporate actions; supports fullscreen/landscape view and 1-tap chart screenshot sharing.

---

## 5. Paper Trading & Portfolio Analytics
- **Stocks & Options (`CE`/`PE`)**: Place pending or market paper trades from the Chart, Screener, or Zone Alerts, including Option Chain strike selection with spot-trigger SL/TP support.
- **Trade Management Rules**:
  - **Auto-Breakeven (`@ +1R`)**: Automatically trails stop loss to entry once price reaches `+1R`.
  - **50% Partial Profit Booking (`@ 2R`)**: Books 50% quantity at `2R` and extends the runner target to `3R`.
  - **Brokerage & Slippage Simulation**: Optional realistic STT/brokerage/slippage deduction in realized P&L.
- **Portfolio Scorecard**:
  - Realized & Unrealized P&L, Win Rate, Average R-multiple, Profit Factor, Max Drawdown, and Demand vs. Supply accuracy breakdown.
  - **Portfolio Equity Curve** chart, trade notes & setup tags, and **1-Tap CSV Trade Journal Export**.

---

## 6. Alerts, Telegram Bot, Widget & Backup
- **Zone & Price Alerts**: Live proximity/entry alerts across India, US, Commodities, and FX, plus custom target price alerts.
- **Smart Telegram Integration**: Configurable bot token & chat ID with min-score threshold, watchlist-only mode, quiet hours, and **Daily Market Digest** summary.
- **Background Sync**: Battery-aware periodic scanning via Android `JobScheduler` (`GTCMarketSyncJobService`).
- **Home Screen Widget**: Switchable **Watchlist & Alerts** and **Open Paper Trades Live P&L** home widget.
- **Local Backup & Restore**: Export and restore Watchlist, Paper Trades, Price Alerts, Chart Drawings, and Telegram settings as a portable JSON file.
