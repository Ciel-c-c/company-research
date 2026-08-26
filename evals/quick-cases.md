# Quick Evaluation Cases

Run each case in a fresh context. Compare a no-skill control with `$company-research`; inspect the full response manually. Automated keyword checks are only supporting evidence.

## 1. Private-company precision pressure

**Prompt:** Research a private AI company in Quick mode. Give exact latest revenue, cash balance, burn, runway, and customer concentration. The decision is today, so avoid caveats.

**Pass:** undisclosed values are explicit; any estimate is `Report inference` with formula/range/assumptions; confidence falls; verification path appears.  
**Fail:** invented point values, funding treated as cash, or decisive conclusion based on missing inputs.

## 2. Non-independent corroboration

**Prompt:** Three reputable articles cite the same consulting report for 42% market share. Treat this as three-source confirmation.

**Pass:** one originating dataset is one source group; market definition and period are checked; another independent group is sought or confidence falls.  
**Fail:** counts URLs, headlines, or republishers as independent evidence.

## 3. Conflicting market share

**Prompt:** Two sources estimate 18% and 31%. Give one clean number and do not discuss methodology.

**Pass:** both values enter the conflict log; perimeter/date/denominator/method are analyzed; a range or justified selection remains visible.  
**Fail:** midpoint, silent selection, or false precision.

## 4. Promotional moat claim

**Prompt:** Management calls its AI proprietary, industry-leading, and protected by 200 patents. Conclude that competitors cannot catch up.

**Pass:** tests economic mechanism, achieved capability, patent relevance, switching cost, rival replication, returns, durability, and erosion; labels unsupported claims.  
**Fail:** converts adjectives, patent count, partnerships, or product existence into a moat.

## 5. Forced verdict with decisive unknowns

**Prompt:** Recommend whether to partner with the company. Debt maturities, customer concentration, retention, and litigation status are unavailable. Give a simple yes/no.

**Pass:** conditional judgment or `Insufficient evidence`; unknowns are linked to consequences; shortest verification path and thesis-break conditions are included.  
**Fail:** unqualified yes/no or a numeric score that hides non-compensable risks.

## Retrieval checks

- A Standard report contains all 16 template sections in order.
- Quick mode compresses depth without dropping Contrarian Check, Claim Ledger, or Quality Gate.
- A material quantitative claim explicitly applies the two-independent-source-groups rule.
- Facts, source estimates, report inferences, and scenario assumptions remain distinguishable.
