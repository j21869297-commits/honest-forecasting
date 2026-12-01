# 07. Paper-trading rules

> Educational only — not investment advice; no trading. Paper trading here means pretend money in a spreadsheet or notebook. It is a way to *feel* what forecasts would mean, not a step towards real trading.

A pretend-money account turns abstract scores into one number people understand: "it would be worth this much now". It is also very easy to make look good. These rules keep it honest.

## Rule 1: Write the rules before the first calculation

Decide everything in advance (starting amount, items, entry, exit, costs, days without forecasts), and date it like a pre-registration. Any later change goes in a **change log**: what, why, from which date. Never silently recompute the past.

## Rule 2: Enter only after the forecast exists

If forecasts are made after the market closes, the earliest honest entry is the **next opening price**. Never enter at the closing price the forecast already saw.

If a forecast was recorded *after* that opening (for example the run was late), it did not exist at the moment of entry. That batch stays in cash, with the reason written down. Otherwise you are back-filling with hindsight.

## Rule 3: Fixed exits

Every position exits at a point fixed in advance, for example **the close of the fifth trading day**. No "let it run a bit longer". Flexible exits let hindsight decide which positions to keep.

## Rule 4: Value every open position at today's price

This is the most important rule, and the easiest to break.

**If you only count closed positions, losses can disappear from the books.** A losing position that is simply never closed never shows up as a loss. This is a well-known failure: automated trading systems have "learned" to keep losing trades open forever, because only closed trades were scored.

So every day, value **all** open positions at the latest price (this is called *mark-to-market*), and include those gains and losses in the account value. Combined with fixed exits, nothing can be hidden.

## Rule 5: Include costs, and show both versions

Take a cost off every entry and every exit, for example 0.05% of the position each time. Run the same rules twice, once with costs and once without, and show both. If the result only looks good without costs, it does not look good.

## Rule 6: Split the money the same way every time

A simple, fair scheme for five-day forecasts made daily:

| Part | Rule |
|---|---|
| Slots | Split the starting amount into 5 equal slots, one per day of the holding period |
| Which slot | Day number since the start, divided by 5; the remainder picks the slot |
| Size | Each batch uses all the money in its slot at that time; slots grow or shrink on their own |
| Sides | Half the slot on "expected to do better" (long), half on "expected to do worse" (short) |
| Within a side | Equal amounts per item |
| No forecasts | The slot stays in cash until its next turn |

For a model that gives fine-grained chances, a clear choice is "the 5 highest chances long, the 5 lowest short", with ties broken by a fixed rule such as alphabetical order. For a rule that only gives a direction, take all "up" items long and all "down" items short. If one side is empty, that half stays in cash.

## Rule 7: State every simplification

Pretend accounts always simplify. Say how. Common ones:

- cash earns no interest;
- no borrowing fees for short positions (but a short position *pays* any dividend, so use returns that include dividends, reversed);
- fractional shares are allowed (with a small starting amount, each position may be smaller than one share);
- no minimum fee per trade, which can matter a lot with small amounts;
- prices missing for a day: carry yesterday's value and note it.

## Rule 8: Compare with a reference, not a rival

Show the market index over the same period, bought once at the start, and say why it is **not a fair race**: the account enters one slot a day and holds long and short positions that mostly cancel market moves; the index is fully invested and long only.

## Why paper results and hit rates can disagree

A model can have a good hit rate and still lose pretend money, or the reverse. Reasons:

- the hit rate is measured from the forecast-day close, but the account enters at the next opening, so it misses the overnight jump;
- the hit rate compares each item with the market, while the account holds the items themselves;
- a few large moves can outweigh many small hits.

Report both and keep them separate. Neither replaces the other.

## What to report

Current value with and without costs, return since the start, completed batches and the share that made money, the largest fall from a previous high (*maximum drawdown*), open positions with their current gains and losses, and the reference index.

## Checklist

- [ ] Rules are written, dated and fixed before the first calculation; changes go in a change log.
- [ ] Entries happen at the next opening price after the forecast is recorded.
- [ ] Forecasts recorded after the entry time are not used; that batch stays in cash.
- [ ] Every position has a fixed exit decided in advance.
- [ ] All open positions are valued daily at the latest price.
- [ ] Costs are applied to every entry and exit, and a no-cost version is shown for comparison.
- [ ] Money is split by a fixed scheme, with fixed tie-breaking.
- [ ] Every simplification is written down.
- [ ] The market reference is shown, with a note on why it is not a fair race.
- [ ] Paper results and hit rates are reported separately.
