# 01. Why most backtests lie

> Educational only — not investment advice; no trading.

A **backtest** asks: "If I had used this rule in the past, how would it have done?" It is the natural first step for any forecasting idea. It is also the step where most people fool themselves, usually without meaning to.

A backtest rarely lies on purpose. It lies because the person running it knows how the story ended, and that knowledge leaks into the test in small, hard-to-see ways.

## The honest starting point: expect a coin flip

Before you test anything, set your expectation correctly.

In one personal forecasting lab, every idea tested on past data was asked the same simple question: will this stock do better or worse than the overall market over the next five trading days? The ideas included the tone of company announcements, the tone of news headlines, price momentum, ranking hundreds of stocks by price patterns, the drift after earnings surprises, insider buying, the days around big economic reports, and several ideas taken from published finance research.

**Every one of them scored about 50%.** That is the same as flipping a coin. None passed the bar that had been set for it in advance.

The few real patterns that did show up, such as the big price jump on the day of the news itself, were already over by the time a forecast could be made. You cannot trade on a move that happened before you could have known about it.

This is what careful testing usually finds: markets are full of people hunting the same patterns, so easy ones disappear. The lesson carries over to other fields: **treat "about as good as chance" as the default, and anything better as a claim that needs strong evidence.**

## Five ways a backtest flatters an idea

### 1. It knows the future

A backtest can accidentally use information that was not available on the forecast day: a price revised the next morning, a news story added to an archive weeks later, a quietly updated estimate. (Chapter 06 covers this.)

### 2. It was tried many times

If you test twenty ideas, one of them will probably look "significant" by luck alone. If you then report only that one, you have found noise and called it a discovery. The same happens when you try one idea with twenty different settings and keep the best.

### 3. It studies only the winners

If you test on the companies that are large and successful *today*, you have quietly removed every company that shrank, went bankrupt or was bought out. Your history is rosier than the real past.

### 4. It forgets costs and frictions

A tiny edge before costs can become a loss after them. Many "edges" in short-term trading are smaller than a realistic estimate of trading costs.

### 5. It chooses the scoring after seeing the results

"It did not beat the market, but look at the hit rate in the second half of 2019." When the measure of success is chosen after the results are in, almost anything can be made to look good.

## A real example of a misleading number

In the same lab, one study found a result with a strong-looking statistic (a t-value of about −3, which usually means "very unlikely to be chance"). It seemed to show that stocks with the worst reaction to earnings went on to do *better* over the next month: a reversal.

Before testing that reversal on new data, the numbers were looked at again. The strong statistic had been computed **after subtracting trading costs**. The cost itself pushed every monthly number in the same direction. Before costs, the reversal was small and well within the range of chance. A quick calculation showed that even if the effect were real, the planned test had only about a 4% chance of confirming it.

The test was cancelled. **Lesson: before you get excited about a number, ask what produced it.**

## So why backtest at all?

Because it is still useful, as long as you know its limits.

| A backtest can | A backtest cannot |
|---|---|
| Kill bad ideas cheaply | Prove a good idea works |
| Show that your rules run without errors | Tell you how the idea will do on data nobody has seen |
| Give a rough idea of how often the rule fires | Remove the bias of someone who already knows the history |
| Show whether the idea beats simple baselines on the past | Replace a forward test on fresh data |

The only fully honest test is a **forward test**: make forecasts *before* the answers exist, write them down where they cannot be changed, and score them later. The rest of this guide is about doing that well.

> The mindset in one sentence: assume your idea does not work, and design the test so that it would have to *prove* you wrong.

## Checklist

- [ ] I expect my idea to score about the same as chance, and I will treat a better score as a claim to be tested, not a fact.
- [ ] I know how many ideas and settings I have already tried, and I will say so.
- [ ] I have checked whether my data only includes today's survivors.
- [ ] I will include realistic costs, and report results both with and without them.
- [ ] I will decide how success is measured before I look at results.
- [ ] I understand that a backtest can reject an idea but cannot prove it.
- [ ] I plan a forward test on data that does not exist yet.
