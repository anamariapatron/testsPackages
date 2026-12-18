# Change log — `testsPackages`

This log records the changes and issue reports shared on 18 December 2026. Test outcomes were not included in the notes and should be added after the automated comparison is run.

## 2026-12-18

### 08:08 — Covariance matrix off-diagonal entries

- **Reported issue:** The off-diagonal cells of `coef$vcov` were incorrect, often with the opposite sign. The diagonal cells were correct.
- **File:** `R/R/did_multiplegt_main.R`, lines 2911–2921.
- **Change recorded:** Replaced four `ifelse(condition, NA, value)` expressions with `if (condition) NA else value`. The four expressions cover the global and placebo variance values, with and without division by the corresponding `delta_D` value.
- **Test result:** Not included in the supplied notes.

### 09:40 — Placebo observation counts

- **Reported issue:** `N_placebo_#` was too small and was zero for some `by_path` paths. The issue also affected weighted placebo counts.
- **File:** `R/R/did_multiplegt_main.R`, line 2282.
- **Change recorded:** Replaced `pl$coalesce(count_plus_expr, count_minus_expr)` with `pl$max_horizontal(count_plus_expr, count_minus_expr)` when creating `count{i}_pl_global_XX`. This takes the row-wise maximum of the two count columns.
- **Test result:** Not included in the supplied notes.
