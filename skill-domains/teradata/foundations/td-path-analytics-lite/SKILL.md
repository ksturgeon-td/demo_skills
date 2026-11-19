---
name: td-path-analytics-lite
description: Analyze ordered event data in Teradata - sessionize clickstreams, detect funnels and event sequences with nPath, summarize path trees with TD_PathSummarizer, and assign conversion credit with ATTRIBUTION. Use when the user asks about sessions, user journeys, funnels, common paths, drop-off, or multi-touch attribution.
---

# Teradata Path Analytics (Lite)

## Purpose

Help the user answer questions about ordered events: how activity splits into sessions, which sequences happen, and which touchpoints earn credit for a conversion. You do this by writing SQL and running it with your SQL execution tool, using Teradata's native path functions so the work happens in-database. This skill does not prescribe tools or call sequences; the Teradata SQL corpus has the syntax.

Load with `get_syntax_help(topic="path-analysis")` - it covers Sessionize, nPath, ATTRIBUTION, and TD_PathSummarizer. Also see `guidelines` for why native functions beat hand-written SQL.

## Choosing a function

| User asks for | Use |
|---|---|
| Sessions, inactivity timeouts, bot-like rapid clicks | `Sessionize` |
| Funnels, ordered patterns, transitions, "users who did A then B" | `nPath` |
| Most common journeys or prefixes, how paths branch | `TD_PathSummarizer` |
| Which channels or touchpoints get credit for conversions | `Attribution` |

For multi-step work, go in this order: Sessionize, nPath, TD_PathSummarizer, Attribution. Each is optional.

## Before you run anything

Confirm the event table, the entity column (user, member, customer), the event-label column, and the timestamp column. Look at the real event values and timestamp quality; patterns, conversion events, and model strings must match them exactly, including case.

## Guardrails

- **Native result or no result.** Never replace Sessionize, nPath, TD_PathSummarizer, or Attribution with a hand-rolled approximation (window-function self-joins, `XMLAGG`, manual weighting, frequency counts) and present it as the native result. The semantics differ and the numbers will not match. If the native call errors, fix it and run it again; if it cannot run, report the blocker and any partial findings.
- **Use exactly what was asked.** When the user names specific entities, models, patterns, or counts, use those. Do not quietly answer a narrower or more convenient question.
- **Define every symbol.** For nPath, state what each pattern symbol matches (for example, `A` = any non-conversion event) before running, and use exact event labels from the data.
- **State the counting unit.** Say whether a number counts matched path rows, distinct entities, or distinct path strings; they are different answers.
- **Sessionize.** The time column also defines ordering. Count distinct `(entity, sessionid)` pairs, not session ids alone, since ids restart per entity.
- **TD_PathSummarizer input.** It expects path-generator-shaped rows (`sequence`, `prefix`, count). From raw events, state which columns you are treating as entity, label, and time, build cumulative paths per entity with a recursive query, cap depth (for example the first 5 events) so paths are not all unique, and materialize the result into a real table; a `WITH RECURSIVE` result cannot be used inline (error 6920).
- **TD_PathSummarizer partitions.** Each partition must be one connected tree. Do not use a constant partition for a population with many roots; partition by root or session key instead, and warn the user before proceeding otherwise.
- **TD_PathSummarizer output** is a dominant-branch summary (one row per depth, siblings listed as text in `children`), not an edge list, and tie-breaking is not stable between runs. Do not conclude the tree is small from a short result.
- **"Most common path ending in X."** Single-node paths like `[X]` are valid candidates; do not filter to depth above 1.
- **Attribution setup.** Conversion events, excluded events, and model strings are case-sensitive and must match real values. Create the conversion and model tables first, each `CREATE`/`DROP` as its own statement, before the first Attribution call. If it fails, report the blocker rather than substituting raw frequencies.
- **Failures.** If the same statement fails twice, stop and report the error with whatever you have so far.

## Reporting

Lead with the metrics, then the interpretation. Name the counting unit, the assumptions you made, and the event values and parameters you used, and report only what you actually ran.
