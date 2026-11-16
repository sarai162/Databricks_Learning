# 05 Date Cleaning Practice — cast to DATE + future-date flag

Rendered snapshot of `05 Date Cleaning Practice - cast to date + future-date flag.ipynb` **with cell outputs included** (generated 2026-11-16). The `.ipynb` notebook is the source of truth — regenerate this file after updates. Values in backticks show padded whitespace; NULLs are written as NULL.

Part 5 of the interview drill on the dirty retail-orders dataset. Picks up exactly where **04 Price Cleaning Practice** left off: `orders_std` — 20 rows with `quantity_clean` (INT), `country_clean` and `unit_price_clean` (DECIMAL(12,2)) added. The remaining dirt: `order_date` is a STRING, one row is future-dated (`ORD1010`: `2050-01-01`), one row has no date at all (`ORD1015`).

**The question:** add a NEW column `order_date_clean` of real DATE type (raw string stays untouched), let NULL dates stay NULL without crashing, and record the future-date decision in a NEW flag column `is_future_order` — never silently change or drop the row.

## Dataset — `orders_std` (output of Notebook 04, 20 rows)

```python
from pyspark.sql.functions import col

orders_std = spark.createDataFrame(
    orders_std_rows,
    "order_id STRING, customer_name STRING, country STRING, product STRING, quantity STRING, unit_price STRING, order_date STRING, ingested_at STRING, quantity_clean INT, country_clean STRING, unit_price_clean STRING",
).withColumn("unit_price_clean", col("unit_price_clean").cast("decimal(12,2)"))

display(orders_std)
```

(`createDataFrame` rejects Python floats for a DECIMAL column — the price is created as STRING and cast right after, the same move the real pipeline used in Notebook 04.)

**Output — 20 rows:**

| order_id | customer_name | country | product | quantity | unit_price | order_date | ingested_at | quantity_clean | country_clean | unit_price_clean |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ORD1001 | John Smith | USA | Laptop | 2 | $1200.00 | 2024-05-13 | 2024-06-02 08:15:00 | 2 | USA | 1200.00 |
| ORD1002 | ` jane doe ` | ` canada` | Mouse | 5 | $25.50 | 2024-05-14 | 2024-06-02 08:15:00 | 5 | CANADA | 25.50 |
| ORD1003 | NULL | USA | Keyboard | 1 | $45.00 | 2024-05-15 | 2024-06-02 08:15:00 | 1 | USA | 45.00 |
| ORD1004 | Alice Johnson | UK | Monitor | -5 | $180.00 | 2024-05-16 | 2024-06-02 08:15:00 | 1 | UK | 180.00 |
| ORD1005 | bob brown | usa | Laptop | 3 | NULL | 2024-05-17 | 2024-06-02 08:15:00 | 3 | USA | NULL |
| ORD1006 | Charlie Davis | Canada | Headphones | 0 | $60.00 | 2024-05-18 | 2024-06-02 08:15:00 | 0 | CANADA | 60.00 |
| ORD1007 | NULL | USA | Mouse | 9 | $25.50 | 2024-05-22 | 2024-06-03 10:05:00 | 9 | USA | 25.50 |
| ORD1008 | David Lee | ` USA ` | Keyboard | 1 | $45.00 | 2024-05-20 | 2024-06-02 08:15:00 | 1 | USA | 45.00 |
| ORD1009 | Eve Wilson | usa | Monitor | 2 | $180.00 | 2024-06-10 | 2024-06-03 09:40:00 | 2 | USA | 180.00 |
| ORD1010 | Frank Miller | Canada | Laptop | 1 | $1200.00 | 2050-01-01 | 2024-06-02 08:15:00 | 1 | CANADA | 1200.00 |
| ORD1011 | ` grace taylor ` | USA | Mouse | NULL | $25.50 | 2024-05-23 | 2024-06-02 08:15:00 | 1 | USA | 25.50 |
| ORD1012 | Henry Adams | UK | Headphones | 2 | $0.00 | 2024-05-24 | 2024-06-02 08:15:00 | 2 | UK | 0.00 |
| ORD1013 | Ivy Clark | CANADA | Monitor | 2 | $180.00 | 2024-05-25 | 2024-06-02 08:15:00 | 2 | CANADA | 180.00 |
| ORD1014 | NULL | usa | Keyboard | 3 | $45.00 | 2024-05-26 | 2024-06-02 08:15:00 | 3 | USA | 45.00 |
| ORD1015 | Jack White | USA | Laptop | NULL | NULL | NULL | 2024-06-02 08:15:00 | 1 | USA | NULL |
| ORD1016 | Karen Hall | ` Canada` | Mouse | 5 | $25.50 | 2024-05-28 | 2024-06-02 08:15:00 | 5 | CANADA | 25.50 |
| ORD1017 | Leo King | usa | Monitor | -2 | $180.00 | 2024-05-29 | 2024-06-02 08:15:00 | 1 | USA | 180.00 |
| ORD1018 | Mona Scott | USA | Headphones | 7 | $60.00 | 2024-05-30 | 2024-06-03 11:20:00 | 7 | USA | 60.00 |
| ORD1019 | Nick Green | UK | Keyboard | ` 2 ` | $45.00 | 2024-05-31 | 2024-06-02 08:15:00 | 2 | UK | 45.00 |
| ORD1020 | Olivia Baker | Canada | Mouse | 3 | $25.50 | 2024-06-01 | 2024-06-02 08:15:00 | 3 | CANADA | 25.50 |

## 1. Cleaning `order_date` — notes

