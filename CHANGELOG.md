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

### 11:31 — Issue #193: `by`, `by_path`, and `effects_equal` stop with unclear errors

- **Reported issue:** The R command stopped with unclear errors for the `by`, `by_path`, and `effects_equal` options.
- **Reproductions:** F03 reproduced the `by_path = "all"` case. F04 requests more treatment paths than are present in the data.
- **File:** `R/R/did_multiplegt_by_path.R`.
- **F03 change, line 75:** Changed the condition from `if (by_path == -1)` to `if (by_path %in% c(-1, "all"))`.
- **F04 change, line 80:** Clarified the message to report both the requested and available number of treatment paths:

  ```r
  message(sprintf(
    "You requested %.0f treatment paths, but there are only %.0f paths in your data. The program will continue with the latter number of treatment paths.",
    by_path, nrow(design_base$design_mat)
  ))
  ```

- **Test result:** F03 and F04 were reported as reproductions; post-change test results were not included in the supplied notes.
