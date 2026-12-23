# The chart

[← User guide](README.md)

The chart is Fillmark's main view: type a symbol at the top left (SPY,
/MES for a future, BTC/USD), pick a timeframe (5m, 15m, 1h, 4h, D, W), and
recent symbols sit beside the box as chips.

![The main screen: SPY daily with support/resistance zones, auto trend lines, the tool column, the indicator strip with RSI, MACD and squeeze panes, and the panels beside it](images/chart.png)

On the PC the [panels](chart-panels.md) sit to the right: the timeframe table (top), Levels and Options.

**4h bars** start at the 09:30 New York open, as TradingView draws them, so a
US stock's day has two: 09:30–13:30 and a shorter 13:30–16:00. Like 15m and
1h, they're built from the 5-minute bars.

## The header row

Above the chart:

- **The company name**: click it for the company card (sector, market cap,
  P/E, dividend, beta, 52-week range, average volume, next earnings; needs
  Tastytrade). For a stock (not an ETF), **Intrinsic value…** on the card
  opens a Buffett-style estimate of what the business is worth from its
  SEC annual reports: see [Intrinsic value](rebalancer.md#intrinsic-value).
- **The trend badge**: the symbol's daily trend state: ↑ **Uptrend** or
  ↓ **Downtrend** with its strength (1–3 bars: weak, moderate, strong), or
  ↔ **Range-bound**. Beside it, **MKT** gives the same for SPY. Hover for the
  ADX and the four votes behind it. It describes price, not what to do.
- **✦ Ask AI** (right, beside Maximize): opens a window over the page to ask
  the AI about this chart; see [Ask AI](#ask-ai) below.
- **Maximize** (the corners icon, right): fills the window with the chart
  (the whole screen on the phone); the same icon or Esc comes back. The tool
  column stays usable while maximized.

## Ask AI

**✦ Ask AI** in the chart's header row opens a window over the page (bottom
right on the PC; drag its corner to resize it; on the phone it fills the
screen). The chart stays usable beside it, so you can switch timeframe and
keep asking. It uses the AI you chose (the same one and key as
[Study with AI](study-with-ai.md)).

| Part | What it does |
|---|---|
| **The starters** | **Read this chart**, **Where are support and resistance?**, **Do the higher timeframes agree?**, **What would change the picture?**: one tap asks it |
| **The question box** | Type your own question, e.g. "is this a good spot to add?"; then ask follow-ups |
| **New conversation** | Clears the screen and starts again |
| **✕** | Closes the window; the conversation stays under Past questions |
| **Past questions on …** | This symbol's earlier conversations: open one to read it or continue it, **Remove** to delete it |

**What the AI gets:** market data only: the latest 120 bars of the
timeframe shown, every timeframe's readings from the
[timeframe table](chart-panels.md#the-timeframe-table) (trend, distance from the averages,
RSI, MACD, ADX, ATR, the squeeze), and the [Levels](chart-panels.md#levels) panel's nearest
support and resistance. Nothing from your journal, positions or accounts.
The chart goes with the first question; switch timeframe and the next
follow-up sends that chart as well.

The latest 30 conversations are kept and synced to your other devices with
the chart settings. Answers are informational, not advice.

## The tool column

The column of icons to the left of the chart (beside it, so it never covers
the candles). A lit icon is on; hover one on the PC for its name; a ▾ opens
its settings as a popup, and the button whose menu is open wears an accent
ring. Only one menu is open at a time.

| Icon | What it does |
|---|---|
| OHLC balloon | Open, high, low, close and volume of the bar under the cursor |
| Candles | Candle colors and styles |
| Patterns | Candle patterns (hammer, engulfing, shooting star…) marked on the bars |
| Support/resistance | Zones where price turned before (below) |
| Trend lines | Automatic sloped support and resistance (below) |
| Moving averages | SMAs and EMAs, with their lengths and colors |
| Pencil | The drawing tools (with how many drawings there are) |

## Support and resistance zones

Swing highs and lows within half an ATR of each other form a zone, labeled
**R ×n** (resistance) or **S ×n** (support): n is how many times price came in
and was rejected. **HVN** marks a zone where heavy volume traded. The nearest
zones are drawn, half above and half below the price.

**How much to trust them:** in a test on 30 US stocks and ETFs (10 years of
daily bars, 2 of hourly), price turned back at these zones no more often than
at random levels of the same width and distance (59.2% vs 59.3%). Use them as
a map of where price turned before, not as a signal that it will again.

## Auto trend lines

Fillmark draws sloped support under price and resistance over it, dashed and
labeled **auto ×n** (how many swings touch the line).

- The menu names the shape they make (channel, wedge, triangle…) and lists
  each line.
- **Keep as a drawing** copies one into your drawings, to move, recolor or
  put an alert on.
- A line price has closed through stays a while, faded and marked "broken",
  for the retest.
- [Alerts](alerts.md) can watch for a break or a retest; [Radar](radar.md)
  can score them.

## Drawings

The pencil opens the drawing palette: horizontal lines, trend lines and
more. Drawings are kept per symbol and sync to your other devices.

- Put an alert on any horizontal or trend line with 🔔; drag the line to move
  the alert.
- Drawings follow the symbol across timeframes.

## The indicator strip

Under the chart, each indicator's value at a glance:

- **RSI 14**, with Bullish / Bearish / Overbought / Oversold
- **MACD** (green when above its signal)
- **+DI / −DI · ADX**
- **Squeeze** (ON, OFF or FIRED)

Tap a tile to show or hide its pane below the chart (▸ marks the hidden
ones). Hovering a past bar shows that bar's values. The choice is kept per
device; on the phone the panes start hidden so the chart keeps the screen.
With several panes open, the price chart keeps a minimum height and the
area scrolls.

## Where prices come from

The status at the top right says the source (Tastytrade, Alpaca, or
"Sample" for made-up prices). See [Connections](connections.md).

Bars are kept on your device and topped up each time a chart opens. After
a **stock split**, the older prices change (a 4-for-1 split divides them by
4; a 1-for-10 reverse split multiplies them by 10). Each top-up re-reads
the last two weeks of bars it already has; when they no longer match the
feed, Fillmark reads the whole history again, so the chart, indicators,
Radar and Rebalancer have no cliff on the split day. 5-minute bars older
than the feed still has are scaled by the split instead of dropped.

## Related

- [Panels beside the chart](chart-panels.md)
- [Alerts](alerts.md)
- In the app: **Help → Definitions** for every indicator
