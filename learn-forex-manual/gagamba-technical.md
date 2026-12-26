# Gagamba — Technical Analysis Notes from the Learn Forex Manual

Source: *Learn Forex Manual*, LTT SmartChart Consulting Inc. (Version 1.2), 141-page slide deck. Page refs = PDF page numbers. This manual is mostly technical, so this is the fullest of the three role notes.

## 1. Price Action basics
**OHLC bars (p.16)**
- Each bar has Open (O), High (H), Low (L), Close (C).
- **Green / buyer bar:** close is above the open. **Red / seller bar:** close is below the open.
- The platform screenshot (p.15) labels: Price Action, Moving Averages, Prices, Mini Terminal, Market Watch, Chart Tabs, Dates/Times.

**Timeframes (p.17)**
| Style | Timeframes |
|---|---|
| Scalping | 1 Min (M1), 5 Min (M5) |
| Day Trading | 15 Min (M15), 30 Min (M30), 1 Hr (H1) |
| Higher Timeframes | 4 Hr (H4), Daily (D1) |
| Long Term | Weekly (W1), Monthly (MN) |

## 2. Exchange rates & pips (pp.21–24)
- Pairs: Base / Terms. EUR/USD 1.12345 = 1 EUR buys 1.12345 USD.
- Pip = "Price in Points", a unit of measurement. Non-JPY: pip = 4th decimal; JPY pairs (e.g., 100.123): pip = 2nd decimal. Both show a 1/10 pip (fractional pip) digit.
- You can buy or sell a pair; trades are via Spreadbet or CFD, not physical currency.
- 21 starter pairs: EUR/USD, GBP/USD, AUD/USD, NZD/USD, XAU/USD, GBP/AUD, GBP/JPY, USD/CHF, USD/JPY, USD/CAD, AUD/NZD, XAG/USD, GBP/CAD, GBP/NZD, EUR/GBP, EUR/AUD, EUR/JPY, EUR/CAD, AUD/CHF, GBP/CHF, EUR/NZD.

## 3. Cyclicity — reading trend (pp.30–36)
- "Trade with the trend. Because the trend is your friend, until the bend in the end."
- Cyclicity helps work out whether the market is trending and in which direction, and can show effective entry and exit signals.
- **Phase 1 = with trend; Phase 2 = against trend.** A complete cycle = Phase 1 + Phase 2. **"You need 2 complete cycles for trend."**
- Uptrend: Phase 1 legs rise (higher highs/higher lows); Phase 2 legs are pullbacks down.
- Downtrend: Phase 1 legs fall; Phase 2 legs are pullbacks up.
- Core instruction: **"Enter at the beginning of Phase 1 and leave trade to hit target or stop loss."**
- Exercise slides ask: at points 1–5, choose Nothing / Enter BUY / Enter SELL / Exit BUY / Exit SELL. Points 1–5 are described as "Advanced Price Action Patterns that we will look at later on."
- **Fractals:** "Fractals are the way that the computer looks at highs and lows in the market place." Used by Volatility Reversal and Pip Runner.

## 4. Moving Averages — trend filter (pp.41–47)
- Moving averages tell whether, on average, price is moving up or down. The course uses **EMAs (Exponential Moving Averages)**.
- A moving average is an average of the last X bars. Common pairs: **8 EMA (fast) & 20 EMA (slow)**, or **50 EMA (fast) & 100 EMA (slow)**.
- **8 EMA above 20 EMA → look to go LONG (long only).**
- **8 EMA below 20 EMA → look to go SHORT (short only).**
- **Sideways market → LEAVE IT ALONE** (or trade a sideways trading system).
- Worksheet: classify Daily trend (uptrend / downtrend / sideways) for 15 instruments: EUR/USD, GBP/USD, USD/CHF, USD/JPY, USD/CAD, AUD/USD, NZD/USD, EUR/GBP, EUR/AUD, EUR/JPY, EUR/CAD, AUD/NZD, AUD/CHF, XAU/USD, XAG/USD.

## 5. Advanced Price Action patterns (pp.59–73)

