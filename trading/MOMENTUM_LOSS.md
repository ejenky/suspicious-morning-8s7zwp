# Momentum Loss — Session Map and Strategy

Source: Nelly, "August 11 2026 — Trade Review, Momentum loss lesson" (transcript).
Companion to `PLAYBOOK.md`. That playbook is range → deviation → MSB → retest. This one is
climax → stall → range → rotation back toward the mean, read through the trading sessions.

## 1. Session map (mark these every day)

Different participants set a new "regime" at each session open. Mark every session start with a
vertical line so you can see where the behaviour changes.

Times in UTC for November (US and UK are both on standard time).

| Line | UTC | Notes |
|---|---|---|
| Asia open | 00:00 | Tokyo 09:00. Usually ranges. Risk of a new regime around the day crossover. |
| London open | 08:00 | Often sets the day's trend (in the video: uptrend, crabbing between the 1 SD and 2 SD). |
| New York open | 14:30 | US cash open (09:30 ET). Video: chop, then "turbo bleed", then controlled selling. |
| Daily close (FX / metals) | 22:00 | 17:00 ET. The FX/metals day rolls here. |
| Daily close (crypto) | 00:00 | Same line as the next Asia open. |
| Next Asia open | 00:00 | Where the momentum loss pattern in the video finished and reverted. |

Labels: `ML Asia`, `ML London`, `ML NY`, `ML Daily close`. Mark the last 2–3 days.

## 2. Rotational bands

"Rotational bands" = VWAP with standard deviation bands.

- **Daily VWAP**: mean, ±1 SD, ±2 SD. "Value" is inside ±1 SD.
- **Weekly VWAP**: mean, ±1 SD, ±2 SD. Bigger picture rotations.
- Pushing outside the 2 SD = outside of value, stretched.

## 3. The momentum loss pattern

1. **Bleed**: price trends one way (the video: down for most of New York).
2. **Climax**: a fast, high-effort candle in the trend direction. Best signs:
   - the highest-volume candle of the day,
   - open interest rising into it ("people opening size into the lows"),
   - it pushes outside value: into the daily 2 SD and ideally the weekly 2 SD,
   - into a real support/resistance level.
3. **Reclaim**: price takes back part of the climax candle.
4. **Speed dies**: candles shrink and price starts to range. Draw the range from just past the
   climax: range low = climax extreme, range high = first reclaim high.
5. **Rotation**: price leaves the range back toward the mean.

Not every climax works. The video shows two that failed before the one that ran. The one to
take has the most confluence: price + bands + volume + OI all at an extreme together.

Mirror it for a pump: climax up into the upper 2 SD bands, stall, range, rotate down.

## 4. Three ways to enter (sorted by R:R)

| Option | Entry | Stop | Trade-off |
|---|---|---|---|
| A. Bid the deviation | At the climax / its deviation of the range low | Just past the climax wick. A lower low past it = not a range, re-evaluate | Best R:R, highest risk, you know fast if wrong |
| B. Bid the range low | Once a range is clearly formed | Below the range (allow for one more deviation and reclaim) | Middle. May sit through a second deviation |
| C. Retest of the range high | After a breakout above the range, on the retest (or on the reclaim of an S/R level if there's no clean retest) | Back inside the range | Worst R:R, most confirmation. Can fake out back to the range low |

Running the same idea several ways is fine (the video: A as an intraday hold, B as a scalp with
a tight stop that got stopped, C on the S/R reclaim).

## 5. Targets

Keep targets rotational, sized to the strength of the week:

- **Scalp:** daily 2 SD → daily 1 SD.
- **Intraday:** weekly 2 SD → weekly 1 SD.
- **Mean (VWAP):** only when the week has shown strength. A weak week = don't aim for the mean.

## 6. Checklist

1. Mark sessions (section 1). Which session is the bleed in?
2. Bands: where is price against the daily and weekly ±2 SD?
3. Climax candle: highest volume of the day? OI up into it? Outside value? At S/R?
4. Reclaim and slowdown: is a range forming past the climax? Mark range low and high.
5. Pick the entry (A, B or C) and its stop.
6. Target: daily 1 SD, weekly 1 SD, or the mean, based on the week's strength.
7. No trade: no climax volume, price still inside value, or a new lower low past the deviation wick.

## 7. Mapping onto OpenMarket

| Element | Tool |
|---|---|
| Session opens | `chart_drawing_add` VerticalLine, labels prefixed `ML` |
| Daily / weekly VWAP bands | `chart_indicator_list` query "VWAP" for a band indicator; else `AnchoredVwap` drawing anchored at the day / week open |
| Climax candle | ArrowMarker on the bar, text "ML climax" |
| Momentum loss range | Rectangle from the climax to now, range low to range high |
| Entries A/B/C | LongPosition / ShortPosition with entry, stop, target from sections 4–5 |
| Volume / OI | Volume is on the pane; OI via `chart_indicator_add` "oi" (perp venues only) |

Data caveat: FX_OTC (XAU/USD, XAG/USD) carries **no volume and no OI**, and the climax read
depends on both. For this strategy on metals, chart the Hyperliquid perpetuals (find the exact
symbols with `symbol_resolve`), or use crypto perps.
