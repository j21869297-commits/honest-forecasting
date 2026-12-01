# 08. Learning from misses

> Educational only — not investment advice; no trading.

Misses show where your idea breaks. The trap is "learning" in a way that quietly tunes the frozen model to the past, which ruins the forward test.

The rule that keeps it safe:

> **People learn from the misses. The frozen model does not.** Any improvement becomes a new, separately named, pre-registered version.

## Where it went wrong

Start with simple breakdowns of the scored forecasts:

| Break down by | Question it answers |
|---|---|
| Item | Is the model consistently wrong on some items? |
| Type of event or news | Does it fail after certain kinds of announcement? |
| Confidence band | Are its most confident forecasts actually more often right? |
| Time period | Did it work in some months and not others? |
| Biggest misses | Which forecasts were most confidently wrong? |

Be careful with small groups. A group with 8 forecasts and 2 hits tells you almost nothing. Mark any group under about 30 as "look only".

## Why this number

For each forecast, keep a short note of which inputs pushed the chance up or down, and roughly how much. For a bad miss, you can then see whether one input dominated, an input looked wrong, or the model had nothing useful to go on.

## Why it moved

For unusually large outcomes, it helps to ask what actually happened. One lab built a simple routine for this:

1. **Find big moves.** A move counted as big if it was more than 2.5 times the item's usual daily move and at least 2%.
2. **Collect what came out in the right window.** For a move on day D, only items released between the previous close and D's close can explain it.
3. **Suggest a likely cause, with an honest confidence level.** High only if the information is clearly about the company, timed precisely, and points the same way as the move.
4. **Refuse to invent.** If nothing fits, the answer is "no likely news found", not a guess.
5. **Downgrade when many items moved together.** If four or more items moved sharply on the same day, the cause was probably market-wide, so news-only explanations were capped at medium confidence.

Then it **checked itself by hand**. A first random sample of ten was used to find problems (preview articles mistaken for results, articles that only reported the price move pushing out the real cause, automated template articles not filtered). The rules were fixed, and only then was a **second, fresh sample** drawn and scored. The first sample did not count, because it had been used to design the fix.

The second sample showed: high-confidence explanations were right 3 out of 3; medium-confidence ones were right 0 out of 4; low-confidence ones correctly made no claim 3 out of 3. So "high" was mostly trustworthy, and "medium" should be read only as "here is what was in the news at the time".

Other lessons from that check:

- keyword rules miss many phrasings, so a summary label can be misleading;
- a "beat" on one earnings measure can come with a miss on another, and the stock falls; a label based on one number misleads;
- a headline's tone is not the same as its effect on the price.

These explanations are **descriptive only**. They were never fed back into the frozen models.

## Writing a post-mortem

Use the [post-mortem template](../templates/post-mortem.md) for each batch or period. A good post-mortem:

- states the facts first (what was forecast, what happened, scores against baselines);
- separates "data or process error" from "the model was just wrong";
- lists the biggest misses with a cause and an honest confidence level;
- ends with ideas for **new** versions, each one a sentence long, not changes to the current one.

### Data or process errors

These are different from model errors. If a price was wrong, a forecast was recorded late, or an announcement was assigned to the wrong day, write it down and fix the **process**. Do not rewrite past journal rows; add a note that points to them. If the fix changes future outputs, that is a new model version.

## Turning a lesson into a new version

1. Write the idea down in one sentence.
2. Check whether you have already seen evidence for or against it. Write that down.
3. Write a new pre-registration (chapter 02) with a new name.
4. Freeze it (chapter 03) and run it **alongside** the old version.
5. Wait for the formal verdict date you set in advance.

Note that an idea born from looking at misses has, by definition, already seen that data. It can only be judged on data that arrives after it is frozen.

## When you will know

Fix the verdict point in advance, for example "at least 300 scored live forecasts and six months". Until then, every report says **"too early to conclude"**, however the numbers look. Early numbers swing wildly, and acting on them is how goalposts move.

## Checklist

- [ ] Misses are broken down by item, event type, confidence and period; small groups are marked "look only".
- [ ] Each forecast has a short "why this number" explanation.
- [ ] Explanations of big moves use only information from the right time window.
- [ ] "No likely cause found" is an allowed answer; nothing is invented.
- [ ] Explanation rules were checked on a fresh sample not used to design them.
- [ ] Data and process errors are logged separately from model errors; past rows are not rewritten.
- [ ] Lessons become new pre-registered versions, never changes to the frozen model.
- [ ] Until the fixed verdict point, results are labelled "too early to conclude".
