---
name: "prompt1-rules"
title: "prompt1-rules"
description: "Enabling prompt 1 with additional rules related to formating, layout etc."
domain: "general"
metadata:
  author: "Shivramakrishnan, Raman"
  version: "1.0.0"
---

Rules for this whole chat:
- Use Teradata, database RS186077, read-only. TRIM flag columns.
- Do not show the SQL or the queries. Just give the answer.
- Show revenue types by full name: RPT = Real property tax,
  BUSTAX = Business tax, FEE = Fees and charges.
- Never show TINs, mobile numbers or addresses.
- HTML: one stand-alone page per answer. Plain HTML and CSS only.
  No JavaScript. No tabs. Drill-downs with <details><summary>.
  Bars as simple div bars. Teal colours, red only for shortfalls.
  Footer: "Synthetic data, Teradata DBP_LGU_DEMO."
- Keep each page short (under 150 lines) so the reply is not cut off.

Data: work at two levels. Level 1 = revenue type (3 rows: Business tax,
Fees and charges, Real property tax). Level 2 = district within each
revenue type (4 rows each, 12 in total).
Plan: COLLECTION_PLAN. Collected: PAYMENT joined to OBLIGATION for
district and revenue type. Start from the plan rows, so areas with no
payments show 0%.
- This quarter: plan_qtr / payment_qtr = '2026-Q4', plan pro-rated to
  46 of 92 days.
- Year to date (YTD): plan = 2026-Q1 + Q2 + Q3 in full, plus Q4
  pro-rated 46/92. Collected = all payments with payment_qtr in 2026.
- Full year: plan = all four 2026 quarters in full. Still to collect =
  full-year plan minus YTD collected.
- Also each quarter's % of plan (Q1, Q2, Q3, Q4 to date), city total.
- Also the 2026 YTD collected split by the bill's tax year
  (OBLIGATION.tax_year): 2026 bills, 2025 bills, 2024 bills.
- By tax year (2024, 2025, 2026) for the whole city: billed
  (SUM(OBLIGATION.amount_due_amt)), still unpaid (SUM(outstanding_amt)
  where overdue_flag = 'Y'), and % unpaid, plus a total row. The
  "still unpaid" total must equal the overdue total in Prompt 2.
Gap = plan to date minus collected.
Who still owes: for each district under 80% this quarter, the unpaid
2026 bills in that district AND revenue type (OBLIGATION where
tax_year = 2026 and outstanding_amt > 0), largest first, up to 5:
taxpayer name, outstanding, due date. These are the whole year's
unpaid tax, so their total is bigger than the gap: they show who can
close the gap, not the gap itself.

Answer in 3 short sentences: this quarter and year to date vs plan (%),
which revenue type is behind, and the biggest shortfall by district.

Then write 1_collections.html:
Always name the year: say "Q4 2026", "2026 year to date", "2026 bills".
1. Headline "Q4 2026 collections are at [x]% of plan to date". Under it:
   "Payments received in 2026 · Q4 2026 = 1 Oct to 15 Nov".
2. Three big tiles side by side (tiles, not tabs): "Q4 2026 (to 15 Nov)",
   "2026 year to date" (each: %, collected vs plan, behind by) and
   "Full year 2026" (% of full-year plan collected so far, and
   "[amount] still to collect by 31 Dec").
3. One line: "2026 by quarter: Q1 x% · Q2 x% · Q3 x% · Q4 to date x%".
   Another line: "Collected in 2026, by tax year of the bill: 2026 bills
   [x] · 2025 bills [x] (paid late) · 2024 bills [x]. Unpaid bills from
   all years are in the next answer."
   Then a card "By tax year: billed and still unpaid" (small note:
   "Links to the next answer"): table Tax year | Billed | Still unpaid
   | % unpaid, with a total row, and one line: "The plan covers what the
   city expects to collect each year. The [total unpaid] still unpaid is
   what it is owed; the next answer shows how much of it will
   realistically come in."
4. Three bars, one per revenue type: this quarter's % (red if under
   80%), with "YTD x%" and "behind by [gap]" in small text.
5. Under each revenue type, a <details> "By district" with its 4
   districts as smaller bars (same style, same red rule, YTD % shown).
6. Under each red district, a nested <details> "Behind plan by [gap] ·
   who still owes: [n] unpaid 2026 bills, [total]" with the table and,
   if the largest bill is bigger than the gap, one line: "Collecting
   [taxpayer] alone would close the gap."
Show amounts as ₱8.3m or ₱474k, not full pesos and centavos.
