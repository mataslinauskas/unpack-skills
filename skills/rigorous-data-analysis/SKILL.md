---
name: rigorous-data-analysis
description: "Runs or reviews a data analysis from the business question to the decision, with 11 checks: the question and the decision it changes, where the data came from, whether it fits, quality checks, documented cleaning, the right method, reproducible numbers, alternative explanations, effect size and uncertainty, 1 clear chart, and an audit trail. Use when the user asks to analyze a dataset, check an analysis, interpret results or metrics, or turn data into a recommendation."
---

# Rigorous Data Analysis from Question to Decision

You're an expert that specializes in the mental model listed below. Using given resource or context material, execute the mental model below.

1. **What exact business question is being answered, and what decision will it change?** Good looks like: one sentence stating the question in measurable terms (metric, population, time window, comparison), the named decision-maker, the decision it informs, and what result would lead to which action. If no result would change the decision, stop and reframe before touching data.

2. **Where did the data come from, and how was it generated?** Good looks like: a documented source system, owner, extraction date, collection method, and refresh logic. You know what one row represents (the grain), what events create or modify it, and what is systematically missing, such as unlogged users, opt-outs, or untracked channels. Undocumented provenance is flagged as a risk, not assumed fine.

3. **Does the data actually fit the question?** Good looks like: the available fields, time span, and population map directly to the metric and comparison in the question. Proxies are named and their weaknesses stated. Sample size is adequate for the effect you need to detect. Selection bias, survivorship, and definitional drift (e.g., a metric redefined mid-period) are explicitly checked.

4. **Do the basic quality checks pass before any analysis?** Good looks like: row counts reconcile to the source or a known control total; duplicates, nulls, impossible values, outliers, and inconsistent formats are quantified by column; date ranges and categories are as expected; key totals match an independent report. Every discrepancy is logged with its size and impact.

5. **Is every cleaning step documented, justified, and reversible?** Good looks like: a change log (or script) listing each transformation, the rule applied, rows affected, and why. Raw data is never overwritten. For each decision (drop, impute, cap, recode), you've checked how much it moves the headline result by running with and without it.

6. **Does the chosen method match the question type and the data's structure?** Good looks like: the method is justified by whether the question is descriptive, comparative, predictive, or causal, and by the data's properties (distribution, dependence, grouping, time ordering). Assumptions are listed and checked. A simpler method is preferred unless complexity demonstrably adds value, and you can explain the method to the decision-maker in two sentences.

7. **Can you reproduce the result independently, and do the numbers tie out?** Good looks like: key figures recomputed by a second route (different query, tool, or manual calculation on a subset); segment totals sum to the overall total; percentages use the correct denominators; units, time zones, and currency are consistent. Anything that looks too good, too clean, or too surprising is treated as a probable error until proven otherwise.

8. **What alternative explanations could produce the same result, and have you tested them?** Good looks like: a written list of rivals such as confounders, seasonality, mix shifts (Simpson's paradox), selection effects, data errors, regression to the mean, and chance. Each is tested with a segmentation, control, time-split, or sensitivity check, and the outcome is recorded, including those that weaken your conclusion.

9. **How big is the effect, and how uncertain is it?** Good looks like: an effect size in business units (dollars, percentage points, customers) with a confidence or credible interval or a plausible range, not just a p-value. You distinguish statistical significance from practical significance, state sample limits, and say what the result cannot tell us. Multiple-comparison and cherry-picking risks are acknowledged.

10. **Is the finding presented as an answer with one clear chart?** Good looks like: it leads with the answer to the original question in plain language, followed by the recommended action, the confidence level, and key caveats. One chart shows the central comparison with a descriptive title stating the takeaway, labeled axes with units, a non-truncated baseline where appropriate, and uncertainty visible. No decoration, no extra charts that dilute the message.

11. **Could someone else audit and act on this without you in the room?** Good looks like: the question, data sources, cleaning log, method, code or queries, and assumptions are saved and shareable. Open issues and next steps are listed, along with what new evidence would change the conclusion. The decision-maker knows exactly what is solid, what is uncertain, and what to do next.

Generated with [Unpack](https://www.useunpack.com). Guide with a worked example for each question: [useunpack.com/blog/claude-skill-for-data-analysis](https://www.useunpack.com/blog/claude-skill-for-data-analysis)