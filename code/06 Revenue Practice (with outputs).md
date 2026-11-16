# 06 Revenue Practice — derived column + aggregate

Rendered snapshot of `06 Revenue Practice - derived column + aggregate.ipynb` **with cell outputs included** (generated 2026-11-16). The `.ipynb` notebook is the source of truth — regenerate this file after updates. Values in backticks show padded whitespace; NULLs are written as NULL.

Part 6 (final) of the interview drill on the dirty retail-orders dataset. Picks up exactly where **05 Date Cleaning Practice** left off: `orders_dated` — 20 rows with every clean column in place (`quantity_clean` INT, `country_clean`, `unit_price_clean` DECIMAL(12,2), `order_date_clean` DATE, `is_future_order` 0/1).

**The question:** derive `revenue = quantity_clean * unit_price_clean` and aggregate **total revenue per country** — with the report's own decision on the future-dated order (ORD1010, $1200) and verified handling of NULL-price rows (ORD1005, ORD1015).

The full chain this closes: **01 dedup → 02 nulls → 03 standardize → 04 price → 05 dates → 06 revenue**.

## Dataset — `orders_dated` (output of Notebook 05, 20 rows)

```python
from datetime import date

from pyspark.sql.functions import col

orders_dated = spark.createDataFrame(
    orders_dated_rows,
    "order_id STRING, customer_name STRING, country STRING, product STRING, quantity STRING, unit_price STRING, order_date STRING, ingested_at STRING, quantity_clean INT, country_clean STRING, unit_price_clean STRING, order_date_clean DATE, is_future_order INT",
).withColumn("unit_price_clean", col("unit_price_clean").cast("decimal(12,2)"))

display(orders_dated)
```

**Output — 20 rows, 13 fields; the columns this notebook works with:**

| order_id | country_clean | unit_price_clean | order_date_clean | is_future_order |
| --- | --- | --- | --- | --- |
| ORD1001 | USA | 1200.00 | 2024-05-13 | 0 |
| ORD1002 | CANADA | 25.50 | 2024-05-14 | 0 |
| ORD1003 | USA | 45.00 | 2024-05-15 | 0 |
| ORD1004 | UK | 180.00 | 2024-05-16 | 0 |
| ORD1005 | USA | NULL | 2024-05-17 | 0 |
| ORD1006 | CANADA | 60.00 | 2024-05-18 | 0 |
| ORD1007 | USA | 25.50 | 2024-05-22 | 0 |
| ORD1008 | USA | 45.00 | 2024-05-20 | 0 |
| ORD1009 | USA | 180.00 | 2024-06-10 | 0 |
| ORD1010 | CANADA | 1200.00 | 2050-01-01 | 1 |
| ORD1011 | USA | 25.50 | 2024-05-23 | 0 |
| ORD1012 | UK | 0.00 | 2024-05-24 | 0 |
| ORD1013 | CANADA | 180.00 | 2024-05-25 | 0 |
| ORD1014 | USA | 45.00 | 2024-05-26 | 0 |
| ORD1015 | USA | NULL | NULL | 0 |
| ORD1016 | CANADA | 25.50 | 2024-05-28 | 0 |
| ORD1017 | USA | 180.00 | 2024-05-29 | 0 |
| ORD1018 | USA | 60.00 | 2024-05-30 | 0 |
| ORD1019 | UK | 45.00 | 2024-05-31 | 0 |
| ORD1020 | CANADA | 25.50 | 2024-06-01 | 0 |

