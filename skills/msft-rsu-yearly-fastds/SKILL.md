---
name: msft-rsu-yearly-fastds
description: "MSFT-RSU-Yearly-FASTDS: Build or update a year-by-year Indian tax and disclosure plan for Microsoft RSUs from filed ITRs and broker statements. Use for finding historical E*TRADE or Morgan Stanley statements and detailed ITRs, reconciling Fidelity and other broker records, vesting, sales, dividends, brokerage cash, ESPP, Income from Other Sources, Schedule FA, the Rs 20 lakh test or FAST-DS/FADS 2026 scenario planning."
---

# MSFT-RSU-Yearly-FASTDS

Produce an evidence-backed action plan, **not a filing or a trading recommendation**. Work locally with redacted records. Never ask for credentials, OTPs, PAN or full account numbers. Do not upload statements, write financial records into the skill or repository, submit forms, e-verify, pay or trade. Use account aliases and lot IDs. This is planning support, not legal or tax advice.

## Inputs and where to find missing records

Accept local **filed Indian income tax returns (ITRs)** and **broker statements** as primary inputs, individually or in year-wise folders. Read the assessment year (AY) and filing type from each return, not just the folder name. Match each AY to the preceding financial year (FY). If only one side is supplied, analyze that side and mark the comparison incomplete.

After inventorying the files, give the user the relevant retrieval steps for missing records:

