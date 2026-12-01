# 03. Freeze the model

> Educational only — not investment advice; no trading.

Once you start making real forecasts, the model that makes them must stop changing. This is called **freezing** the model.

A frozen model has its rules and settings fixed on a known date. It is not retrained, re-tuned or "improved" while it is being tested. If you want to change it, you make a **new model with a new name**, and the old one keeps running unchanged next to it.

## Why freezing matters

Imagine you adjust a setting every week to fix last week's misses. After six months the model fits those six months beautifully, but there is no data left that it was not tuned on.

That is the forward-test version of the backtest problem in chapter 01. Freezing prevents it.

## What "frozen" covers

Write all of these down and keep them fixed:

| Part | Example |
|---|---|
| The inputs | "Eight price-pattern measures, ranked across the stocks, plus the average news tone of the last five days" |
| How inputs are cleaned | "Extreme values trimmed at the 1st and 99th percentile; missing values set to the middle" |
| Any fitted numbers | Weights, averages and spreads computed from the training data, stored once |
| The training period | "Only data whose answers were known by a fixed cut-off date" |
| The output | "A chance from 0 to 1 that the stock beats the market over the next five trading days" |
| When it makes no forecast | "No forecast when there was no company announcement; the reason is recorded" |

Store the fitted numbers in a file or a sheet, write the date, and fingerprint it (a hash, see chapter 02). If the file is ever edited, the fingerprint will no longer match, on purpose.

## Name every version

Give each model a name that includes a version, such as "daily-momentum-v1". The name goes on every forecast it makes.

Rules for versions:

- **A change of any kind makes a new version.** New input, different threshold, different data cleaning, bug fix that changes outputs: new name.
- **The old version keeps running.** You need it as a comparison. If you stop it, you can no longer say whether the new version is better on the same days.
- **Both versions are scored separately**, and compared on the same set of days and items.
- **The new version starts from its own first day.** It does not get back-filled forecasts for days before it existed.

## Changing only one thing at a time

When you make a new version, change as little as possible. One lab built a second version of its models that changed **only** how the data was prepared: fixing how stock spin-offs were counted, treating early-closing market days correctly, and filtering out news headlines that were not about the company. The inputs, the model type and every setting stayed the same.

That way, any difference between version 1 and version 2 can only come from the data fixes. If you change five things at once and the result improves, you do not know which change helped, or whether it was luck.

The same lab wrote down its honest expectation before freezing version 2: the fixes touched only a small part of the data, so the two versions would probably be impossible to tell apart, and both would probably score about 50%. That expectation is part of the record.

## Simple rules are models too

Not every model is a fitted equation. A rule like "among the stocks with no company announcement in the last five days, pick the five that fell furthest behind the market and guess they will bounce back" is a model. It has settings (five days, five stocks) and it must be frozen just the same.

Simple rules have one advantage: there is nothing to fit, so there is nothing to over-fit. They are a good place to start.

## Combining models

You might want to combine two frozen models, for example "only forecast when both models agree". That is fine, but:

- the combination is itself a new model with its own name and its own pre-registration;
- the two original models keep running and being scored as before;
- the combination rule is fixed in advance (for example, you may not switch from "both agree" to "average the chances" after seeing results);
- write down what you expect, including the practical side. If one of the models only forecasts in a few weeks of each month, the combination will collect answers slowly and may still be "too early to conclude" for a long time.

## What freezing does not mean

Freezing does not mean you stop learning. You can study the misses, form new ideas and write new pre-registrations (see chapter 08). What you may not do is let those lessons leak back into the model that is currently being judged.

## Checklist

- [ ] Every input, cleaning step, fitted number, training cut-off and output is written down.
- [ ] The fitted numbers are saved once, dated and fingerprinted.
- [ ] Every forecast carries the model name and version.
- [ ] Any change, including a bug fix that changes outputs, creates a new version.
- [ ] Old versions keep running so new ones can be compared on the same days.
- [ ] New versions start from their own first day, with no back-filled forecasts.
- [ ] A new version changes as few things as possible, and I wrote down what I expect.
- [ ] Combinations of models are treated as new models with their own fixed rules.
