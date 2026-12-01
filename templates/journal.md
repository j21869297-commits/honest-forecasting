# Forecast journal

> Educational only — not investment advice; no trading.
> One row per forecast, written before the answer exists. Never edit or delete a row; corrections are new rows that point to the old one. Use one fixed time zone (for example UTC) for every time. A spreadsheet-ready header is in [journal.csv](journal.csv).

## Forecasts (never edited)

| Column | What to write |
|---|---|
| forecast_id | Unique label: item + day 0 + model version |
| model_version | Name and version of the frozen model |
| day0 | The forecast day; only information known by its cut-off may be used |
| item | What is forecast |
| forecast_chance | Chance from 0 to 1 that the target happens; empty if declined |
| direction | up / down / none |
| no_forecast_reason | Why the model declined, if it did |
| key_inputs | Short list of input values |
| why | One line: what pushed the chance up or down |
| baseline_guesses | What each baseline guessed for this row |
| recorded_at | Exact time the row was written |
| live | yes if recorded before the deadline, otherwise no |
| fingerprint | Hash of the row contents (optional but recommended) |
| corrects_id | Only for correction rows: the forecast_id being corrected |

### Example row (made up, for illustration only)

| forecast_id | model_version | day0 | item | forecast_chance | direction | no_forecast_reason | key_inputs | why | baseline_guesses | recorded_at | live | fingerprint | corrects_id |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| EXAMPLECO-day0-demo-v1 | demo-v1 | Day 0 of week 1 | Example Co. | 0.53 | up | | 5-day move vs market −3.1%; no announcement | Fell behind the market without news, so the rule leans "bounce back" | always yes: up; follow today: down | Day 0, 2 hours after close | yes | (hash) | |

## Answers (separate table)

| Column | What to write |
|---|---|
| forecast_id | Links to the forecast row |
| horizon | For example 5 trading days |
| end_day | The last day of the horizon |
| actual_outcome | For example the item's return minus the market's, added up over the horizon |
| hit | 1 if right, 0 if wrong (using the pre-registered rule) |
| baseline_hits | Hit or miss for each baseline |
| resolved_at | When the answer was written |

## Days (one row per forecast day)

| Column | What to write |
|---|---|
| day0 | The forecast day |
| status | recorded / missed |
| reason | Why it was missed (missed days are never back-filled) |
| rows_written | How many forecast rows were written |
