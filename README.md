# Honest Forecasting

> **Educational only — not investment advice; no trading.**
> This guide teaches how to *test* forecasting ideas fairly. It does not recommend any stock, strategy, product or service, and nothing here tells you to buy or sell anything. If you use these methods on real markets, any decision you make is your own.

## What this is

A short, plain-language guide to one question:

**How do you find out whether a forecasting idea really works, without fooling yourself or anyone else?**

The examples come from stock prices ("will this stock beat the market over the next five trading days?"), because that is where self-deception is easiest and most expensive. But the same rules apply to forecasting sales, sports results, weather, election outcomes or anything else where you make a guess today and learn the answer later.

The guide does not depend on any app, programming language or tool. Everything can be done with a spreadsheet, a notebook, or pen and paper. There is no code in it, only tables, lists and a few formulas written out in words.

## Who it is for

- People who have an idea ("stocks that fell a lot without news tend to bounce back") and want to test it properly.
- People who have seen an impressive backtest and want to know what questions to ask.
- Students and self-learners who want a practical introduction to forecast evaluation.
- Anyone building a small research project who wants it to stay honest as it grows.

You do not need to be a statistician. Where a statistical idea is needed, it is explained in everyday words first.

## The short version

1. **Most backtests flatter the idea.** Expect your idea to score about the same as a coin flip, and treat anything better as a claim that needs proof.
2. **Write the rules down before you look.** A pre-registration fixes the question, the data, the scoring and the pass mark in advance.
3. **Freeze the model.** Once it is tested, it does not change. A change is a new model with a new name.
4. **Record every forecast before the answer exists**, in a journal you cannot quietly edit.
5. **Score against dumb baselines** and with a range of uncertainty, not a single flattering number.
6. **Know the common traps**: look-ahead bias, survivorship bias, data snooping, overlapping windows, data that was revised later, and costs.
7. **If you simulate money, keep it honest**: fixed exits and every open position valued at today's price.
8. **Learn from misses without moving the goalposts.**
9. **Respect data licences** and say where your data came from.

## How to read it

The chapters are in the order you would actually do the work. Read them in order the first time. Each one ends with a **Checklist** you can copy into your own notes.

| # | Chapter | What you get |
|---|---|---|
| 01 | [Why most backtests lie](guide/01-why-most-backtests-lie.md) | The mindset: why "it worked on history" proves little |
| 02 | [Pre-registration](guide/02-pre-registration.md) | How to lock your question and pass mark before seeing results |
| 03 | [Freeze the model](guide/03-freeze-the-model.md) | Versions, names and why you never tweak a live model |
| 04 | [The forecast journal](guide/04-journal.md) | A record of forecasts that cannot be changed afterwards |
| 05 | [Scoring](guide/05-scoring.md) | Hit rate, AUC, calibration, baselines, uncertainty ranges, the coin-flip check |
| 06 | [Pitfalls](guide/06-pitfalls.md) | The traps that make bad ideas look good |
| 07 | [Paper-trading rules](guide/07-paper-trading-rules.md) | Pretend-money accounts that cannot hide losses |
| 08 | [Learning from misses](guide/08-learning-from-misses.md) | Post-mortems that teach without cheating |
| 09 | [Data sources and licences](guide/09-data-sources-and-licenses.md) | Where data comes from, what you may do with it |

Blank templates you can copy straight away:

| Template | Use it for |
|---|---|
| [Pre-registration](templates/pre-registration.md) | Locking an idea before testing it |
| [Forecast journal](templates/journal.md) | Columns for a journal, with one made-up example row |
| [Forecast journal (CSV header)](templates/journal.csv) | The same columns ready to paste into a spreadsheet |
| [Scorecard](templates/scorecard.md) | Reporting results against baselines |
| [Post-mortem](templates/post-mortem.md) | Reviewing a batch of misses |

## What this guide is not

- It is **not** a list of strategies that work. It is a method for checking whether one does.
- It is **not** financial, legal or tax advice. The chapter on data licences is general information only.
- It does **not** promise that careful testing will find something profitable. The honest result of careful testing is very often "no better than chance", and that is a useful answer.

## Licence

Text and templates are licensed under [CC BY 4.0](LICENSE). You may copy, adapt and share them, including commercially, as long as you give credit to "The honest-forecasting contributors" and indicate if you made changes.

---

Lessons drawn from building a personal forecasting lab.
