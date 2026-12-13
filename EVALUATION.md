# Repository & Case Study Evaluation

**Reviewed file:** `Procurement_Case_Study_R +Acyal usabe in_project.qmd` (and `README.md`)  
**Overall status:** Incomplete / Not currently reproducible (`quarto render` fails out of the box)

---

## Executive Summary

The case study follows a clear, logical six-phase structure (**Ask → Prepare → Process → Analyze → Share → Act**) and demonstrates good instincts around preserving raw data, checking keys, and avoiding unsupported causal claims. However, the repository currently has **critical reproducibility blockers** (the entire `data/` directory is missing, and the filename does not match the documented render command), **several R code bugs and statistical flaws** (an ordering/stacking bug in the quality-loss chart, unweighted averages of percentages, join type-mismatch risks), and **significant completeness gaps** (5 of 12 loaded CSVs are unused, several joined columns are never analyzed, and the Share/Act sections read as generic templates rather than data-backed findings).

| Area | Rating | Key Takeaway |
|---|---|---|
| Reproducibility & Repo Hygiene | **Critical** | Missing `data/` (all 12 CSVs), filename typo/mismatch with render command, stub `README.md`. |
| Code Correctness | **Needs Fixes** | Chart ordering/stacking bug in §4.4, join type-mismatch risk, silent row drops, unguarded division by zero. |
| Analytical Rigor | **Needs Work** | Unweighted means of percentages, no transaction-vs-summary reconciliation, unused reference/summary datasets. |
| Completeness vs. Objectives | **Partial** | All 5 questions are started, but time trends, root-cause joins, stockout rates, and specific data-backed actions are missing. |
| Presentation & Quarto Polish | **Needs Polish** | Double-numbered headings, hardcoded executive numbers, unformatted tibble outputs, basic unlabeled charts. |

---

## 1. Critical Reproducibility & Repository Blockers

1. **Missing `data/` directory and all 12 CSV files (Lines 37, 68–86)**
   - The notebook declares and loads 12 CSVs from `data/`: `products.csv`, `suppliers.csv`, `purchase_order_lines.csv`, `weekly_inventory_demand.csv`, `quality_incidents.csv`, `category_spend.csv`, `supplier_scorecard.csv`, `inventory_summary.csv`, `quality_summary.csv`, `reorder_recommendations.csv`, `executive_kpis.csv`, and `data_quality_checks.csv`.
   - None of these files exist in the repository, nor is there a data-generation script, download link, or rendered HTML output. Running `quarto render` fails immediately at line 74.
   - **Fix:** Commit the `data/` CSVs (if shareable/synthetic), or provide a reproducible data-fetch/generation script and a rendered `.html` artifact so reviewers can verify outputs.

2. **Filename typo and mismatch with the render command (Repo root & Line 425)**
   - The file is named `Procurement_Case_Study_R +Acyal usabe in_project.qmd` (typos, spaces, and a `+` character).
   - Line 425 instructs: `quarto render Procurement_Case_Study_R.qmd`, which fails with file-not-found.
   - **Fix:** Rename the file to `Procurement_Case_Study_R.qmd` to match line 425 and keep paths shell-friendly.

3. **Stub `README.md`**
   - `README.md` contains only `# Food-Service-Procurement-Analytics-Case-Study` (no trailing newline).
   - **Fix:** Add a project summary, folder structure, required R/Quarto versions and packages, data setup steps, and render instructions.

4. **Missing repository hygiene files & CRLF line endings**
   - The `.qmd` file uses Windows CRLF (`\r\n`) line endings. There is no `.gitignore`, `.gitattributes`, or R dependency lockfile (`renv.lock`) / `sessionInfo()` output.

---

## 2. Code Bugs & Technical Flaws

1. **Bug: Quality-loss chart sorts by mean while stacking by sum (Lines 299–321)**
   - `quality_by_issue` is grouped by **both** `issue_type` and `severity` (line 300), so each `issue_type` has multiple rows.
   - Line 314 uses `aes(x = reorder(issue_type, estimated_loss), y = estimated_loss)` without `FUN = sum` and without `fill = severity`.
   - Because `reorder()` defaults to `FUN = mean` while `geom_col()` sums stacked bars, the bars will **not** appear sorted by total estimated loss, and the stacked severity segments are invisible.
   - **Fix:**
     ```r
     ggplot(quality_by_issue,
            aes(x = reorder(issue_type, estimated_loss, FUN = sum),
                y = estimated_loss,
                fill = severity)) +
       geom_col() +
       coord_flip() +
       scale_y_continuous(labels = dollar) +
       labs(title = "Estimated quality loss by issue type and severity",
            x = NULL, y = "Estimated loss", fill = "Severity") +
       theme_minimal()
     ```

