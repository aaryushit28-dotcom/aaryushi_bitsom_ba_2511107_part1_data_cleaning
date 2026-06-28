# Data Cleaning Log — Part 1: Business Data Cleaning & Excel Reporting

## Dataset Overview
- **Raw file**: `raw_orders.xlsx`
- **Total raw rows**: 932 | **Columns**: 21
- **Columns**: order_id, order_date, ship_date, customer_id, customer_name, segment, region, state, city, category, sub_category, product_name, ship_mode, quantity, unit_price, discount, sales, cost, profit, payment_status, order_status

---

## Issues Found

### 1. Text / Formatting Issues
- Mixed case in `region` (NORTH, north, North), `segment`, `ship_mode`, `order_status`, `payment_status`.
- Leading/trailing/double spaces in `customer_name`, `segment` ('Small  Business'), `ship_mode`.
- `ship_mode` variants: 'STANDARD CLASS', 'Standard  Class', 'standard class' → all mean Standard Class.

### 2. Date Issues
- Mixed date formats in the same column: DD-MM-YYYY, MM/DD/YYYY, 'DD Mon YYYY', YYYY-MM-DD.
- 0 unparseable order_date values.
- 0 unparseable ship_date values.
- 94 records where ship_date is earlier than order_date.

### 3. Duplicate Records
- 20 fully identical (exact) duplicate rows.
- 24 rows share an order_id but have different field values (conflicts).

### 4. Missing Values
- `region`: 26 missing
- `ship_mode`: 22 missing
- `discount`: 26 missing

### 5. Invalid Discounts
- Negative discounts: 15 rows (discount < 0).
- Unusually high discounts (> 0.5): 7 rows.

### 6. Sales Calculation Mismatches
- 56 rows where quantity × unit_price × (1 − discount) ≠ reported sales by > ₹1.

---

## Cleaning Actions Performed

- TEXT: Stripped extra spaces, normalised to Title Case on all text fields.
- TEXT: Fixed ship_mode variants (STANDARD CLASS, double-space, lowercase → Standard Class, etc).
- TEXT: Fixed segment 'Small  Business' → 'Small Business'.
- TEXT: Normalised order_status & payment_status case (completed/COMPLETED → Completed).
- DATES: Parsed all mixed formats (DD-MM-YYYY, MM/DD/YYYY, 'DD Mon YYYY', YYYY-MM-DD) using format='mixed'.
- DATES: Missing/unparseable order_date: 0 | ship_date: 0 → flagged Invalid.
- DATES: Ship date before order date: 94 records → flagged Invalid.
- DATES: Created shipping_delay_days column.
- DUPLICATES: Exact duplicate rows found & removed: 20 (kept first occurrence).
- DUPLICATES: Duplicate order_id with conflicting data: 24 rows → FLAGGED, not removed.
- RULES: Missing region → 'Unknown' (25 rows).
- RULES: Missing ship_mode → 'Unknown' (21 rows).
- RULES: Missing discount → 0 (26 rows, only if other fields valid).
- RULES: Negative discount (15 rows) → flagged 'Negative' in discount_invalid_flag.
- RULES: Discount > 0.5 (7 rows) → flagged 'Unusually High'.
- RULES: Cancelled & Failed-payment orders excluded from completed sales pivot summaries.
- RULES: Refunded/Returned orders separately summarised in pivot.
- RULES: Ship date before order date (94 rows) → flagged Invalid.
- COLS: cleaned_discount, calculated_sales, calculated_profit, profit_margin, shipping_delay_days, order_month, order_year, data_quality_flag created.
- QUALITY: Clean=714 | Warning=70 | Invalid=128.
- MISMATCH: 56 rows where calculated_sales ≠ reported sales by >₹1.

---

## Business Rules Applied

| Rule Area | Action |
|-----------|--------|
| Missing region | Filled as 'Unknown'; flagged in quality report |
| Missing ship_mode | Filled as 'Unknown'; flagged in quality report |
| Missing discount | Treated as 0 when all other sales fields are valid |
| Negative discount | Flagged as 'Negative' in discount_invalid_flag column |
| Discount > 50% | Flagged as 'Unusually High' |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed-payment orders | Excluded from completed sales pivot summaries |
| Refunded/Returned orders | Separately summarised in 'Issues by Region' pivot sheet |
| Ship date before order date | Flagged as Invalid in data_quality_flag |
| Duplicate order_id with conflicts | Flagged via conflict_order_id column; not deleted |

---

## Assumptions Made

1. Date parsing used `format='mixed'` with `dayfirst=False` (MM-first for ambiguous dates like 01/02/2024).
2. Discount > 0.5 (50%) is treated as 'Unusually High' — flagged but not removed.
3. `calculated_sales = quantity × unit_price × (1 − cleaned_discount)` where cleaned_discount is clipped to [0, 0.5].
4. `calculated_profit = calculated_sales − cost`.
5. Conflict order_ids are flagged but retained; resolution requires original source system data.
6. 'Returned' order_status treated as equivalent to 'Refunded' for exclusion from main sales summaries.

---

## Records Summary

| Status | Count |
|--------|-------|
| Raw records | 932 |
| Exact duplicates removed | 20 |
| Records in cleaned file | 912 |
| ✅ Clean (no issues) | 714 |
| ⚠️ Warning (minor issues) | 70 |
| ❌ Invalid (serious issues) | 128 |
| Completed + Paid (analysis-ready) | 602 |

---

## Limitations

1. Ambiguous dates (e.g., 01/02/2024 → Jan 2 or Feb 1) — resolved using pandas MM-first default.
2. Sales mismatch may partly be due to rounding in source system; difference > ₹1 used as threshold.
3. Cannot determine 'correct' value for conflicting order_ids without original source systems.
4. No customer master to validate customer_id vs customer_name consistency.
5. Cost column taken as-is; no validation of cost vs market benchmarks.