* `col("order_date").cast("date")` — the whole cast job. NULL stays NULL, no crash, no special handling inside the date column.
* **Truth vs. judgment:** the clean column keeps the truth (`2050-01-01` stays `2050-01-01`); the decision lives in a separate flag column. One column, one job.
* **Fabricating is worse than dropping:** replacing the future date with `current_date()` is invisible (no audit trail) AND non-deterministic (changes on every rerun). Dropping is at least visible in the row count.
* `is_future_order` = `when(col("order_date_clean") > current_date(), 1).otherwise(0)` — a NULL comparison falls through to `otherwise`, so the no-date row gets 0 = "not known to be future".
* `|` between Columns is **bitwise OR** — the logical "or" is `when(...).otherwise(...)`.
* `current_date()` is a function call (parentheses); `cast` is a Column method — never imported.

## Solution — `order_date_clean` + `is_future_order`

```python
from pyspark.sql.functions import col,when,current_date

orders_dated = orders_std.withColumn("order_date_clean", col("order_date").cast("date")).withColumn("is_future_order", when(col("order_date_clean") > current_date(), 1).otherwise(0))
orders_dated.display()
```

**Output — 20 rows (`orders_dated`, 13 fields); the new columns for all rows:**

| order_id | order_date | order_date_clean | is_future_order |
| --- | --- | --- | --- |
| ORD1001 | 2024-05-13 | 2024-05-13 | 0 |
| ORD1002 | 2024-05-14 | 2024-05-14 | 0 |
| ORD1003 | 2024-05-15 | 2024-05-15 | 0 |
| ORD1004 | 2024-05-16 | 2024-05-16 | 0 |
| ORD1005 | 2024-05-17 | 2024-05-17 | 0 |
| ORD1006 | 2024-05-18 | 2024-05-18 | 0 |
| ORD1007 | 2024-05-22 | 2024-05-22 | 0 |
| ORD1008 | 2024-05-20 | 2024-05-20 | 0 |
| ORD1009 | 2024-06-10 | 2024-06-10 | 0 |
| ORD1010 | 2050-01-01 | 2050-01-01 | 1 |
| ORD1011 | 2024-05-23 | 2024-05-23 | 0 |
| ORD1012 | 2024-05-24 | 2024-05-24 | 0 |
| ORD1013 | 2024-05-25 | 2024-05-25 | 0 |
| ORD1014 | 2024-05-26 | 2024-05-26 | 0 |
| ORD1015 | NULL | NULL | 0 |
| ORD1016 | 2024-05-28 | 2024-05-28 | 0 |
| ORD1017 | 2024-05-29 | 2024-05-29 | 0 |
| ORD1018 | 2024-05-30 | 2024-05-30 | 0 |
| ORD1019 | 2024-05-31 | 2024-05-31 | 0 |
| ORD1020 | 2024-06-01 | 2024-06-01 | 0 |

All other columns pass through unchanged from `orders_std` (see the dataset table above).

## Verification — type, future row, null row

```python
from pyspark.sql.functions import col

orders_dated.select("order_id", "order_date", "order_date_clean", "is_future_order") \
    .filter(col("order_id").isin("ORD1001", "ORD1010", "ORD1015")) \
    .display()

orders_dated.printSchema()
```

**Output — 3 test rows:**

| order_id | order_date | order_date_clean | is_future_order |
| --- | --- | --- | --- |
| ORD1001 | 2024-05-13 | 2024-05-13 | 0 |
| ORD1010 | 2050-01-01 | 2050-01-01 | 1 |
| ORD1015 | NULL | NULL | 0 |

**Output — printSchema (DATE type confirmed):**

```text
root
 |-- order_id: string (nullable = true)
 |-- customer_name: string (nullable = true)
 |-- country: string (nullable = true)
 |-- product: string (nullable = true)
 |-- quantity: string (nullable = true)
 |-- unit_price: string (nullable = true)
 |-- order_date: string (nullable = true)
 |-- ingested_at: string (nullable = true)
 |-- quantity_clean: integer (nullable = true)
 |-- country_clean: string (nullable = true)
 |-- unit_price_clean: decimal(12,2) (nullable = true)
 |-- order_date_clean: date (nullable = true)
 |-- is_future_order: integer (nullable = false)
```

## Key Concepts Summary

| Concept | Rule / Distinction |
| --- | --- |
| STRING → DATE | plain `.cast("date")` — NULL-safe, no crash, nothing else in the column |
| Truth vs. judgment | clean column keeps the real value (2050 stays 2050); the decision lives in a separate flag column |
| Fabrication vs. dropping | overwriting with a "nicer" value is silent + non-deterministic — worse than dropping, which is at least visible |
| `current_date()` | a function call (parentheses); non-deterministic by design — never store it into data |
| `when(...).otherwise(...)` | the conditional "or" — NULL comparisons fall through to `otherwise` |
| `|` on Columns | bitwise OR, not logical — `DATATYPE_MISMATCH` when the types differ |
| `cast` | Column method — never imported; `col`/`when`/`current_date` are the imports |
| Assign the result | `.display()` is not an assignment — unassigned stages are lost work |

**Lessons from my attempts:**

* Using `|` as a logical "or" between two Columns → `DATATYPE_MISMATCH` (bitwise OR on a DATE vs INT).
* Overwriting the 2050 date with `current_date()` fabricated data — invisible + non-deterministic. The flag column was the correct home for the decision.
* Ending the cell in `.display()` without assigning lost the result — third stage in a row that mistake cost points on.
