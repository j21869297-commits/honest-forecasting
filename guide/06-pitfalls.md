# 06. Pitfalls

> Educational only — not investment advice; no trading.

These are the traps that make a weak idea look strong. Most of them are not about bad intentions. They are about data that quietly knows more than you could have known at the time.

## 1. Look-ahead bias

**What it is:** the forecast uses information that was not available when the forecast would have been made.

**How it sneaks in:**

- **Timing of announcements.** An announcement released after the close belongs to the *next* trading day. Use the exact release time, not just the date, and remember early-closing days (some markets close at 1 pm before holidays).
- **The forecast-day move.** If you forecast "days 1 to 5 after the news", the day-0 reaction is not part of the outcome; it happened before you could forecast.
- **Archives that only have dates.** A story dated Tuesday may have appeared before or after Tuesday's close. Treat date-only items as usable from the next day's close.
- **Entering at the close you already saw.** A forecast made after the close can only enter at the next opening.

**Test for it:** change or add data *after* the forecast day and re-run. The forecast for that day must not change at all.

## 2. Point-in-time data

Closely related: data that gets **revised**. What the database says today may not be what anyone could see on the day.

Examples seen in practice:

- earnings estimates revised after the fact (a consensus of 1.33 later stored as 1.32), with no record of when;
- "reported earnings" from a free source that were mostly an adjusted figure, matching the official accounting figure only about a third of the time, so comparing it against the wrong kind of estimate gives nonsense;
- trading volume revised for hours after the close;
- a company spin-off recorded as an ordinary share split, making one day's return look like −6.5% when holders actually lost about 3.5%.

**What to do:** store the time you fetched each value. Use the last value fetched *before* the forecast time. Cross-check important series against a second source. When you find a known error, **write it down** rather than silently fixing it, and decide in your pre-registration whether to correct it.

## 3. Survivorship bias

Picking items with today's knowledge ("30 of today's largest companies") removes every company that failed, shrank or disappeared, so the past looks better than it was.

**What to do:** use the list **as it was on each date**, including items that later left. Decide in advance what happens when an item disappears mid-window (one simple rule: from then on, assume the money sat in the market index) and admit the true outcome is unknown. If you must use a survivor list, say so and expect history to look rosier than a forward test.

## 4. Data snooping and p-hacking

Every time you look at results and then change something, you use up some of the evidence. Try enough variations and one will look good by chance.

**What to do:**

- pre-register (chapter 02);
- count every idea and variation you tried, and report the count;
- adjust for testing several ideas at once (for example, with a Holm correction);
- label anything discovered *after* seeing results as "after-the-fact exploration", never as a pass;
- keep a strong-looking statistic in perspective. A t-value of 3 or more can be labelled "strong evidence", but it is a label, not a pass mark.

A subtle version: when you split items into groups (top 20%, bottom 20%) using **all items in a month**, an item early in the month is ranked against items that appeared later. You have not peeked at outcomes, but you have peeked at other items' signals. Run a check with cut-offs based only on earlier data.

## 5. Overlapping windows

Forecasting five days ahead **every day** means consecutive forecasts share four of five days. They are not independent, and treating them as separate tests makes ranges far too narrow.

**What to do:** re-draw blocks of consecutive days in the bootstrap (chapter 05), also report a version using only every fifth day, or use a method built for linked data (Newey-West is common) and say which. Items on the same day move together, too.

## 6. Costs and frictions

Fees, the gap between buying and selling prices, and borrowing costs can erase a small edge.

**What to do:** charge a realistic percentage on each entry and exit, report results with and without costs, and note how often the signal trades. Watch the opposite trap too: a cost subtracted from every period pushes a series one way and can make a statistic look strong for the wrong reason (chapter 01).

## 7. Many things moving together

When many items move sharply on the same day, the cause is usually the whole market or a whole sector, not each item's own news. A model or explanation that credits each item's headline will be wrong. Check how many items moved together before blaming item-specific news.

## Checklist

- [ ] I use exact release times and the correct market close, including early closes.
- [ ] Date-only data is only used from the next close.
- [ ] Changing data after the forecast day does not change the forecast.
- [ ] I use values as they were known at the time, and I record fetch times.
- [ ] Known data errors are written down, not silently fixed.
- [ ] My item list is the list as it was on each date, or I state the survivorship bias.
- [ ] I count and report every variation I tried, and adjust for multiple tests.
- [ ] Overlapping and same-day results are treated as linked, not independent.
- [ ] Costs are included, and results are shown with and without them.
