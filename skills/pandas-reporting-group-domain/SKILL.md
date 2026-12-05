---
name: pandas-reporting-group-domain
description: "Fix pandas reports that drop zero-count categories or invent category combinations. Reindex aggregated results to the allowed groups and preserve missing measurements."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [pandas, python, data-quality, reporting]
---

# Preserve the Group Domain in pandas Reports

## Overview

Produce one row per allowed reporting group even when some groups have no events. Keep absent groups distinct from groups whose measurements are missing.

## When to Use

- A pandas upgrade or changed category dtype makes zero-count rows disappear from a report.
- Setting `observed=False` introduces combinations that the report cannot contain.
- Reindexing or filling nulls turns a missing measurement into a measured zero.

## Establish the report's allowed groups

1. Identify the groups and their order from the report contract or a dimension table valid for the reporting period. Use explicit allowed tuples for multiple keys when combinations differ by region, product, or another dimension.
2. Check pandas and the key dtypes in the running environment. pandas 3.0 changed the categorical `observed` default to `True`. Set it explicitly. With multiple categorical groupers, `observed=False` can expand all combinations of levels.
3. Decide how missing grouping keys, unknown combinations, observed rows with no measurement, and groups with no rows should appear. Validate raw values before converting to categorical dtype if unknown labels must stay distinguishable from nulls.

## Aggregate observed rows and align to the domain

- Aggregate with `observed=True`. Choose `dropna` explicitly. If null and unexpected keys are errors, retain them for detection or validate them before grouping.
- Compute the per-group row count with `size()` and the count of measured values with `count()` when the report needs it. Use `sum(min_count=1)` when a group with no measurements should have a missing total.
- Compare the observed group index with the domain before `reindex`. Handle unexpected observed keys explicitly so reindexing cannot silently discard their rows.
- Reindex to a unique, ordered domain. Use the missing row count after reindexing to identify groups with no input rows. Fill only the columns and rows whose zero output is part of the contract. An observed group with a missing amount should keep its missing amount.

## Examples

Run [the categorical report fixture](references/verify-reporting-groups.md) to compare the pandas default, an all-combinations grouping, and an explicit list of allowed region and channel pairs.

## Limitations

- A sum may use zero for a group with no events when the report defines that convention. Rates, means, suppressed values, and totals with partial measurements need their own missingness rules.
- Domain keys, dtypes, and order must match the report's meaning. The fixture uses two small categorical keys and one nullable integer measure.

## Safety and side effects

Use synthetic or authorized inputs and compare the generated report before replacing a live export. Adding rows or changing zero and null semantics can change downstream rates and alerts.

## Sources and related skills

- [pandas DataFrame.groupby](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html)
- [pandas categorical group behavior](https://pandas.pydata.org/docs/user_guide/groupby.html#handling-of-un-observed-categorical-values)
- [pandas grouped sum](https://pandas.pydata.org/docs/reference/api/pandas.api.typing.SeriesGroupBy.sum.html)
- [pandas DataFrame.reindex](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.reindex.html)
- [Data Scientist](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/data-scientist/SKILL.md) covers broader analysis and data profiling.
