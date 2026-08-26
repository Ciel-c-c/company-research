# Source Ranking and Evidence Discipline

## Grades

| Grade | Typical source | Appropriate use |
|---|---|---|
| A | Regulator filing, audited report, exchange disclosure, court record, patent/regulatory database | Direct facts within its exact scope and period |
| B | Company IR release/transcript; government or recognized industry dataset; named customer/supplier disclosure | Company claims and authoritative operating evidence, with incentive noted |
| C | Reputable research firm, credit rating report, named analyst/model with disclosed method | Source estimates and interpretation |
| D | High-quality journalism, trade press, expert interview, channel check | Leads, events, and triangulation; rarely a sole quantitative anchor |
| E | Aggregator, anonymous post, unsourced database, search snippet, model inference | Discovery only or explicitly weak signal |

A company source can be authoritative about what management said, but not automatically independent proof that the claim is true.

## Source-group independence

Two URLs are independent only when their underlying evidence-generation paths differ. Articles citing the same filing, press release, survey, or analyst dataset form one source group. Identify the origin where possible. For a material quantitative claim:

1. seek two independent source groups;
2. prefer at least one A or B source;
3. record period, unit, currency, perimeter, and whether actual/forecast;
4. if only one group exists, label it single-source and lower confidence.

## Epistemic labels

- `Fact`: directly supported within the cited source's scope.
- `Source estimate`: a number or judgment estimated by a named source.
- `Report inference`: this report's calculation or interpretation from cited inputs.
- `Scenario assumption`: a forward input, not a prediction or fact.

Use `High` confidence for multiple strong, consistent and relevant sources; `Medium` for good but incomplete or partly indirect evidence; `Low` for single-source, stale, weak, conflicting, or assumption-sensitive support.

## Conflict protocol

Never silently select, average, or harmonize conflicting numbers. Record both in the conflict log and test:

- legal entity, segment, product, customer, or geography perimeter;
- calendar versus fiscal period, quarter versus year, point-in-time versus average;
- gross versus net, GAAP/IFRS versus adjusted, nominal versus constant currency;
- actual, target, forecast, shipment, capacity, sell-in, sell-through, or installed base;
- sampling, methodology, sponsor incentives, and revision date.

Resolve only when one definition clearly matches the claim. Otherwise keep a range or competing estimates and reduce confidence.

## Citation contract

Place citations next to the sentence supported. Include publisher, title, publication date, access link, and relevant page/section for long filings when available. A citation must support the exact proposition; source quantity does not repair source mismatch.

For unavailable data write `Not publicly disclosed`. Never turn a search snippet, absent result, company existence, patent count, target, capacity, or market rumor into an achieved operating fact.
