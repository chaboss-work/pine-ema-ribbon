# EMA Ribbon + Cross Alerts (TradingView, Pine Script v6)

A clean EMA ribbon for TradingView: the fast EMA changes color with the trend, the area between the fast and slow
EMA is filled, a long trend EMA shows the bigger picture, and crosses are marked on the chart with ready-made alerts.

![EMA Ribbon on a BTCUSDT chart](screenshot.png)

## Features
- Fast / slow EMA ribbon (9 / 21 by default) colored by direction
- Trend EMA (200 by default)
- Triangle markers on bullish and bearish crosses
- Alerts for both crosses, ready to pick in TradingView's alert dialog
- Optional bar coloring above or below the trend EMA
- Every length and color is a setting

## Add it to your chart
1. Open a chart on [TradingView](https://www.tradingview.com/) and click **Pine Editor** at the bottom.
2. Delete the example code, paste the contents of [`ema_ribbon_alerts.pine`](ema_ribbon_alerts.pine) and click
   **Add to chart**.
3. For alerts: click **Alert** (clock icon) → Condition: **EMA Ribbon** → *Bullish EMA cross* or *Bearish EMA cross*.

## More indicators
This is one of the five indicators in the
**[Pine Script Indicator Pack](https://whop.com/chaboss/products/pine-script-indicator-pack-tradingview/)** ($12).
The pack also has an RSI divergence marker, session high/low levels, VWAP with deviation bands and a
multi-timeframe trend dashboard, each with alerts and full Pine v6 source.

## Disclaimer
This indicator is an analysis tool. It is not financial advice and does not guarantee any result.

## License
MIT. Use, change and share freely.
