# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Assignment Part Title
**Part 1 — Business Data Cleaning, Validation & Excel Reporting**

---

## Business Problem Summary
A retail company exports order-level sales data from multiple internal systems. The raw dataset (`raw_orders.xlsx`) contains 932 records with a wide range of data quality issues including inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, and sales calculation mismatches. The goal is to produce a clean, validated, analysis-ready dataset along with summary reports that can be used for business review.

---

## Dataset Used
| Detail | Value |
|--------|-------|
| File | `raw_orders.xlsx` |
| Total raw rows | 932 |
| Columns | 21 |
| Key fields | order_id, order_date, ship_date, customer_name, segment, region, state, city, category, sub_category, product_name, ship_mode, quantity, unit_price, discount, sales, cost, profit, payment_status, order_status |

---

## Tools Used
- **Microsoft Excel / LibreOffice Calc** — manual review, pivot tables
- **Python 3** (pandas, openpyxl, numpy, matplotlib) — data cleaning pipeline, automated quality reporting, chart screenshots
- **Git & GitHub** — version control and submission

---

## Steps Performed

### Task 1 — Preserve Raw Data
- `data/raw_orders.xlsx` is kept **completely unchanged** as the original source.
- All cleaning work is performed in a separate file: `data/cleaned_orders.xlsx`.

### Task 2 — Clean Text Fields
- Stripped leading/trailing and double spaces from all text columns.
- Standardised all text to **Title Case** (e.g., `NORTH` → `North`, `consumer` → `Consumer`).
- Fixed `ship_mode` variants: `STANDARD CLASS`, `Standard  Class`, `standard class` → `Standard Class`.
- Fixed `segment` variant: `Small  Business` → `Small Business`.
- Normalised `order_status` and `payment_status` case variants (`completed`, `COMPLETED`, `CANCELLED` → `Completed`, `Cancelled`).

### Task 3 — Clean and Validate Dates
- Parsed all 4 mixed date formats (`DD-MM-YYYY`, `MM/DD/YYYY`, `DD Mon YYYY`, `YYYY-MM-DD`) using `format='mixed'`.
- Flagged unparseable dates as `Invalid` in `data_quality_flag`.
- Created `shipping_delay_days` = `ship_date − order_date`.
- Flagged records where `shipping_delay_days < 0` (ship before order) as `Invalid`.

### Task 4 — Handle Duplicates
- Identified **20 exact duplicate rows** → removed (kept first occurrence).
- Identified **32 rows** sharing a duplicate `order_id` with conflicting field values → **flagged** via `conflict_order_id = True` (not deleted).
- Full duplicate summary documented in `data_quality_report.xlsx`.

### Task 5 — Apply Business Rules
| Rule | Action |
|------|--------|
| Missing region (26 rows) | Filled as `Unknown` |
| Missing ship_mode (22 rows) | Filled as `Unknown` |
| Missing discount (18 rows) | Treated as `0` where other sales fields are valid |
| Negative discount (16 rows) | Flagged as `Negative` in `discount_invalid_flag` |
| Discount > 50% | Flagged as `Unusually High` |
| Cancelled orders | Excluded from completed-sales pivot summaries |
| Failed-payment orders | Excluded from completed-sales pivot summaries |
| Refunded/Returned orders | Separately summarised in `Issues by Region` pivot |
| Ship date before order date | Flagged as `Invalid` |

### Task 6 — Calculated Columns
| Column | Formula |
|--------|---------|
| `cleaned_discount` | `discount` clipped to [0, 0.5] |
| `calculated_sales` | `quantity × unit_price × (1 − cleaned_discount)` |
| `calculated_profit` | `calculated_sales − cost` |
| `profit_margin` | `calculated_profit ÷ calculated_sales` |
| `shipping_delay_days` | `ship_date − order_date` |
| `order_month` | Month extracted from `order_date` |
| `order_year` | Year extracted from `order_date` |
| `data_quality_flag` | `Clean` / `Warning` / `Invalid` per row |
| `discount_invalid_flag` | `OK` / `Negative` / `Unusually High` |
| `conflict_order_id` | `True` if order_id appears more than once with different data |
| `sales_mismatch` | `True` if `|calculated_sales − sales| > ₹1` |

