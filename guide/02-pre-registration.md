# 02. Pre-registration

> Educational only — not investment advice; no trading.

A **pre-registration** is a short document that says, before you see any results:

- what question you are asking,
- exactly how you will answer it,
- what result would count as a pass, and what would count as a fail.

Then you lock it, and do not change it based on what you see. It sounds bureaucratic, but it is the most effective way to stop moving the goalposts.

## Why it works

Without one, every choice made after seeing data (which period, which stocks, which measure, which threshold) is a chance to nudge the result. Each nudge feels reasonable; together they turn noise into a "finding". With a pre-registration, those choices were made before you knew which way they would push.

## What goes in it

The [pre-registration template](../templates/pre-registration.md) has all the sections. The important ones are:

### 1. What you already know (honest disclosure)

Write down what you have *already seen*: the data, a similar test, the chart that gave you the idea. Also list earlier evidence *against* your idea, for example "an earlier study found this signal scored 0.49 on the same stocks" or "published research says this effect has mostly faded in large companies". If you honestly expect the idea to fail, say so. "Expected result: probably no better than chance" is a perfectly good line.

### 2. The exact question

Say precisely what you are predicting. Not "will tech stocks go up?", but something like:

- the target: the stock's return minus the market index return, added up over trading days 1 to 5 after the forecast day,
- what counts as a hit: forecast says 50% or more **and** the stock beat the market, or forecast says less than 50% **and** it did not,
- what happens with ties: a result of exactly zero counts as "did not beat the market".

Decide the boring edge cases now. They will come up.

### 3. The data and the time period

Which data, from where, for which dates. Which items are included and excluded. What happens when data is missing.

### 4. The rule or model

Describe it so precisely that someone else could follow it and get the same forecasts. If it has settings, write the values down.

### 5. The main measure and the pass mark

Pick **one** main measure per idea (for example, "hit rate minus 50%"). State the pass mark in full, for example:

- the lower end of the 95% uncertainty range is above zero, **and**
- the hit rate is higher than the "always guess it beats the market" baseline.

Also state what the fail cases are called: "can't tell apart from chance" (the range includes zero) and "wrong direction" (the whole range is below zero). Do not create a "nearly passed" category.

### 6. Several ideas at once

If you test several ideas together, say how you will adjust for it. A common method is the **Holm correction**, which raises the bar for each test so five ideas do not give you five chances to get lucky. The plain rule: **the more ideas you test at once, the stronger each result must be.**

### 7. When the final verdict happens

Fix the verdict point in advance so it cannot be extended after peeking. One workable rule: "at least 300 scored forecasts **and** six months; if fewer than 300 by then, wait until there are, but no longer than 24 months." Until then, results are labelled "too early to conclude".

### 8. What you will not do

List the things you promise not to change: the time window, the thresholds, the definitions. If you later want to change any of them, that is a new pre-registration with a new name.

## Locking it

You need proof the document existed, unchanged, before the results:

- email it to a friend or to yourself, and do not edit it again;
- save it in a version-control history (a system that records every change with a time);
- compute a **fingerprint** (a hash, a short code that changes completely if even one character of the file changes) and write the fingerprint somewhere public or dated.

Lock the pre-registration **on its own**, before writing any code or calculations for the test.

## When you discover a mistake

In one lab, a rule was defined as "stocks with no news in the last five days". Before it went live, a dry run showed that every stock had news every day, so the rule could never forecast. The honest fix was:

1. keep the original document, renamed (for example "original"), unchanged;
2. write a new version with a new name;
3. explain at the top what was wrong, what had been looked at (only the count of news items, never any results), and confirm the old version never produced a forecast.

Changing a plan is allowed. Changing it *quietly* is not.

## Checklist

- [ ] I wrote down what I already knew, including evidence against my idea.
- [ ] I stated my honest expectation, even if it is "probably fails".
- [ ] The question, target, hit rule and tie rule are exact.
- [ ] Data, dates, inclusions and exclusions are written down.
- [ ] The rule is precise enough for someone else to reproduce.
- [ ] There is one main measure per idea, with an exact pass mark and named fail cases.
- [ ] If I test several ideas, I raised the bar to account for it.
- [ ] The date or sample size for the formal verdict is fixed and cannot be extended.
- [ ] The document is locked and dated before any test calculations.
- [ ] Any later change keeps the original and gets a new name and an explanation.