### Ringed Low (bullish; used by 180 Phase Changer)
- Bar 1 – any type of bar.
- Bar 2 – must have a **lower high and a lower low**.
- Bar 3 – must **move higher than bar 2** to complete (trigger) the formation.
- "Potential" = bars 1–2 formed; "Triggered" = bar 3 moved above bar 2.
- Context: in an uptrend, a ringed low marks the end of a Phase 2 pullback / start of a new Phase 1.
- Practice chart: 15 potential ringed lows, 7 triggered.

### Ringed High (bearish; used by 180 Phase Changer)
- Bar 1 – any type of bar.
- Bar 2 – must have a **higher high and a higher low**.
- Bar 3 – must **move lower than bar 2** to complete the formation.
- Context: in a downtrend, a ringed high marks the end of a Phase 2 pullback.
- Practice chart: 14 potential ringed highs, 10 triggered.

### Low Test Bar (bullish rejection; used by T Wave)
- "Low Test Bar = Price Likely to Move Up."
- **Colour is irrelevant.**
- Open and close must both be in the **top ½** of the bar.
- At least one of the open or close needs to be in the **top ⅓**.
- Meaning: rejects the downward push — "Imagine throwing a tennis ball against the floor."

### High Test Bar (bearish rejection; used by T Wave)
- "High Test Bar = Price Likely to Move Down."
- **Colour is irrelevant.**
- Open and close must both be in the **bottom ½** of the bar.
- At least one of the open or close needs to be in the **bottom ⅓**.
- Meaning: rejects the upward push — "Imagine throwing a tennis ball against the ceiling."

Self-test (p.75): define and draw a Ringed Low, Ringed High, Low Test Bar, High Test Bar. Day 1 recap (p.85): explain OHLC bars, timeframes, currency pairs, cycles, moving averages, ringed highs & lows, high & low test bars.

## 6. The 5 Trading Strategies (pp.79 onward)

| Strategy | Type | Signal | Trend filter | Timeframes | RRR | Expiry |
|---|---|---|---|---|---|---|
| 180 Phase Changer | Trend | Ringed Low / Ringed High | 8 & 20 EMA | Daily (recommended), 4H | 1:1 (variable) | 1 bar |
| Forex T Wave | Trend, picks turn from end of Phase 2 to start of new Phase 1 | Low Test / High Test Bar after pullback to EMAs | 8 & 20 EMA | Daily (recommended), 4H, 1H | 1:1 (TP 1.0) | 1 bar |
| Volatility Reversal | False breakout, with or against trend | Setup candle vs previous fractal | None stated | 15m through Daily, 24h | 1:1 (TP 1.0) | 1 bar |
| Trend Tracker | Trend, head & shoulders cyclicity | Inverse H&S (long) / H&S (short) | 50 & 100 EMA | 30m, 24h | 2:1 (TP 2.0) | 12 hours |
| Pip Runner | Momentum breakout, with or against trend | Lower-high / higher-low fractal | **No trend filter** | 15m only, 24h | 1:1 | 4 hours |

### 6.1 180 Phase Changer (pp.89–95)
- Uses Ringed Highs and Ringed Lows; 8 & 20 EMA trend filter; trend-based; Daily and 4H.
- "Trading ringed highs and ringed lows with the trend." Standard RRR 1:1 (variable).
- **LONG:** 8 EMA above 20 EMA → Ringed Low potential signal → Place Order → Expiry 1 bar.
- **SHORT:** 8 EMA below 20 EMA → Ringed High potential signal → Place Order → Expiry 1 bar.
- Timing: **Daily** — trade after 10pm or before 8am (PHL). **4hr** — check software at 2am, 6am, 10am, 2pm, 6pm, 10pm; place order in first 15m of bar. All orders GTC with an update button.
- The manual does not spell out the exact entry/SL/TP prices in text; diagrams show dotted levels above and below the signal bars.