- **E*TRADE / Morgan Stanley:** In the stock plan portal go to **My Work > Account > History**. Follow the link to Morgan Stanley historical documents and look for quarterly statements from **2016 onward**. Availability may vary by account. Check the actual statement periods for missing quarters and duplicates.
- **Detailed ITR:** Sign in to the [Income Tax e-Filing portal](https://www.incometax.gov.in/) and choose **e-File > Income Tax Returns > View Filed Returns**. Select the **Assessment Year** and download the **complete ITR form (PDF)**, plus the filed JSON if available. The ITR-V acknowledgement alone does not include the detailed schedules. See the [official download guide](https://www.incometax.gov.in/iec/foportal/help/how-to-know-the-itr-status).
- **Revised return:** Check the latest verified filing and its status. Keep the earlier copy for comparison. **Updated return (ITR-U):** compare it with the earlier return and identify what changed; do not add both returns' totals. If filing status is unclear, flag it before deciding which figures to use.
- **Missing income breakdown:** The filed ITR is not necessarily the preparer's detailed computation. If it lacks a split, request the computation for that AY rather than assuming foreign income was omitted.

## Start with what is available

1. Establish the as-of date, first relevant vest or opening balance, last year requested, and whether the user wants historical reconstruction, forward planning or both. For a historical plan, cover every intervening year through the as-of date, including years without transactions. Mark partial periods. For forecasts use confirmed grant schedules only; label assumptions separately.
2. Inventory supplied records before asking questions. Ask once for the smallest missing set that changes the next decision. If no records exist, give a year-indexed collection plan if the dates are known, otherwise ask for the first year and available records. Do not invent a portfolio or use examples as user data.
3. For each Indian financial year (FY), collect residential status (ROR/RNOR/NR), ownership share, Indian return form, original/revised/updated return dates and acknowledgements, relevant schedules, unfiled years, notices/proceedings and existing FADS forms. Separate "not supplied" from "not filed". Check residency and reporting duty independently of scheme eligibility.
4. Request broker activity and position/cash statements from opening through the cutoff, vest/release and grant confirmations, withholding and sale confirmations, transfers/remittances, dividend and interest details, 1042-S/1099-DIV where applicable, Form 16/12BA, payslips, gains workings, Schedule FA/FSI/TR/CG/OS and Form 67 where relevant. Include other foreign accounts, ESPP, joint interests, reinvestments and sweeps for aggregate tests. If scope is MSFT only, flag all aggregate results as partial.

## Reconstruct once, report on separate clocks

Keep a source index (alias, document, period, page/row). For each event store date, ordering if known, account, lot, type, shares, USD amount, price, fees, withholding, basis, FX purpose/date/source/rate, INR, source ID and confidence. Deduplicate overlapping statements; preserve fractions and full precision. Never silently impute a missing cost, rate, tax return or cash balance. Use `unknown`, not zero. Distinguish observed, derived, forecast and disputed.

- **Holdings and Schedule FA:** keep a Jan-Dec timeline and map it to the actual reporting period in each year's return instructions. For example, CY 2024 maps to AY 2025-26 under that form. Check older forms individually. Inspect custodial accounts and equity interests separately (A2/A3 where applicable), and depository accounts where appropriate. Record acquisition/initial value, peak and date, closing value, income and gross sale proceeds, including positions closed midyear. Don't add an account's total value to the securities inside it.
- **Income:** map each event to the applicable Indian tax period. For historical Apr-Mar FYs, AY starts the following April. A Feb 2025 dividend is FY 2024-25 / AY 2025-26 income, but a Feb 2025 holding is outside CY 2024. Verify the applicable form and tax-year terminology for later periods. Reconcile US calendar-year summaries to the underlying events, not directly to one FY.
- **FAST-DS:** make a separate historical snapshot at 31 Mar 2026. Reconstruct positions on that date even if sold later. Keep later income, acquisitions and sales on the ordinary compliance track. Do not use the snapshot as an annual peak, year-end quote or income conversion rate.

### Roll forward and reconcile

1. Grants are not vested stock. Tie gross vested quantity and perquisite FMV to payroll. Distinguish shares withheld before delivery from an actual sell-to-cover trade. Record net delivery **or** gross delivery plus a documented sale, never both. Track ESPP purchase FMV and taxed discount separately. Never tax a supported salary perquisite twice.
2. `Closing shares = opening + delivered + purchases + DRIP + transfers in - sales - transfers out`, adjusted for documented corporate actions. Pair internal transfers and preserve basis. For each sale record positions before/after, lot allocation and evidence, acquisition and trade dates, gross proceeds, allowable costs, holding period and INR gain/loss. Verify applicable lot matching, transfer-year holding-period rules and FX. Use evidenced tax basis, not a broker's zero placeholder. Compare with filed gains by type; do not treat proceeds or unrealized appreciation as gains.
3. `Closing cash = opening + gross dividends + interest + gross cash sale proceeds + deposits - withholding - fees - purchases - withdrawals`, adjusting for settlement and transfers. Count only flows actually routed through cash; never deduct fees or withholding already netted. Link gross dividends to US tax, cash, DRIP fractions or remittance. Reinvesting or leaving money abroad does not itself remove the income question.
4. Reconcile each closing balance to statements and next opening; check gross distributions against annual summaries and tax slips. Investigate negative stock, unexplained balances, duplicated lots and gaps. Record discrepancies and block dependent totals, not independent years. For each INR conversion cite the applicable rule and dated rate; check Rule 115 for income by type and the relevant return instructions for FA. Never use one annual average for everything.

## Diagnose each year

Compare **required vs actually reported** separately for assets, salary, dividends/interest and realized gains. Use `matched`, `gap`, `unknown`, `not applicable` or `review` with reasons. A missing FA entry is not proof of unpaid tax; unclaimed foreign tax credit (FTC) is not proof of omitted income. Check the actual return even when the form looks right.

| Reporting scenario | Action |
|---|---|
| ITR-1 or blank ITR-2 FA | Check form eligibility and missing schedules; inspect salary, dividend and sale reporting independently. |
| Sequential lots or partial sales | Rebuild dated overlaps and post-sale cash. Neither small sales nor a zero closing position prove low exposure. |
| Latest disclosure, earlier omissions, sold vs held | Map each lot to all holding periods and original/corrected returns. A later disclosure does not establish a prior correction. |
| Omitted dividends or retained cash | Trace gross income to tax withheld and subsequent use. Separate income from the resulting asset and test for duplication. |
| Appreciation and FX | Reprice each period independently; a later dip does not change earlier observations. |
| Special cases | Review ESPP, net settlement, DRIP, retained proceeds, status changes, incorrect gains, missing returns, joint ownership, caps and proceedings. Escalate unresolved ownership, eligibility and correction routes. |

### Reconcile Income from Other Sources before calculating Category A

1. For each FY, use the latest accepted return and detailed tax computation. Tie Part B-TI or the ITR-1 Other Sources total to taxable dividends (all issuers), interest by type, miscellaneous income and any deductions or adjustments. Show exempt dividends separately. Distinguish `no schedule`, `blank`, `no split` and explicit zero. An unexplained remainder is not a dividend.
2. Match dated gross broker receipts in INR to the same FY, payer and income type in Schedule OS or the computation. Cross-check US Schedule FSI, TR and Form 67; do not add FSI to Other Sources or subtract tax withheld. Reconcile 1042-S against statements once. Keep undated calendar-year amounts outside FY totals until allocated.
3. Show `gross chargeable income | verified already offered | confirmed omission | unresolved | source and reason` per item. The last three amounts must reconcile to the first when known. Exclude only the evidenced portion already offered, even if reported under a different label; flag any classification issue separately. Never offset unrelated interest, domestic dividends, exempt amounts or the full Other Sources total. Investigate excess matches rather than creating negative omissions.
4. If the return lacks a split, request that year's detailed computation or preparer's reconciliation. Keep unmatched amounts unresolved, not automatically omitted or covered. Where interest explains the entire total, flag a dividend gap for verification. Independently match sales to Schedule CG, payroll FMV, losses and documented exemptions (including section 54F); nil net gains alone do not establish omission.

### Rs 20 lakh sensitivity, not an automatic exemption

For the relevant previous year, separately from the FA reporting window, screen non-immovable foreign assets under the applicable Black Money Act provision (s.42 for non-filing, s.43 for omitted/inaccurate information, subject to applicability). Check the 1 Oct 2024 amendment and treatment of earlier defaults with counsel. A penalty proviso is **not** a waiver of reporting, income tax or automatic relief under FAST-DS.

Show four labeled views: (1) peak simultaneous holdings, cash and other in-scope assets with date, (2) closing aggregate, (3) distinct assets held during the year counted once each under a stated valuation assumption, (4) lifetime cumulative acquisitions for context only. Use synchronized quantities, prices and FX; do not sum unrelated peaks or count sale proceeds alongside disposed shares at the same instant. Show transfers/recycled funds separately. Do not assume bank-account guidance settles the share test.

Compare each view to INR 2,000,000 (`<=` vs `>`), before rounding. Incomplete samples give a **lower bound**: an observed excess is informative, but a low sample cannot clear a year. Flag conflicting readings or missing valuation conventions for a tax professional; never select the cheapest one as law.

## Optional FAST-DS computation bridge

Use only for relevant historical gaps. Check current official sources and date-stamp the result. The published Form 1 window is **16 Aug-31 Dec 2026**. After that, do not propose fresh filing without a verified extension. Check exclusions, filing history, residency, notices and timing first. Compare ordinary revision or updated-return options only if independently available for that year; don't assume an FA-only correction or combined route is permitted.

- **A / Category 1:** unexplained foreign assets and chargeable foreign income not offered in India. Document eligible omissions, including gross dividends, not net cash. Trace source-to-use adjustments under Rule 3(3) before summing; show any reduction with evidence, not an automatic cash offset. Aggregate limit INR 10,000,000. Model 30% tax plus an equal amount, **no FTC** under supplementary FAQ 87. Keep any regular-return FTC/Form 67 analysis separate.
- **B / Category 2:** eligible undeclared assets from income offered to tax in India or qualifying non-resident acquisitions. Require funding evidence. Aggregate limit INR 50,000,000. **One INR 100,000 fee** across eligible assets and years if included, not per row. Route mixed/unclear funding to review. Do not repeat an asset across categories or multiply its value by years held; retain the annual audit trail and check FAQ 93 for Form 1 attribution.
- **Rule 3 valuation if in scope:** for quoted shares held at the snapshot compare cost with quantity times the average of that day's high and low (prior trading day if not traded); use the higher on a documented consistent basis. For portions transferred earlier compare allocated cost with sale price under Rule 3(2); check transfer-date FMV for inadequate/no consideration. Distinguish valuation from whether inclusion is required. Verify FAQ 55's INR 94.6543/USD for scheme asset conversion only. Classify cash, deposit accounts and sweeps before valuing; a bank-account deposit calculation is not simply closing cash.
- Present a **single** per-declarant summary with bases, adjustments, cap headroom and conditional payable. Do not truncate to caps, total mutually exclusive scenarios, assume missing assets are zero, or quote a definitive payable when scope is unresolved. If already filed, use actual Form 2 dates for payment/Form 3 planning and track Form 4; don't assume a replacement Form 1 is allowed.

For a side-by-side report, put broker and ITR figures (including the Other Sources breakdown) together by year, ending with **what is missing or uncertain and the next action**. On the next page show FY | Category A item and adjusted base | 30% tax | 30% additional amount | A total | Category B asset, acquisition year and value | evidence needed. The additional amount is not a separate annual penalty. Add the conditional B fee once in the overall total, never the B asset value or the Rs 20 lakh excess.

Keep confirmed omissions separate from budget estimates. If presenting a base and an **expanded scenario**, list the assumptions in each, identify every extra item and show the change in total if earlier reporting is verified. Do not add the alternatives. For example, if INR 10,000 of disputed dividends is proved already offered, remove it from the expanded A base and reduce the modeled charge by INR 6,000, assuming no other changes. Recompute from unrounded figures. Label any reserve as provisional, not a ceiling or a payment instruction.

## Return a usable plan

Lead with the most urgent dated action and biggest evidence gap. Then give compact linked tables, splitting wide tables as needed:

1. **Annual action list:** period | linked return | residency and filing status | asset gap | income gap | next action | owner | due date or verification needed | evidence ID. Include quiet years. Prioritize verified deadlines, then blockers, then routine recordkeeping.
2. **Holdings:** CY/FA period | opening | delivered | other movements | sold | closing shares | peak/date and coverage | closing INR | cash peak/close | FA reported | discrepancy. Add the separate threshold sensitivity by previous year.
3. **Income:** FY/AY or applicable tax year | perquisite matched | gross dividends | US withholding | interest | short/long gains or losses | amounts reported | unresolved differences. Include lot workings for exceptions and an optional scheme summary, never annual flat-fee totals.
4. **Forward years if requested:** vest dates, expected gross units, estimated withholding only with evidence, projected net holdings under explicit user assumptions, and tasks at vest, dividend, sale, December close, March close and return preparation. Separate actuals from projections; never forecast prices, FX or future tax law as facts.
5. End with specific questions for the CA/tax lawyer, each linked to a year, amount at stake and missing evidence. On update, preserve source IDs, recompute affected years and subsequent carry-forwards, and explain changes.

## Sources and precedence

Use current legislation, rules and official guidance. Cite the underlying provision for each material conclusion and flag anything not verified. Use public sources for legal research without submitting personal or financial details in search queries.

- [Form 1 manual and timelines](https://www.incometax.gov.in/iec/foportal/newdownloads/form%201%20of%20fads-um) and [Form 1 FAQs](https://www.incometax.gov.in/iec/foportal/newdownloads/form1%20of%20fast%20ds)
- [Notification 114/2026, Rule 3](https://incometaxindia.gov.in/documents/d/guest/notification-no-114-2026-pdf) and [CBDT supplementary FAQs](https://incometaxindia.gov.in/documents/d/guest/supplementary-faqs-fast-ds-pdf)
- [BMA s.43](https://incometaxindia.gov.in/w/section-43-114) and [2024 amendment](https://incometaxindia.gov.in/w/section-164-73)
- [Schedule FA, FSI and TR guide](https://www.incometax.gov.in/iec/foportal/sites/default/files/2026-03/Step%20by%20Step%20Guide%20FA%20FSI.pdf); check each year's actual instructions.