2. **Join type-mismatch risk (Lines 164–165, 183–189, 268–269)**
   - `po_clean` casts `supplier_id` and `product_id` via `as.character()`, but `products$product_id`, `suppliers$supplier_id`, and `weekly_inventory_clean$product_id` are never cast to `character`.
   - If `readr::read_csv()` parses IDs in `products.csv` or `suppliers.csv` as numeric (`double`), `left_join()` at lines 184 and 187 will throw an incompatible-type error.
   - **Fix:** Normalize key columns to `character` across all tables (`products`, `suppliers`, `po_clean`, `weekly_inventory_clean`, `quality_clean`) before joining.

3. **Fragile composite key duplicate check (Lines 151–152) & missing `incident_id` check (Lines 144–155)**
   - `sum(duplicated(paste(weekly_inventory$product_id, weekly_inventory$week_start)))` can collide on `NA`s or embedded spaces.
   - `quality_incidents$incident_id` is omitted from `key_checks` even though line 177 filters on `!is.na(incident_id)`.
   - **Fix:** Use `nrow(weekly_inventory) - nrow(distinct(weekly_inventory, product_id, week_start))` and add a duplicate check for `quality_incidents$incident_id`.

4. **Unguarded division by zero in `waste_rate` (Line 275)**
   - `waste_rate = waste_units / demand_units` produces `Inf` or `NaN` if any category has `demand_units == 0`.
   - **Fix:** `waste_rate = if_else(demand_units > 0, waste_units / demand_units, NA_real_)`.

5. **Silent row filtering contradicts processing note (Lines 169, 173, 177, 200)**
   - Lines 169, 173, and 177 drop rows with missing keys, while line 200 states *"It does not silently delete unusual values"*. No dropped-row counts are printed.
   - **Fix:** Output a short table comparing raw vs. cleaned row counts for `po`, `weekly_inventory`, and `quality_incidents`.

6. **Global warning suppression & unverified date parsing (Lines 15–16, 161–163, 172, 176)**
   - `warning: false` in the YAML header hides potential `as.Date()` parsing failures or `left_join()` many-to-many warnings.
   - Also, `library(lubridate)` (line 64) is loaded redundantly (already included in `tidyverse` 2.0+) and never called.

---

## 3. Analytical & Statistical Flaws

1. **Unweighted averages of percentages/rates (Lines 212, 244)**
   - **Line 212:** `mean_price_variance_pct = mean(price_variance_pct, na.rm = TRUE)` treats a small PO line identically to a large PO line. Procurement spend analysis should compute **spend-weighted** price variance (and total price-variance dollars).
   - **Line 244:** `avg_defect_rate = mean(defect_rate, na.rm = TRUE)` averages line-level rates rather than computing volume-weighted defect rate (`sum(defective_qty, na.rm = TRUE) / sum(received_qty, na.rm = TRUE)`).
   - **Line 243:** `avg_days_late = mean(days_late, na.rm = TRUE)` blends on-time/early deliveries with late deliveries. Report both overall average and average days late **conditioned on late deliveries** (`days_late > 0`).

2. **5 of 12 loaded CSVs are dead code (Lines 79–85)**
   - Loaded and never referenced in any R chunk: `category_spend`, `supplier_scorecard`, `inventory_summary`, `quality_summary`, and `data_quality_checks`.
   - Worse, lines 230 and 382 explicitly tell the reader to *"Compare it with the transaction-derived table"* and *"reconcile summary totals to the transaction-level data"*, yet no reconciliation code is written.
   - **Fix:** Add a dedicated reconciliation chunk comparing transaction-derived KPIs against `executive_kpis`, `category_spend`, `supplier_scorecard`, `inventory_summary`, and `quality_summary`, and print `data_quality_checks` in Section 3.

3. **Joined attributes are never analyzed (Lines 184–189)**
   - `po_enriched` joins `criticality`, `storage_type`, `region`, and `contract_status`, then never uses any of those four columns in Section 4.

4. **Hardcoded executive KPIs in prose (Line 380)**
   - Line 380 hardcodes `$19,120,359.05`, `40.0%`, `89.6%`, `45.1%`, `53,825`, `35,813.4`, and `260`.
   - **Fix:** Replace with inline R expressions referencing `executive_kpis` (e.g., `` `r dollar(executive_kpis$total_received_spend)` ``) so prose cannot drift from data. Also flag why `stockout_units` has a fractional value (`35,813.4`) in data-quality notes.

