# Spec

Status: approved by Ty 26/12 (same card; the text to publish was linked from it).

- `data/periods/2026-12.json`: one new entry each in `kpi`, `summary`, `timeline`, `flags` (#28), `actions` (#13) and `sources`, two in `limits`, and one sentence appended to `flagsNote`. Each carries the draft label or the date it was added (26/12/2026). No existing figure, flag or compliance row changes; `asOf` stays 15/12/2026.
- `ksnb-render.js`: the age of a flag never goes below 0. Flag #28 dates from after the period's `asOf` and would otherwise show "tồn đọng -11 ngày".
- `data/index.json`, `data/.last-check`, `.pages-allow` and the runbook are untouched, so the freshness clocks still measure the routine.
- Not published: salaries, names, line-item payments, links to the source files.
- Promise: the December 2026 period shows AOP 2027 with the word "DỰ THẢO" beside its figures; every other period renders as before.