(The raw STRING columns — `country`, `unit_price`, `order_date`, `quantity` — are also present, unchanged; full 13-field schema matches Notebook 05's output. The price is created as STRING and cast, since `createDataFrame` rejects Python floats for DECIMAL columns.)

## 1. Deriving revenue and aggregating per country — notes

* INT × DECIMAL(12,2) → **DECIMAL(23,2)** — type math propagates; the derived column is exact money, no float drift. Cast before math: strings can't be multiplied.
* **Cleaning flags, reports decide:** ORD1010 stays in `orders_dated` forever; the report filters `.filter(col("is_future_order") == 0)` before the `groupBy`. The flag doesn't decide — it **enables** the decision. `filter` ≠ drop: the row lives on for other consumers (a data-quality report wants exactly the flagged rows).
* Say-aloud version: *"A monthly revenue report excludes future-dated orders — a 2050 order isn't this quarter's revenue. In a date-bucketed report it creates a phantom future month and inflates revenue that may not be real."*
* SUM (and AVG/MIN/MAX/COUNT(col)) skip NULLs — NULL means **unknown, not zero**; skipping is the SQL standard, not an accident.
* Dangerous when: totals look complete but aren't (silent omission); an all-NULL group sums to NULL, not 0; `SUM(revenue)/COUNT(*)` ≠ `AVG(revenue)` when NULLs exist; if NULL means 0 in the business, `COALESCE` first.

## Solution — `revenue` and `revenue_by_country`

```python
from pyspark.sql.functions import col

orders_rev = orders_dated.withColumn("revenue", col("quantity_clean") * col("unit_price_clean"))
revenue_by_country = orders_rev.filter(col("is_future_order") == 0 ).groupBy("country_clean").sum("revenue")
revenue_by_country.display()
orders_rev.display()
```

**Output — `revenue_by_country` (3 rows, future order excluded):**

| country_clean | sum(revenue) |
| --- | --- |
| USA | 3840.00 |
| CANADA | 691.50 |
| UK | 270.00 |

**Output — `orders_rev` (20 rows, `revenue` as decimal(23,2)) for every row:**

| order_id | quantity_clean | unit_price_clean | revenue |
| --- | --- | --- | --- |
| ORD1001 | 2 | 1200.00 | 2400.00 |
| ORD1002 | 5 | 25.50 | 127.50 |
| ORD1003 | 1 | 45.00 | 45.00 |
| ORD1004 | 1 | 180.00 | 180.00 |
| ORD1005 | 3 | NULL | NULL |
| ORD1006 | 0 | 60.00 | 0.00 |
| ORD1007 | 9 | 25.50 | 229.50 |
| ORD1008 | 1 | 45.00 | 45.00 |
| ORD1009 | 2 | 180.00 | 360.00 |
| ORD1010 | 1 | 1200.00 | 1200.00 |
| ORD1011 | 1 | 25.50 | 25.50 |
| ORD1012 | 2 | 0.00 | 0.00 |
| ORD1013 | 2 | 180.00 | 360.00 |
| ORD1014 | 3 | 45.00 | 135.00 |
| ORD1015 | 1 | NULL | NULL |
| ORD1016 | 5 | 25.50 | 127.50 |
| ORD1017 | 1 | 180.00 | 180.00 |
| ORD1018 | 7 | 60.00 | 420.00 |
| ORD1019 | 2 | 45.00 | 90.00 |
| ORD1020 | 3 | 25.50 | 76.50 |

## Verification — zero vs null, filter vs no filter

```python
from pyspark.sql.functions import col

orders_rev.select("order_id", "quantity_clean", "unit_price_clean", "revenue") \
    .filter(col("order_id").isin("ORD1006", "ORD1010", "ORD1012", "ORD1005", "ORD1015")) \
    .display()

orders_rev.groupBy("country_clean").sum("revenue").display()   # no future filter: CANADA = 1891.50
```

**Output — 5 test rows (zero ≠ NULL):**

| order_id | quantity_clean | unit_price_clean | revenue |
| --- | --- | --- | --- |
| ORD1005 | 3 | NULL | NULL |
| ORD1006 | 0 | 60.00 | 0.00 |
| ORD1010 | 1 | 1200.00 | 1200.00 |
| ORD1012 | 2 | 0.00 | 0.00 |
| ORD1015 | 1 | NULL | NULL |

**Output — same aggregation WITHOUT the future filter (the phantom 1200 inside CANADA):**

| country_clean | sum(revenue) |
| --- | --- |
| USA | 3840.00 |
| CANADA | 1891.50 |
| UK | 270.00 |

## Key Concepts Summary

| Concept | Rule / Distinction |
| --- | --- |
| Derived column | `quantity_clean * unit_price_clean` → INT × DECIMAL(12,2) = DECIMAL(23,2) — exact, no float drift |
| Report-layer filter | flag in the clean layer; `filter(col("is_future_order") == 0)` in the report — filter ≠ drop |
| SUM vs NULL | SUM skips NULL (unknown ≠ zero) — silently: totals look complete but omit unknowns |
| COUNT(*) vs COUNT(col) | all rows vs non-NULL rows — denominators differ when NULLs exist |
| all-NULL group | SUM → NULL, not 0 |
| COALESCE before SUM | only when the business says NULL means 0 |
| Import only what you call | `sum` import was unused and shadowed Python's built-in `sum()` |

## The whole drill in one chain (01 → 06)

`dirty_orders` (24 rows, all STRING) → **01** `orders_dedup` (window + `ingested_at` tiebreaker, 20 rows) → **02** `quantity_clean` (NULL/negative → 1 via when/otherwise) → **03** `country_clean` (upper + trim) → **04** `unit_price_clean` (strip `$`, cast DECIMAL(12,2)) → **05** `order_date_clean` + `is_future_order` (truth vs. judgment) → **06** `revenue` → `revenue_by_country` (USA 3840.00, CANADA 691.50, UK 270.00).

**Lessons from my attempts:**

* The decision to exclude the future order lived only in my head — the verified output showed CANADA 1891.50 until the `filter` was actually in the code. A decision not implemented is not a decision.
* `result` was a generic name — stage names (`orders_rev`, `revenue_by_country`) make the chain self-documenting.
* Importing `sum` from `pyspark.sql.functions` while calling the `.sum()` method was unused and shadowed the Python built-in session-wide.
