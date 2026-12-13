# Case Study Code Review & Learning Guide

**Reviewed file:** `Procurement_Case_Study_R +Acyal usabe in_project.qmd` (and `README.md`)  
**Purpose of this review:** Help you turn a solid draft case study into a **reproducible, bug-free, interview-ready portfolio project**. Every finding below explains **what** is happening, **why** it matters in real-world analytics, and **how** to fix it with concrete before/after R examples.

---

## 1. What You Did Well (Keep Doing These!)

Before diving into fixes, there are several genuinely strong habits in this notebook that hiring managers and senior analysts look for:

- **Clear analytical structure:** Using the six-phase framework (**Ask → Prepare → Process → Analyze → Share → Act**) makes the narrative easy to follow from business problem to recommendation.
- **Non-destructive data cleaning:** Creating `po_clean`, `weekly_inventory_clean`, and `quality_clean` instead of overwriting the raw objects is great practice—it makes debugging and auditing much easier.
- **Explicit join validation (`join_check`, lines 191–197):** Checking for unmatched foreign keys after a `left_join()` is a habit many junior analysts skip.
- **Analytical honesty:** Calling out that the dataset is descriptive (not causal), noting that `estimated_loss` is not audited financial loss, and recommending that stakeholders validate metric definitions shows strong judgment.
- **Writing helper functions (`read_project_csv`, `quality_audit`):** Packaging repetitive logic into small functions keeps your code DRY (Don't Repeat Yourself).

---

## 2. Reproducibility: Making Sure Anyone Can Run Your Work

Think of a GitHub repo as a **kitchen you're handing to someone else**: if they clone your repo and run your render command, it should work on the first try without guessing.

### 2.1 The `data/` folder and all 12 CSVs are missing (Lines 37, 68–86)
- **What's happening:** Your code reads 12 CSV files from `data/`, but there is no `data/` directory in the repository, and no rendered `.html` report either. Running `quarto render` fails immediately on line 74.
- **Why it matters:** A recruiter, reviewer, or teammate cloning your repo cannot run your code or see a single chart or table. In portfolio reviews, a non-runnable repo with no visible output is often skipped within 30 seconds.
- **How to fix it:**
  - If the dataset is synthetic or publicly shareable, commit the `data/` folder directly to the repo.
  - If the dataset cannot be committed (too large or private), add a script or download instructions in `README.md` **and** commit a rendered `Procurement_Case_Study_R.html` (or publish it via GitHub Pages) so people can still read your finished report and charts.

### 2.2 Filename typos and mismatch with your render command (Repo root & Line 425)
- **What's happening:** The file in the repo is named `Procurement_Case_Study_R +Acyal usabe in_project.qmd`, while line 425 tells users to run:
  ```bash
  quarto render Procurement_Case_Study_R.qmd
  ```
- **Why it matters:** Spaces and `+` signs in filenames break shell commands unless quoted, typos hurt first impressions, and a mismatched command means your own Reproducibility section fails when copy-pasted.
- **How to fix it:** Rename the file to `Procurement_Case_Study_R.qmd` (using `git mv`) so the filename is clean and matches line 425.

### 2.3 Expand `README.md` and add basic repo hygiene
- **What's happening:** `README.md` currently has only a single title line (`# Food-Service-Procurement-Analytics-Case-Study`), and there is no `.gitignore` or environment info.
- **Why it matters:** `README.md` is the front door of your project on GitHub. It's where readers decide whether to open your code.
- **How to fix it:**
  1. Update `README.md` with: a 3-sentence project summary, 3–4 key headline findings, a link to the rendered report, prerequisites (R, Quarto, packages), and exact steps to reproduce.
  2. Add a `.gitignore` (for `.Rproj.user`, `.Rhistory`, `.RData`, `*_files/`) and optionally a `sessionInfo()` chunk at the bottom of the `.qmd` (or use `renv`) so readers know which R/package versions produced your results.
  3. Normalize line endings from Windows CRLF (`\r\n`) to Unix LF (`\n`).

---

## 3. R & Tidyverse Bugs to Fix (and Why They Happen)

### 3.1 Subtle `ggplot2` bug: Sorting by `mean` while stacking by `sum` (Lines 299–321)
- **What's happening:** `quality_by_issue` is grouped by **two** columns (`issue_type` and `severity`), so each `issue_type` has multiple rows (one per severity level). Then your plot runs:
  ```r
  # Current (buggy)
  ggplot(quality_by_issue,
         aes(x = reorder(issue_type, estimated_loss), y = estimated_loss)) +
    geom_col()
  ```
- **Why it's a trap:** Two things happen silently:
  1. `reorder()` defaults to `FUN = mean`, **not** `sum`. So if Issue A has 3 severities averaging $10k (total $30k) and Issue B has 1 severity of $15k (total $15k), `reorder()` puts Issue B *above* Issue A even though Issue A's stacked bar is twice as tall!
  2. Without `fill = severity`, `geom_col()` stacks the severity rows on top of each other in the exact same color, hiding the severity breakdown you just computed.
- **How to fix it:** Pass `FUN = sum` to `reorder()` and map `fill = severity` so the visual matches the table:
  ```r
  # Fixed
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

### 3.2 Join key type-mismatch risk (Lines 164–165, 183–189, 268–269)
- **What's happening:** You cast `supplier_id` and `product_id` to `character` in `po_clean`, but you did **not** cast them in `products`, `suppliers`, or `weekly_inventory_clean`.
- **Why it matters:** `readr::read_csv()` guesses column types from the data. If `product_id` is numeric (`1001`) in `products.csv` and you cast it to `"1001"` in `po_clean`, `dplyr::left_join()` will crash with `Can't join ... <character> vs <double>`. Always normalize join keys on **both** sides of a join!
- **How to fix it:**
  ```r
  products <- products %>% mutate(product_id = as.character(product_id))
  suppliers <- suppliers %>% mutate(supplier_id = as.character(supplier_id))
  weekly_inventory_clean <- weekly_inventory %>%
    mutate(
      product_id = as.character(product_id),
      week_start = as.Date(week_start)
    ) %>%
    filter(!is.na(product_id), !is.na(week_start))
  ```

### 3.3 Fragile composite-key check with `paste()` + missing `incident_id` check (Lines 144–155)
- **What's happening:** Line 151 checks duplicate product-week keys using `sum(duplicated(paste(weekly_inventory$product_id, weekly_inventory$week_start)))`, and `quality_incidents$incident_id` is not checked at all.
- **Why it matters:** `paste()` converts `NA` into the literal string `"NA"` and joins values with a space, which can create false duplicates if values contain spaces or `NA`s. Using `dplyr::distinct()` or `dplyr::count()` is safer and more idiomatic in the tidyverse.
- **How to fix it:**
  ```r
  dup_inventory_keys <- weekly_inventory %>%
    count(product_id, week_start) %>%
    filter(n > 1) %>%
    nrow()

  dup_incident_ids <- sum(duplicated(quality_incidents$incident_id))
  ```

### 3.4 Guard against division by zero in `waste_rate` (Line 275)
- **What's happening:** `waste_rate = waste_units / demand_units` has no protection if a category has `demand_units == 0`.
- **Why it matters:** In R, `5 / 0` produces `Inf` and `0 / 0` produces `NaN`, which silently break downstream averages and charts.
- **How to fix it:**
  ```r
  waste_rate = if_else(demand_units > 0, waste_units / demand_units, NA_real_),
  stockout_rate = if_else(demand_units > 0, stockout_units / demand_units, NA_real_)
  ```

### 3.5 Log dropped rows instead of filtering silently (Lines 169, 173, 177, 200)
- **What's happening:** Your processing note on line 200 says *"It does not silently delete unusual values"*, yet lines 169, 173, and 177 filter out rows with `NA` keys without printing how many rows were removed.
- **Why it matters:** Even if 0 rows were dropped today, printing an explicit before/after row-count audit proves to stakeholders that no data disappeared mysteriously.
- **How to fix it:**
  ```r
  tibble(
    dataset = c("purchase_order_lines", "weekly_inventory_demand", "quality_incidents"),
    raw_rows = c(nrow(po), nrow(weekly_inventory), nrow(quality_incidents)),
    clean_rows = c(nrow(po_clean), nrow(weekly_inventory_clean), nrow(quality_clean)),
    dropped_rows = raw_rows - clean_rows
  )
  ```

### 3.6 Be careful with global `warning: false` and redundant imports (Lines 15–16, 64)
- **What's happening:** Setting `warning: false` globally hides real problems like `as.Date()` silently turning unparseable dates into `NA` or `left_join()` warning about many-to-many matches. Also, `library(lubridate)` (line 64) is already loaded by `library(tidyverse)` (in tidyverse 2.0+) and is never used.
- **Best practice:** Keep `warning: true` while developing so R tells you when something unexpected happens; only suppress specific, understood warnings at the chunk level once you've verified them.

---

## 4. Analytical & Statistical Thinking (Leveling Up Your Rigor)

This is the section that separates an **entry-level** portfolio project from a **standout** one.

### 4.1 Never take an unweighted average of percentages or rates (Lines 212, 244)
- **What's happening:**
  - Line 212: `mean_price_variance_pct = mean(price_variance_pct, na.rm = TRUE)`
  - Line 244: `avg_defect_rate = mean(defect_rate, na.rm = TRUE)`
- **Why this misleads stakeholders (concrete intuition):**
  Imagine a category with just two purchase orders:
  - Order 1: **$100** spend, **+20%** price variance (+$20)
  - Order 2: **$100,000** spend, **0%** price variance ($0)
  - Your unweighted `mean(price_variance_pct)` reports **+10% price variance**—making it look like the category is massively over budget—when actual spend variance is **$20 / $100,100 = +0.02%**!
  - The exact same distortion happens with `avg_defect_rate`: a 1-unit order with 1 defect (100% defect rate) shouldn't carry the same weight as a 10,000-unit order with 10 defects (0.1% defect rate).
- **How to fix it:** Compute **weighted** ratios from the underlying numerators and denominators:
  ```r
  # Spend-weighted price variance (example using invoice_amount as weight)
  weighted_price_var_pct = weighted.mean(price_variance_pct, w = invoice_amount, na.rm = TRUE)

  # Volume-weighted defect rate
  defect_rate = sum(defective_qty, na.rm = TRUE) / sum(received_qty, na.rm = TRUE)
  ```
- **Bonus on `avg_days_late` (Line 243):** Averaging `days_late` across *all* deliveries (including on-time/early orders where `days_late <= 0`) dilutes how severe delays actually are. Report **both** overall `avg_days_late` and `avg_days_late_when_late = mean(days_late[days_late > 0], na.rm = TRUE)`.

### 4.2 Don't load data you don't use—and actually run the reconciliation you recommend (Lines 79–85, 230, 382)
- **What's happening:** You load 12 CSVs in Section 2, but **5 of them are never used in any R chunk**:
  - `category_spend`, `supplier_scorecard`, `inventory_summary`, `quality_summary`, and `data_quality_checks`.
  - Even more noticeably, lines 230 and 382 tell the reader *"Compare it with the transaction-derived table above"* and *"reconcile summary totals to the transaction-level data"*, without running that comparison in code!
- **Why it matters:** In real jobs, reconciling a pre-built summary table against raw transaction data is one of the most valuable things an analyst can do—it catches broken ETL pipelines and mismatched KPI definitions. Leaving loaded tables unused looks like unfinished code.
- **How to fix it:** Add a compact **Transaction vs. Summary Reconciliation** table in Section 4.6 (or Section 3):
  ```r
  reconciliation <- tibble(
    metric = c("Total spend", "Overall OTIF", "On-time rate", "In-full rate",
               "Waste units", "Stockout units", "Quality incidents"),
    from_transactions = c(
      sum(po_clean$invoice_amount, na.rm = TRUE),
      mean(po_clean$otif_flag, na.rm = TRUE),
      mean(po_clean$on_time_flag, na.rm = TRUE),
      mean(po_clean$in_full_flag, na.rm = TRUE),
      sum(weekly_inventory_clean$waste_qty, na.rm = TRUE),
      sum(weekly_inventory_clean$stockout_qty, na.rm = TRUE),
      nrow(quality_clean)
    ),
    from_executive_kpis = c(
      executive_kpis$total_received_spend,
      executive_kpis$overall_otif_rate,
      executive_kpis$overall_on_time_rate,
      executive_kpis$overall_in_full_rate,
      executive_kpis$total_waste_units,
      executive_kpis$total_stockout_units,
      executive_kpis$total_quality_incidents
    )
  ) %>%
    mutate(difference = from_transactions - from_executive_kpis)
  ```
  And in Section 3, display `data_quality_checks` alongside your own `audit_results`!

### 4.3 Use the attributes you joined (Lines 184–189)
- **What's happening:** `po_enriched` joins `criticality`, `storage_type`, `region`, and `contract_status`, but none of those four columns ever appear in Section 4.
- **Why it matters:** Those columns hold high-value business questions! For example:
  - Do **non-contracted** suppliers have worse price variance or OTIF than contracted ones (`contract_status`)?
  - Are **refrigerated/perishable** items driving most of the waste (`storage_type`)?
  - Are **high-criticality** items suffering stockouts (`criticality`)?
- **How to fix it:** Either analyze these dimensions in Section 4 (recommended!) or drop unused columns from the `select()` if you intentionally leave them out of scope.

### 4.4 Replace hardcoded numbers in prose with inline R (Line 380)
- **What's happening:** Line 380 types out `$19,120,359.05`, `40.0%`, `89.6%`, `45.1%`, `53,825`, `35,813.4`, and `260` by hand.
- **Why it matters:** The whole superpower of Quarto/R Markdown is **dynamic reporting**—when the underlying CSV updates next month, your prose updates automatically with zero copy-paste errors.
- **How to fix it:** Use inline R expressions inside your Markdown text:
  ```markdown
  The supplied executive KPI file reports total received spend of
  **`r dollar(executive_kpis$total_received_spend)`**, an overall OTIF rate of
  **`r percent(executive_kpis$overall_otif_rate, accuracy = 0.1)`**, an on-time rate of
  **`r percent(executive_kpis$overall_on_time_rate, accuracy = 0.1)`**, and an in-full rate of
  **`r percent(executive_kpis$overall_in_full_rate, accuracy = 0.1)`**.
  ```
- **Sharp data-sense observation to add:** Notice `35,813.4` stockout units has a decimal (`.4`). Calling that out as a data-quality question (*"Are units measured in cases/pounds/gallons, or are stockouts estimated?"*) shows real analytical curiosity.

---

## 5. Answering Your Business Questions Completely

You wrote five sharp analytical questions in Section 1—use them as a checklist to make sure every question gets a complete, visual, and actionable answer:

| Question | What You Have | What Would Make It Complete |
|---|---|---|
| **Q1. Spend & price variance by category** | Spend table + spend bar chart + unweighted mean variance %. | Add **spend-weighted** variance % and total variance $, plot price variance by category, and show a **monthly spend trend** (`order_date` is already parsed!). |
| **Q2. Supplier on-time, in-full, OTIF** | Supplier summary table + OTIF-only bar chart. | **Big story here:** On-time is ~89.6% while In-Full is ~45.1%—meaning *short shipments*, not late trucks, are tanking OTIF (~40.0%)! Show a side-by-side **On-Time vs. In-Full vs. OTIF** chart, plus a **Spend vs. OTIF scatter plot** (sized by PO lines) so high-spend problem suppliers jump off the page. |
| **Q3. Inventory waste & stockout exposure** | Category totals, `waste_rate`, dodged bar chart. | Add `stockout_rate`, break down by `storage_type` (fresh/frozen vs. dry), list the top 10 worst SKUs, and check weekly seasonality using `week_start`. |
| **Q4. Quality incidents & estimated losses** | Table by `issue_type` & `severity` + bar chart (needs bug fix). | Join `quality_clean` to `suppliers` and `products` so you can answer **"Who and what is causing quality losses?"**, plus track resolution rate (`resolved_flag`) and incident trends over time. |
| **Q5. ABC & reorder prioritization** | `abc_summary` table + top 20 `reorder_review` rows. | Add `% of total annual consumption value` per ABC class (verify the classic 80/15/5 Pareto rule with a chart), and **join `reorder_recommendations` to `weekly_inventory_clean`** to spotlight Class A / high-criticality SKUs that are actively stocking out! |

### Turn Sections 5 (Share) and 6 (Act) from a Template into a Story
- **Section 5 (Lines 369–376)** currently reads like instructions to yourself: *"Use the following output tables and charts in a portfolio presentation or dashboard..."*. Replace that with a **3–5 bullet Executive Summary** stating the actual findings (e.g., *"Category X drives Y% of total spend; Supplier Z has $M in spend at only K% in-full..."*).
- **Section 6 (Lines 388–394)** currently lists 7 generic procurement best practices that could apply to any company without even seeing the data. Make every recommendation **specific and evidence-backed**—name the exact top 2–3 suppliers, categories, quality issue types, and Class A SKUs your analysis surfaced!

---

## 6. Quarto & Data Visualization Polish

Small presentation details make a huge difference in how professional a Quarto HTML report feels:

1. **Fix double-numbered headings (Line 10 vs. Lines 39, 57, 111, 202, 204, …)**
   - Your YAML has `number-sections: true`, **and** your Markdown headings include manual numbers (`# 1. Ask`, `## 4.1 Procurement spend...`). Quarto will render those as `2 1. Ask` and `5.1 4.1 Procurement spend...`.
   - **Fix:** Either remove manual numbers from the headings (`# Ask`, `## Procurement spend...`) or set `number-sections: false`.

2. **Format your output tables for humans**
   - Right now, only `executive_kpis` (lines 356–362) formats dollars and percentages; all other tables print raw tibbles with unformatted decimals (`0.4001234`, `19120359.05`).
   - **Fix:** Format tables with `knitr::kable()` or the `gt` package (e.g., `gt() %>% fmt_currency(...) %>% fmt_percent(...)`).

3. **Upgrade your `ggplot2` visuals**
   - In **§4.3 (lines 288–293)**, categories are plotted alphabetically instead of ordered by volume, legend labels show raw column names (`waste_units`, `stockout_units`), and the axis lacks comma formatting. Clean it up with:
     ```r
     inventory_long <- inventory_by_category %>%
       select(category, `Waste units` = waste_units, `Stockout units` = stockout_units) %>%
       pivot_longer(-category, names_to = "measure", values_to = "units")

     ggplot(inventory_long,
            aes(x = reorder(category, units, FUN = sum), y = units, fill = measure)) +
       geom_col(position = "dodge") +
       coord_flip() +
       scale_y_continuous(labels = comma) +
       labs(title = "Inventory waste and stockout units by category",
            subtitle = "Ordered by combined waste + stockout volume",
            x = NULL, y = "Units", fill = NULL) +
       theme_minimal()
     ```
   - Across all charts, add **subtitles that state the takeaway** (e.g., *"In-full fulfillment (45.1%) is the primary driver of low OTIF (40.0%)"*) and reference lines (`geom_hline()` for overall average or target).

4. **Complete your exploratory checks (Lines 115–119, 131–137)**
   - Include `suppliers` and `quality_incidents` in your `glimpse()` inspection (or summarize all 12 datasets cleanly in one table) and trim the extra blank lines at lines 65–67.

---

## 7. Your Step-by-Step Improvement Roadmap

Work through these in order—each step builds cleanly on the last:

### Phase 1 — Quick Wins (~30 min, Unblocks Everything)
- [ ] Add the `data/` CSVs (or a data script) and verify `quarto render` runs end-to-end with zero errors.
- [ ] Rename the `.qmd` file to `Procurement_Case_Study_R.qmd`.
- [ ] Remove duplicate section numbering (`number-sections: false` or drop manual numbers).
- [ ] Write a clear `README.md` and commit the rendered `.html` report (or enable GitHub Pages).

### Phase 2 — Fix Bugs & Statistical Accuracy (~1 hour)
- [ ] Fix the §4.4 `reorder(..., FUN = sum)` + `fill = severity` chart bug.
- [ ] Cast `product_id` and `supplier_id` to `character` on **all** tables before joining.
- [ ] Switch `mean_price_variance_pct` and `avg_defect_rate` to spend/volume-weighted calculations; add `avg_days_late_when_late` and `stockout_rate` with zero-division guards.
- [ ] Print a raw-vs-clean dropped-row audit table and replace `paste()` in the composite-key check with `count()` / `distinct()`.
- [ ] Replace hardcoded KPIs in §5 with inline R expressions.

### Phase 3 — Portfolio-Differentiating Upgrades (~2 hours)
- [ ] Add a transaction-vs-summary reconciliation table (using the 5 currently unused summary CSVs) and display `data_quality_checks`.
- [ ] Build an **On-Time vs. In-Full vs. OTIF** chart and a **Spend vs. OTIF** bubble/scatter chart.
- [ ] Join `quality_clean` to `suppliers` and `products`, and cross-check ABC Class A SKUs against stockouts/waste.
- [ ] Format tables with `gt` or `knitr::kable()` and add takeaway subtitles to every chart.
- [ ] Rewrite §5 (Share) and §6 (Act) around the **specific** categories, suppliers, issue types, and SKUs your data reveals.

---

## 8. Portfolio Interview Tip

When you walk an interviewer through this project, lead with the **business story**, not the code:

> *"At first glance, overall OTIF is 40%—which looks like a broad delivery problem. When I separated On-Time (89.6%) from In-Full (45.1%), it became clear that trucks are arriving on time, but orders are arriving short. That shifts the action plan completely—from logistics/carrier scheduling to supplier fill-rate compliance and order-quantity planning."*

That single insight—separating a composite KPI into its components to pinpoint the real operational lever—is exactly what great data analysts do.
