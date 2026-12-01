# 09. Data sources and licences

> Educational only — not investment advice; no trading. This chapter is general information, not legal advice. Always read each provider's own terms.

Every forecast is only as honest as its data. This chapter covers two things: knowing **where your data came from and how good it is**, and knowing **what you are allowed to do with it**.

## Keep a source register

For every data source you use, keep one line in a table. The register is short, but it answers most questions a careful reader will ask.

| Column | Example |
|---|---|
| What | Daily prices, company filings, news headlines, economic release dates |
| Source | Name and address of the provider |
| Used for | "Daily forecasts" or "research only" |
| Time stamps | Exact time, minute, or date only |
| Revisions | Does the provider change past values? |
| Licence or terms | Link and a one-line summary |
| Allowed use | Personal, non-commercial, commercial, redistribution |
| Access rules | Request limits, identification required |
| Known problems | Errors found, gaps, mixed-in unrelated items |
| Cross-check | A second source used to verify it, if any |

## Common kinds of source

| Kind | Typical strengths | Typical problems |
|---|---|---|
| Free price feeds | Easy, broad coverage | Unofficial, personal use only, values revised, corporate events mis-recorded |
| Official public filings (for example, a securities regulator's filing system) | Exact release times, free, authoritative | Identification and request-rate rules; raw text needs work |
| Government economic data | Reliable, release calendars available | Some series belong to third parties with their own terms |
| News feeds and archives | Rich information | Date-only time stamps, unrelated items mixed in, uneven coverage, headline copyright |
| Pre-trained text-scoring models | Ready to use | Often non-commercial licences; scores reflect wording, not price impact |
| Academic datasets | Large histories | Often non-commercial, attribution required |

## Data quality habits

- **Cross-check against a second source.** Compare a sample of values. Write down known differences instead of quietly "fixing" them. Decide in advance which source wins.
- **Know what a field really means.** "Reported earnings" may be an adjusted figure rather than the official accounting figure. Compare like with like.
- **Watch for corporate events.** Splits, reverse splits and spin-offs are often mis-recorded and can create fake one-day returns.
- **Check coverage over time.** A news archive may stop covering some items after a certain year. Then "no news" just means "no data". Restrict a study to the periods where coverage is real.
- **Filter unrelated items.** News searches by company name pick up stories that are not about the company (for example, a stadium named after a bank). In one lab, roughly a sixth to a third of live headlines for some items were unrelated.
- **Record when you fetched each value**, so you can rebuild what was known at each point in time (see chapter 06).
- **If an update fails, skip the day.** Do not forecast on incomplete data.

## Licences in plain words

You are responsible for following each provider's terms. Common patterns:

- **Personal / internal use only.** Many free price feeds allow only personal research. Results built from them should be viewed privately, not republished.
- **Non-commercial (often marked "NC").** Some datasets and models carry licences such as CC BY-NC 4.0. You may not use them for commercial purposes.
- **Derived numbers may inherit restrictions.** If you fit a model on a non-commercial dataset, its fitted numbers and summary statistics may carry the same restriction. When sharing a project, list such files separately and mark them clearly.
- **Attribution required.** Many open licences let you use data freely as long as you credit the source and link to it.
- **Share-alike (often "SA").** Anything you build and share must use the same licence.
- **Headlines and articles belong to their publishers.** Keep news text local; do not republish it.

When you publish your work, include only what you are allowed to share. Usually that means your methods, your own code or documents, and perhaps summary results, but **not** the raw data.

## Access manners

- Follow each provider's **request-rate limits**, and stay well below them.
- Some official sources ask automated tools to **identify themselves** with an application name and a contact address. Use your own, and never put it in a shared or public file.
- Check a site's robots rules before collecting from it.
- Keep **access keys** out of any shared file: use private settings that are excluded from anything you publish.

## Privacy

A forecast journal can reveal personal habits and interests. Keep personal records (your journal, your ledger, your notes) private unless you have a reason to share them. When sharing, remove names, contact details, account identifiers and file locations.

## Checklist

- [ ] Every source is listed in a register with its use, time stamps, revisions, licence and known problems.
- [ ] Important data is cross-checked against a second source, and differences are written down.
- [ ] I know what each key field really measures.
- [ ] Corporate events and coverage gaps are checked.
- [ ] Fetch times are recorded for point-in-time use.
- [ ] I follow each provider's terms, including personal-use and non-commercial limits.
- [ ] Files derived from restricted data are marked and not shared beyond what is allowed.
- [ ] Request limits and identification rules are respected; keys are never in shared files.
- [ ] Personal records stay private, and shared material contains no personal data.
