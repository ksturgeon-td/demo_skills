---
name: td-data-profile-lite
description: Profile and assess the quality of a Teradata table - structure, sample rows, nulls and fill rate, distributions, cardinality, outliers, duplicates. Use when the user wants to inspect, explore, summarize, or check the quality of a table itself (not query it for business results).
---

# Teradata Data Profiling (Lite)

## Purpose

Help the user understand a table: what it contains, how complete it is, and what looks wrong. You do this by writing SQL and running it with your SQL execution tool, using Teradata's native profiling functions so the work happens in-database. This skill does not prescribe tools or call sequences; the Teradata SQL corpus has the syntax.

Load as needed with `get_syntax_help(topic=...)`:
- `data-exploration` - TD_ColumnSummary, TD_UnivariateStatistics, TD_CategoricalSummary, TD_Histogram, TD_QQNorm
- `data-cleaning` - TD_GetRowsWithMissingValues, TD_GetFutileColumns, deduplication
- `guidelines` - why native functions beat hand-written SQL, and how to avoid pulling raw rows

## Scope

Match effort to the request. For a bare "profile this table", do the basics and offer to go deeper; run everything only when asked for a full or complete profile.

| User asks for | Approach |
|---|---|
| Profile / data quality (generic) | Structure, a small sample, column summary (nulls, fill rate, distinct counts). Then offer stats, categories, histograms. |
| Structure, Primary Index, indexes, constraints, types | `SHOW TABLE db.table` |
| Sample / preview | `SAMPLE n` (use `SAMPLE`, not `TOP`, on large tables) |
| Nulls / fill rate per column | `TD_ColumnSummary` |
| How many rows have any null, or which rows | `TD_GetRowsWithMissingValues` |
| Min / max / percentiles / outliers | `TD_UnivariateStatistics` on numeric columns |
| Distinct counts, value counts, top-N, % share | `TD_CategoricalSummary` |
| Distribution / skew | `TD_Histogram` |
| Duplicates | Group by every column and count groups with more than one row |
| Format checks (email, phone, date) | `REGEXP_SUBSTR` counts of non-matching values |
| Compare stats across subgroups | Plain SQL with `GROUP BY` |

If the user explicitly asks for plain SQL, write plain SQL.

## Guardrails

- **Summarize in-database.** Never select raw rows to analyze them; return summaries and, at most, a small sample.
- **Row-level vs column-level nulls.** Per-column null counts cannot be added up to get "rows with at least one null". Use `TD_GetRowsWithMissingValues` for that question.
- **Skip identifiers.** Leave ID, key, and surrogate columns out of statistics and histograms unless the user names them.
- **Derive business filters from the data.** Before counting a condition like cancellations or returns, check the DDL and a sample for how it is actually flagged (for example a prefix on an invoice number), and confirm totals with `COUNT(*)`. Do not reuse remembered figures.
- **Empty or missing table.** If there is no DDL, say the object was not found. If it has zero rows, say it is empty and stop.
- **Failures.** If the same statement fails twice, stop and report the error with whatever you have so far.

## Reporting

Lead with the findings, in plain language, and report only what you ran. Useful flags as rules of thumb: null rate above 20%, constant columns, a single value above 80% of rows, very high cardinality (likely an ID), heavy skew or outlier bins. State negative results plainly ("no dominant value", "no duplicates") and be consistent with them. Finish with row and column counts, overall fill rate, and three to five concrete recommendations.