### 6.2 Forex T Wave (pp.99–103)
- Uses High Test Bars & Low Test Bars; 8 & 20 EMA trend filter; picks the turn from the end of Phase 2 to the beginning of a new Phase 1. RRR 1:1. Daily recommended; also 4H and 1H.
- **Long setup:** Low test bar must be **touching the 8 EMA or below**. It cannot be higher than the 8 EMA, because price has not pulled back far enough (not end of Phase 2). Price must have pulled back to the moving averages before a signal can be generated.
- **Short setup:** High test bar must be **touching the 8 EMA or above**. It cannot be lower than the 8 EMA (price has not pulled back far enough).
- **LONG:** 8 EMA above 20 EMA → price must pull back to at least 8 EMA → Low Test Bar potential signal → Place Order → Expiry 1 bar.
- **SHORT:** 8 EMA below 20 EMA → price must pull back to at least 8 EMA → High Test Bar potential signal → Place Order → Expiry 1 bar.
- Timing: Daily after 10pm or before 8am (PHL); 4hr at 2am, 6am, 10am, 2pm, 6pm, 10pm, place order in first 15m of bar; 1hr every hour on the hour. All orders GTC with an update button.

### 6.3 Volatility Reversal (pp.107–110)
- False breakout system; trades with and against trend using a custom price-action pattern that interacts with fractals. 15m through Daily; captures quick profits from the next short-term shift in momentum; 24h. 1:1 RRR.
- **BUY:** price must move lower than the previous fractal low; the range of the trade setup candle must intersect the previous fractal low; place order above high of candle with stop loss at the lowest low of the last 3 candles; TP 1:1; expiry 1 bar. Signal is invalid if price breaks out to the downside.
- **SELL:** price must move higher than the previous fractal high; the range of the trade setup candle must intersect the previous fractal high; stop loss at the highest high of the last 3 candles; TP 1:1; expiry 1 bar. Signal is invalid if price breaks out to the upside.
- **Caveat:** the printed SHORT rule says "Place Order **above** high of candle", identical to the LONG line. This looks like a copy error (a sell stop would normally sit below the candle low), but the manual does not clarify — flag it rather than assume.

### 6.4 Trend Tracker (pp.115–121)
- Uses patterns in cyclicity: head and shoulders. Trend-based; **50 & 100 EMA** trend filter; RRR 2:1; 30m charts; 24h.
- **LONG (inverse head and shoulders in an uptrend):** 50 EMA above 100 EMA. 1 = start of pattern; 2 must be lower than 1; 3 must be higher than 2; 4 must be lower than 2 and 3; 5 must be higher than 4; 6 must be higher than 4 and lower than 5. **Entry 2 pips above 5; stop 10 pips below 4; target 2:1; expiry 12 hours.**
- **SHORT (head and shoulders in a downtrend):** 50 EMA below 100 EMA. 1 = start; 2 must be higher than 1; 3 must be lower than 2; 4 must be higher than 2 and 3; 5 must be lower than 4; 6 must be lower than 4 and higher than 5. **Entry 2 pips below 5; stop 10 pips above 4; target 2:1; expiry 12 hours.**

### 6.5 Pip Runner (pp.125–128)
- Momentum breakout; **no trend filter**; uses fractals to spot changes in momentum; with or against trend. **15-minute charts only**; 24h; "Use higher timeframe for context."
- **LONG:** price puts in a **lower high (fractal)** → place order above recent (most recent fractal) high → stop under recent (fractal) low → TP 1:1 → expiry 4 hours.
- **SHORT:** price puts in a **higher low (fractal)** → place order below recent (fractal) low → stop above recent (fractal) high → TP 1:1 → expiry 4 hours.

## 7. Order mechanics (p.95)
- All orders are **GTC – Good Till Cancelled**.
- Placing an expiry (180 Phase Changer, T Wave, Volatility Reversal): 1) Place Order → 2) Click any label on the left side of the chart (Entry, SL, TP) → 3) Click on Expiry → 4) Choose Delay → 5) Enter the remaining number of minutes from the Trading Insight → 6) Click Set Expiry → 7) Click Exit.

## 8. News interaction (p.133)
- Strategies can be traded through news, but risk-averse traders may want to avoid the smaller timeframes through High Impact news releases. Major monthly releases named: Non Farm Payrolls, FOMC Meeting Minutes.

## 9. Gaps
- No support/resistance drawing method, no liquidity-zone concepts, no classic candlestick patterns (engulfing, doji, etc.), and no indicators other than EMAs and fractals. "Liquidity" is not discussed.
- Exact entry/SL/TP price placement for 180 Phase Changer and T Wave is not written out (only diagrams).