---

## 4. Completeness Gaps Against Stated Business Objectives

| Business Objective / Question | Current Coverage | Missing to Be Complete |
|---|---|---|
| **Q1. Spend & price variance by category** | Category spend table & bar chart; unweighted mean price variance %. | Spend-weighted price variance % & dollar variance; price-variance chart; reconciliation with `category_spend.csv`; monthly spend trend over time. |
| **Q2. Supplier on-time, in-full, OTIF** | Supplier table & OTIF-only bar chart. | Side-by-side **On-Time vs. In-Full vs. OTIF** visual (especially critical since In-Full at ~45.1% vs. On-Time at ~89.6% is the headline finding); spend/volume-weighted view (e.g., Spend vs. OTIF scatter sized by PO lines); segmentation by `contract_status`, `region`, and `criticality`. |
| **Q3. Inventory waste & stockout exposure** | Category totals, `waste_rate`, dodged bar chart. | `stockout_rate` (`stockout_units / demand_units`); breakdown by `storage_type` (perishable/frozen vs. dry); top SKU offenders; weekly time-series / seasonality check. |
| **Q4. Quality incidents & estimated losses** | Grouped by `issue_type` & `severity`; buggy bar chart. | Join `quality_clean` to `suppliers` and `products` to identify which suppliers/categories drive losses; resolution rate (`resolved_flag`) analysis; incident trend over time. |
| **Q5. ABC & reorder prioritization** | `abc_summary` table + top 20 `reorder_review` rows. | Share of total consumption value per ABC class (Pareto check + chart); cross-reference Class A / high-criticality SKUs against actual stockout and waste rates from `weekly_inventory_clean`. |
| **Section 5 (Share)** | Bullet list of *"Use the following output tables..."* + 2 sentences from `executive_kpis`. | Replace placeholder template instructions with an actual narrative executive summary synthesizing findings from §4.1–§4.6. |
| **Section 6 (Act)** | 7 generic procurement best-practice recommendations + 30-60-90 table. | Tie each recommendation to specific underperforming suppliers, high-variance categories, high-waste/stockout SKUs, and top quality issue types discovered in §4. |

---

## 5. Quarto & Visualization Polish Issues

1. **Double-numbered section headings (Line 10 vs. Lines 39, 57, 111, 202, 204, …)**
   - YAML sets `number-sections: true` while headings also contain manual numbers (`# 1. Ask`, `## 4.1 Procurement spend...`). Quarto will render these as `2 1. Ask`, `5.1 4.1 Procurement spend...`, etc.
   - **Fix:** Either remove manual numbers from headings or set `number-sections: false`.
2. **Incomplete exploratory inspection (Lines 115–119, 131–137)**
   - `glimpse()` omits `suppliers` and `quality_incidents`; `audit_results` omits the 7 prepared summary tables.
3. **Unformatted tables & minimal charts**
   - Only `executive_kpis` (lines 356–362) formats numbers with `dollar()`/`percent()`. Use `knitr::kable()` or `gt` for clean HTML tables across §4.1–§4.5.
   - In §4.3 (lines 288–293), categories are plotted alphabetically instead of ordered by volume, legend labels show raw snake_case (`waste_units`, `stockout_units`), and y-axis lacks `scales::comma`.
   - None of the charts include subtitles, data labels, target/average reference lines, or captions.
4. **Minor formatting:** Extra blank lines at lines 65–67.

---

## 6. Recommended Priority Order for Remediation

1. **Unblock rendering:** Add `data/` CSVs (or generation script), rename `.qmd` to `Procurement_Case_Study_R.qmd`, and populate `README.md`.
2. **Fix bugs & statistical rigor:** Fix the §4.4 `reorder(..., FUN = sum)` / `fill = severity` chart bug, standardize join key types, guard `waste_rate` division, switch to spend/volume-weighted price variance and defect rates, and log dropped rows.
3. **Close analytical gaps:** Reconcile transaction-derived metrics against the 5 unused summary CSVs (or remove unused loads), add On-Time vs. In-Full and time-series visuals, join quality incidents to suppliers/products, and cross-check ABC Class A SKUs against stockouts/waste.
4. **Polish presentation:** Remove double-numbered headings, replace hardcoded §5 KPIs with inline R, format tables with `gt`/`kable`, and replace generic §5/§6 text with findings tied to the actual data.
