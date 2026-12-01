# 04. The forecast journal

> Educational only — not investment advice; no trading.

A **forecast journal** is a record of every forecast, written down at the moment it is made, before the answer exists, and never changed afterwards.

It is the heart of a forward test. A backtest can always be re-run with small changes. A journal cannot: what was written on Monday stays written on Monday.

## What one entry contains

Each forecast gets one row. The [journal template](../templates/journal.md) lists the columns; the essentials are:

| Column | Why it is there |
|---|---|
| Forecast ID | A unique label, for example item + date + model version |
| Model name and version | So you know which frozen model made it |
| Forecast date ("day 0") | The day whose information the forecast may use |
| Item | What is being forecast (a stock, a product, a match) |
| Forecast | The chance (for example 0.53) or the direction |
| No-forecast reason | When the model declines to forecast, say why |
| Inputs and reasons | The key inputs, so you can later see why it said what it said |
| Recorded at | The exact time the row was written, in one fixed time zone |
| Live? | Whether it was recorded soon enough to count (see below) |
| Fingerprint | A hash of the row, so any later edit can be detected |

Answers go in a **separate** table or sheet: the actual outcome, whether it was a hit, and how each baseline did. The forecast row itself is never touched when the answer arrives.

## Making it hard to change

Pick the strongest option you can manage:

1. **A rule you keep.** Never edit or delete a row. Corrections are new rows that point to the old one.
2. **A tool that refuses edits.** Many databases can be set to reject changes and deletions on a table. A spreadsheet can be protected, though that is weak.
3. **Fingerprints.** Compute a hash of each row's contents. Re-check them regularly. If one no longer matches, the row was changed.
4. **An append-only ledger in a dated history.** Keep a short line per forecast (ID, item, forecast, fingerprint, time recorded) in a plain text file, and save it regularly in version control or another system that keeps a dated history. That history shows exactly what was added and when.

Be honest about limits: whoever controls the database can remove its protections. The real proof is a dated outside record, such as that ledger history, that existed before the answers did. Keep the ledger small, free of news text and personal data, and private if your journal is private.

## Two timing rules that keep scores honest

### Rule 1: No back-filling

If a day is missed (the computer was off, the data failed to load), that day stays empty. Mark it "missed" and write the reason. Never go back and make the forecast later.

Why so strict? Because a forecast made late can use information that was not there at the time, even if you are careful. In one lab, the reasons found included:

- trading volume figures that the data provider kept revising for hours after the market closed,
- news websites adding articles to their archive after the fact,
- earnings estimates that were updated later and stored without the update time.

Each of these makes a late forecast look slightly better than a real one could have been.

One exception is reasonable: if the run fails in the morning and succeeds later the *same* day, and that day is still the latest one with complete data, it may be recorded normally. That is a retry, not a back-fill.

### Rule 2: "Live" or not

Set a deadline, and mark each forecast as **live** only if it was recorded before that deadline. For example: within 24 hours of the market close that the forecast is based on.

Late rows are kept, but scored separately and never mixed into the official score.

Some uses need a stricter deadline. A row recorded *after* the next morning's opening cannot be used for a simulated trade at that opening: at the moment of entry it did not exist. One lab excluded any batch with even one such row.

Expect the first days to be messy. The very first run in one lab happened more than 24 hours after the close it used, so the whole first batch was correctly marked "not live" and did not count.

## When the model has nothing to say

Record a row anyway, with an empty forecast and a reason ("no company announcement today", "price data incomplete"). This shows the model was asked on every day, not only the easy ones, and lets you measure **coverage**: how often it actually forecasts.

## A tiny paper version

You do not need software. A bound notebook with numbered pages, written in pen, with the date and time on each entry, and a photo of each page sent to yourself by email the same day, is a perfectly good journal for a small project.

## Checklist

- [ ] Every forecast is written down before its answer exists, with model name and version.
- [ ] Answers are stored separately; forecast rows are never edited.
- [ ] Rows cannot be changed easily, and any change would be detectable (fingerprints or dated history).
- [ ] A short ledger is kept in a dated history, without text I may not publish.
- [ ] Missed days stay missed, with a written reason; nothing is back-filled.
- [ ] Each row says whether it was recorded in time to count as live; late rows are scored separately.
- [ ] Declined forecasts are recorded with a reason, so coverage can be measured.
- [ ] All times use one fixed time zone.
