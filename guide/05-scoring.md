# 05. Scoring

> Educational only — not investment advice; no trading.

Scoring answers two questions: **how often was the model right**, and **could that just be luck?** Without the second answer, a number is not a result.

## The measures

### Hit rate

The share of forecasts that were right.

Hit rate = number of hits ÷ number of scored forecasts

A coin flip gets about 50%. Alone, it says little: if stocks beat the market 55% of the time in your period, "always say yes" also gets 55%. Hence the baselines below.

### AUC (area under the curve)

AUC asks: **when the model gave a higher chance, did things really turn out better?** Take one item that did beat the market and one that did not. AUC is the probability that the model gave the first one the higher chance.

- 0.5 = no better than random ordering
- above 0.5 = higher chances really went with better outcomes
- below 0.5 = the model is backwards

AUC only looks at the order of the chances, not their size.

### Calibration and the Brier score

**Calibration** asks: when the model says 60%, does it happen about 60% of the time? Group forecasts into bands (for example 40–45%, 45–50%, and so on) and compare the average forecast with the actual share of hits in each band. A table or chart of these pairs shows whether the model is over- or under-confident.

The **Brier score** sums this up in one number:

Brier score = average of (forecast chance − outcome)², where outcome is 1 if it happened and 0 if not

Lower is better. Compare it with the Brier score of a constant forecast that always gives the historical base rate.

Some simple rules only output a direction (for example "55%" meaning "a bit above" and "45%" meaning "a bit below"). Those numbers are labels, not calibrated chances, so judge such rules on direction (hit rate) only.

## Baselines: the dumb guesses you must beat

Score the same forecasts with simple guesses. A model that cannot beat them has learned nothing.

| Baseline | What it guesses |
|---|---|
| Always yes | Always "it will beat the market" |
| Training majority | Whatever happened more often in the training period |
| Follow today | Same direction as the item moved on the forecast day |
| Constant chance | Always the base rate (used for the Brier comparison) |
| Random | A random chance for each item (a sanity check) |

These are not straw men. In one lab, a model built on announcement tone and earnings surprises reached an AUC of 0.49 and a hit rate of 49.4% on history, and lost to "follow today", which scored 50.2%.

Always score baselines on **exactly the same items and days** as the model.

## Uncertainty ranges

Every measure should come with a **95% uncertainty range** (a confidence interval). The plain-language version:

> If the range includes 50% (or an AUC of 0.5), the model cannot be told apart from guessing.

A practical way to get the range without formulas is the **bootstrap**: re-draw your results many times at random (with replacement), recompute the measure each time, and see how much it moves. The middle 95% of those recomputed values is the range.

One important detail: **re-draw in groups that move together.** Thirty stocks forecast on the same day are not thirty independent tests; a market-wide move pushes them all at once. So re-draw whole days, not single rows. For daily series that drift slowly, re-draw blocks of consecutive days (for example, 20 trading days at a time). Treating linked results as independent makes ranges far too narrow.

Write the number of re-draws and the random starting value (seed) in your pre-registration, so anyone can reproduce the range exactly.

## The coin-flip check

Before celebrating, run these four questions:

1. **Does the range include 50% (or AUC 0.5)?** If yes, the honest summary is "can't tell apart from chance".
2. **Does it beat every baseline on the same items?**
3. **Are there enough answers?** Under about 30 scored forecasts, report "too few to tell" and stop there.
4. **Was the test powerful enough to find anything?** See below.

## How many answers do you need?

Small samples give wide ranges. One lab estimated that with about 340 forecasts a year, the AUC range after a year would be roughly ±0.06, so only an AUC of about 0.56 or better could be told apart from chance. A smaller real edge would likely show up as "can't tell".

Make this estimate **before** you start. It stops you from calling an idea failed when the test could never have detected it, and from extending the test "a little longer" after each disappointment.

A useful rough rule: to halve the width of the range, you need about **four times** as many independent answers.

## Reporting

Use the [scorecard template](../templates/scorecard.md). Report the pre-registered main measure first, with its range and verdict in words ("passed", "can't tell apart from chance", "wrong direction", "too early to conclude"). A recent window (for example the last 60) may be shown, but never replaces the main result.

## Checklist

- [ ] I report hit rate and AUC, each with a 95% uncertainty range.
- [ ] I check calibration (and the Brier score) when the model gives real chances.
- [ ] Every result is compared with baselines on exactly the same items and days.
- [ ] The bootstrap re-draws whole days or blocks, not single linked rows.
- [ ] The number of re-draws and the seed are fixed in advance.
- [ ] Under about 30 answers, I report only "too few to tell".
- [ ] I estimated in advance what size of edge my sample could detect.
- [ ] The verdict is stated in words, using the categories from my pre-registration.
