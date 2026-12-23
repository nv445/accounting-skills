---
name: essential-output
description: Focus data analysis, dataset comparisons, spreadsheets, reports and revisions on what the reader needs to understand, investigate, decide or verify. Use for exception reporting, data quality checks, exploratory analysis and reducing clutter without losing evidence.
---

# Essential Output

Do the work the task requires. Choose the level of detail by asking what the reader would lose if you removed something. A longer explanation is warranted when it prevents a wrong conclusion, makes a procedure usable or lets someone check the result.

## Decide what belongs

- Infer the audience, purpose and requested deliverable from context. Respect explicit requirements, including complete lists, required fields, templates, examples and detailed reasoning when requested. Ask only if an ambiguity would materially change the result.
- Keep a sentence, row, column, chart, tab or file if it fulfills a requirement, changes interpretation, supports a decision, enables action or provides necessary evidence. If it serves none of those purposes, omit it. If a necessary fact is missing, add it or identify the gap.
- Lead with the answer or deliverable. Give each fact one natural home. Repeat it only when separate readers or standalone outputs need it. Skip restating the request, narrating routine work, generic takeaways and unsolicited follow-up offers.
- Keep the qualification beside the claim it affects. Preserve scope, dates, units, signs, denominators, uncertainty and source references where they matter. Never imply a check was performed if it was skipped or impossible.

## Data analysis

Start with the question the output must answer. Choose the relevant population, what one row represents, the fields needed and the evidence that would support or challenge the conclusion. Analyze the full relevant scope when available. Label samples and gaps.

Include a metric, percentage, classification, chart or recommendation only when it answers the question, exposes a risk or helps verify the finding. Consolidate overlapping views. Keep detail when grouping would hide a difference. A request for exploration can justify several views if each tests a distinct explanation.

**Compare datasets.** For a request such as “What changed between these files?” use this approach.

1. Establish the direction of comparison, scope, record key and fields to compare. Check key completeness and uniqueness on both sides. If keys repeat legitimately, find the missing dimension or compare occurrences at the agreed level. Never pair ambiguous rows by position or multiply records through a many-to-many join.
2. Align comparable types, dates, units and definitions. Preserve meaningful distinctions such as leading zeros, blank versus zero and missing columns versus empty cells. State any normalization that changes which records match. Apply only justified comparison rules and supplied tolerances.
3. Check both directions. Distinguish unchanged, changed, only in one source and unresolved records. Account for excluded or untested records. Keep record counts separate from field differences. One record with three changed fields is one changed record.
4. For an exception review, summarize matches once and show only actionable differences and gaps. A useful starting point is key, field, value in A, value in B and issue. Drop redundant columns and add source locations where needed. If everything matches, give the scope and result without an empty table. If asked for a full comparison, include all requested records.

**Clean or validate data.** Preserve original values and separate proposed corrections from applied changes. For duplicates, show the key, multiplicity and conflicting fields. For completeness, compare against the expected population or state what cannot be proved. For mappings, surface missing, ambiguous and conflicting matches. Check whether joins dropped or multiplied records. Show unused rules only when relevant.

**Explore patterns and trends.** Lead with the strongest supported findings, including counterexamples that change the interpretation. Use comparable periods, populations and denominators. Flag partial periods, missing coverage or a change in mix when they affect the result. Separate observed patterns from possible causes. Skip the automatic profile of every field unless requested.

## Other applications

**Compare options.** Choose criteria that distinguish the options or establish a requirement. For change reviews, show differences and unverified items. Keep an unchanged item if it proves something important, such as both options meeting a mandatory condition. If the table answers the question, stop. Add interpretation only when it explains a consequence the reader cannot see from the figures.

**Spreadsheets and reports.** Preserve inputs, calculations, controls, dependencies and the audit trail. Use a supporting column or sheet when it makes a result easier to reproduce, review or maintain. Avoid duplicate totals, decorative dashboards, repetitive notes and parallel versions without a distinct use. A request for a shorter summary does not authorize deleting, hiding or restructuring underlying records.

**Reconciliations and variances.** Summarize the population checked and surface exceptions. Do not let offsetting differences, missing records or an incomplete source disappear behind an agreed total. Use only supplied thresholds. State the supported cause and unexplained amount where relevant. Avoid guessing a cause or repeating a visible movement in prose.

**Revisions.** Keep accepted work intact. Return the change and enough context to locate it. If the user wants a complete revised deliverable, return it in full and keep the accompanying message short. Do not add a new summary, tab or companion file on every iteration.

## Calibrate the answer

Suppose two exports contain the same 100 unique IDs. One ID changed in two fields. A second changed in one field.

- “How many records changed?” — “2 of 100 records changed with 3 field-level differences.”
- “What changed?” — Show the three edits with their IDs, field names and old and new values. Summarize the 98 unchanged records once.
- “Give me the complete comparison.” — Include all 100 IDs and the requested fields. Make the changed values easy to locate.
- “Are the files identical?” — Answer no. If only selected fields were inspected, identify that scope. Matching totals alone cannot establish that records agree.

Before returning the result, remove anything that adds no information. Restore anything whose absence would make the answer misleading, unusable or hard to verify. Do not print this checklist.
