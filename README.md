# MSFT-RSU-Yearly-FASTDS

An [agent skill](skills/msft-rsu-yearly-fastds/SKILL.md) for people who hold Microsoft stock and file Indian income tax returns (ITRs). It compares broker records with what you reported in India, year by year, and flags questions to resolve before considering the Foreign Assets of Small Taxpayers Disclosure Scheme (FAST-DS) 2026.

> [!IMPORTANT]
> **For reference and estimates only.** This skill does not provide tax, legal or investment advice. Work with a qualified financial advisor or Chartered Accountant (CA) to verify your records, eligibility, valuations, deadlines and any amounts due **before filing a return, making a declaration or paying tax**. The skill does not file, e-verify, pay or trade for you.

## What you get

- **A year-by-year comparison** of restricted stock units (RSUs) vested, employee stock purchase plan (ESPP) purchases, shares held and sold, dividends, US withholding, cash balances and estimated short- and long-term gains or losses.
- **An ITR reconciliation** covering foreign assets, capital gains, Income from Other Sources, foreign income and tax relief. It distinguishes confirmed omissions from missing evidence. A blank schedule alone does not prove that tax went unpaid.
- **Best-effort adjustments to avoid double counting.** The skill checks whether a documented **Section 54F exemption** or capital loss explains why taxable gains differ from broker estimates. It also checks whether you already reported foreign dividends under **Income from Other Sources**. It adjusts estimates only where the records support a match, never offsets dividends against unrelated interest, and flags uncertain items for your CA.
- **A FAST-DS estimate, where relevant.** The skill separates potentially untaxed foreign income or unexplained assets (Category A) from eligible omitted assets acquired from explained sources (Category B). It shows the tax, additional amount and any one-time fee separately, plus what changes if you can prove income was already reported. The Rs 20 lakh asset check is not a calculation of tax due.

## Where to get your files

Start with **broker statements and the complete filed ITR** for each year. Collect records from the first vest or purchase, including years with no sales. If something is missing, start with what you have and ask the skill to list the gaps.

| Source | Where to look | What to download |
| --- | --- | --- |
| [E\*TRADE / Morgan Stanley at Work](https://us.etrade.com/stock-plans) | In the stock plan portal, go to **My Work > Account > History** and follow the link to **Morgan Stanley historical documents**. Older quarterly statements may be available from **2016 onward**, depending on your account. Check **Tax Center** separately. | Quarterly statements, transaction history, vest and release confirmations, purchase records, trade confirmations and all applicable tax forms, including **1042-S**. |
| [Fidelity NetBenefits](https://www.netbenefits.com/) | Open your stock plan. Look under **Quick Links > Plan Information and Documents** for plan documents, and check grant and purchase history for individual transactions. | Grant agreements, vest and release details, shares withheld for taxes, ESPP purchase confirmations and purchase-date fair market values. |
| [Fidelity brokerage](https://www.fidelity.com/stock-plan-services/faqs-your-account) | Select the brokerage account. Look under **Statements** or **Documents**, **Activity & Orders**, and **Tax Forms**. If older records are unavailable, contact Stock Plan Services. | Statements showing positions and cash, dated dividends, interest, withholding, sales, fees, transfers, trade confirmations, lot-level cost basis and [1042-S or other applicable tax forms](https://www.fidelity.com/stock-plan-services/global/faqs-taxes). |
| [Indian Income Tax e-Filing portal](https://www.incometax.gov.in/iec/foportal/help/how-to-know-the-itr-status) | **e-File > Income Tax Returns > View Filed Returns > select Assessment Year**. | **Complete ITR PDF**, filed JSON if available, acknowledgement and processing intimation. The ITR-V acknowledgement alone is not the detailed return. Keep earlier versions; check the latest verified revision and compare any updated return (ITR-U) with the earlier filing. |
| [Filed income tax forms](https://www.incometax.gov.in/iec/foportal/help/how-to-view-filed-forms) | **e-File > Income Tax Forms > View Filed Forms**. Search by form and year. | Form 67, supporting documents and acknowledgements if you claimed foreign tax credit. If you already used FAST-DS, also collect any declarations, orders, payment receipts and certificates. |
| Employer payroll or HR portal | Look under annual tax documents, payslips and stock compensation, or contact payroll. | Form 16, Form 12BA where applicable, payslips, RSU perquisite valuations and evidence of any ESPP discount taxed as salary. |
| Your CA, tax preparer or tax software | Ask for the **detailed computation of income** and supporting worksheets for each assessment year. | Dividend and interest breakdowns, capital gains by lot, exchange rates, foreign tax credit workings and evidence for exemptions such as section 54F. These may not appear in the ITR PDF. |
| Banks and other foreign accounts | Download account statements and transfer records from each institution. | Cash and fund balances, remittances, interest, reinvestments and transfers between brokers. Include other foreign assets and joint interests when checking aggregate limits. |

**Match the dates.** US annual statements and tax forms generally cover January to December. Indian financial years run April to March. For example, a February 2025 dividend belongs to FY 2024-25 (AY 2025-26). Get dated transactions rather than assigning an entire US tax form to one Indian year. Use Form 1042-S to check the statement amounts, not to add the same dividends twice.

**For FAST-DS 2026**, also obtain **31 March 2026 positions and cash balances** from every broker, plus records of earlier sales. A transaction summary alone may not establish what you held on that date. Check the reporting period in each year's Schedule FA separately.

## How to use it

1. Review the [skill instructions](skills/msft-rsu-yearly-fastds/SKILL.md). With a GitHub CLI version that supports `gh skill`, install it for your Copilot user account:

   ```sh
   gh skill install rishabhdev101/MSFT-RSU-Yearly-FASTDS msft-rsu-yearly-fastds --agent github-copilot --scope user
   ```

2. Keep redacted copies in a **private folder outside this repository**, organized by year and broker. Label returns by assessment year. Check your AI tool's data-handling settings before giving it access to financial records.
3. Point your agent at that folder and try:

   > Use `msft-rsu-yearly-fastds` to compare my broker statements and filed ITRs year by year. Show what was reported, what is still uncertain and which documents are missing. Reconcile Income from Other Sources before estimating Category A. Show Category B separately and list questions for my CA.

**Privacy:** Never commit or post statements, tax returns, generated reports, account numbers, PANs, passwords or OTPs in this repository, issues or pull requests. Use account aliases and remove identifiers from examples.

## Official references

- [FAST-DS Form 1 manual and timelines](https://www.incometax.gov.in/iec/foportal/newdownloads/form%201%20of%20fads-um) and [Form 1 FAQs](https://www.incometax.gov.in/iec/foportal/newdownloads/form1%20of%20fast%20ds)
- [Valuation rules: Notification 114/2026](https://incometaxindia.gov.in/documents/d/guest/notification-no-114-2026-pdf) and [CBDT supplementary FAQs](https://incometaxindia.gov.in/documents/d/guest/supplementary-faqs-fast-ds-pdf)
- [Income Tax Department guide to Schedules FA, FSI and TR](https://www.incometax.gov.in/iec/foportal/sites/default/files/2026-03/Step%20by%20Step%20Guide%20FA%20FSI.pdf)