### Task 7 — Data Quality Report (`data_quality_report.xlsx`)
Eight sheets covering:
1. Summary Dashboard
2. Missing Value Summary
3. Duplicate Records Summary
4. Invalid Discount Summary
5. Date Issue Summary
6. Order & Payment Status Issues
7. Sales vs Calculated Sales Mismatch (top 30 rows)
8. Final Record Count (Clean vs Flagged)

### Task 8 — Pivot Summary Report (`pivot_summary.xlsx`)
Six pivot sheets:
1. **By Region** — Sales & profit by region, sorted by Total Sales ↓
2. **By Category** — Sales & profit by category and sub-category, sorted by Total Sales ↓
3. **By Ship Mode** — Order count, total sales, avg delay by ship mode
4. **By Segment** — Profit margin by customer segment, sorted by margin ↓
5. **Issues by Region** — Cancelled / Returned / Failed orders count by region
6. **Monthly Trend** — Monthly sales, profit, and order count (chronological)

### Task 9 — Cleaning Log (`cleaning_log.md`)
Full documentation of all issues found, actions taken, business rules applied, assumptions, and limitations.

---

## Key Business Insights

1. **South region leads in sales** (₹1.6M from completed + paid orders), followed by West.
2. **Home Office segment has the highest average profit margin** at ~30.7%, making it the most efficient customer segment.
3. **56 records (6%) have sales calculation mismatches** vs. the reported sales figure — likely due to upstream rounding or discount application errors.
4. **16 records have negative discounts**, which is invalid and may indicate data entry errors.
5. **20 exact duplicate rows** were found, suggesting the export process pulls data from multiple overlapping sources.
6. **32 conflict order_id rows** were found — the same order_id with different data — requiring source-system investigation.
7. **Ship date before order date** was found in 2 records — likely data entry or system clock issues.
8. **Standard Class** is the most-used ship mode; cancellation rates are highest in certain Southern states.

---

## Summary of Data Quality Issues Found

| Issue | Count |
|-------|-------|
| Exact duplicate rows | 20 |
| Conflict order_id rows | 32 |
| Missing region | 26 |
| Missing ship_mode | 22 |
| Missing discount | 18 |
| Negative discount | 16 |
| Unusually high discount (>50%) | Several |
| Ship date before order date | 2 |
| Sales calculation mismatch | 56 |
| Mixed date formats | Throughout |
| Case inconsistencies in text fields | Throughout |

---

## Summary of Final Quality Flags

| Flag | Count |
|------|-------|
| ✅ Clean | 714 |
| ⚠️ Warning | 70 |
| ❌ Invalid | 128 |
| **Total in cleaned file** | **912** |

---

## Assumptions and Limitations

### Assumptions
1. Date parsing used `dayfirst=False` (MM-first) for ambiguous dates like `01/02/2024`.
2. Discount > 50% is flagged as "Unusually High" but not removed — may be valid bulk/promotional discount.
3. `cleaned_discount` is capped at 0.5 (50%) for calculation purposes.
4. `calculated_profit = calculated_sales − cost` (cost column taken as reported).
5. Conflict order_ids are retained for human review, not auto-deleted.
6. `Returned` order_status treated equivalent to `Refunded` for exclusion from completed-sales summaries.

### Known Limitations
1. Ambiguous dates (e.g., 01/02/2024 — Jan 2 or Feb 1?) resolved using pandas MM-first default; some may be incorrectly parsed.
2. Sales mismatch threshold of ₹1 may miss small rounding errors; could also include legitimate partial returns.
3. Cannot determine the "correct" value for conflict order_ids without original source systems.
4. No customer master data available to validate `customer_id` vs `customer_name` consistency.
5. `cost` column is taken as-is — no market benchmark validation was performed.

---

## Screenshots Included

| File | Shows |
|------|-------|
| `screenshots/raw_data_preview.png` | Raw dataset before cleaning — highlighting case issues and formatting problems |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with colour-coded quality flags (Green=Clean, Yellow=Warning, Pink=Invalid) |
| `screenshots/pivot_summary_1.png` | Sales & profit by Region (bar+line) and Category (pie chart) |
| `screenshots/pivot_summary_2.png` | Monthly sales trend and profit margin by customer segment |

---

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx          ← Original untouched dataset
│   └── cleaned_orders.xlsx      ← Cleaned & validated dataset with calculated columns
├── outputs/
│   ├── data_quality_report.xlsx ← 8-sheet quality report
│   ├── pivot_summary.xlsx       ← 6-sheet pivot analysis
│   └── cleaning_log.md          ← Full cleaning log
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
