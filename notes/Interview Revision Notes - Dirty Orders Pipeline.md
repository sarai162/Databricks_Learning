# Data Cleaning — Interview Notes

## 1. Deduplication

* `dropDuplicates()` / `DISTINCT` — removes duplicate rows. Survivor is **arbitrary, non-deterministic** (reruns may keep different rows). Exact duplicates only.
* **Window dedup** — one row per key, with a rule:

```python
row_number().over(
    Window.partitionBy("order_id")
          .orderBy(order_date.desc_nulls_last(), ingested_at.desc())
)

.filter(col("rn") == 1)
```

* `partitionBy(key)` — one group per key.
* `orderBy(date desc, ingested_at desc)` — newest first; `ingested_at` = **tiebreaker** when dates tie.
* `rn == 1` — the survivor.

## 2. Null handling

* `dropna` — deletes rows. Data loss → business approval first.
* `fillna` — one constant for **all** NULLs. Only if one value is correct for every NULL.
* `when/otherwise` — conditional, value-dependent (e.g. "negative → 1"). Most flexible.
* **NULL = unknown. 0 = known zero. 1 = known one.** Replacing NULL with a made-up value fabricates data (revenue, inventory).
* `SUM` / `AVG` ignore NULLs automatically — keeping NULL is often the safest choice.

## 3. Standardization

* `upper(trim(...))` → **keys, joins, GROUP BY** (silver layer).
* `initcap(...)` → **display only**. Mangles abbreviations: `UK` → `Uk`.
* **Standardize BEFORE aggregating** — dirty keys (`usa` + `USA`) split one country's revenue into fragments. **Silently.**
* String functions fix **mechanical** variation only — casing, whitespace.
* Mapping/dimension table needed for **semantic** variation — `"U.S."`, `"United States"`; also many-to-one mappings, updates without code deploys, audit trail.
* Rule: **string functions for formatting, mapping tables for meaning.**

## 4. Money cleaning

* Strip symbol: `translate(col, "$", "")` (exact characters) or `regexp_replace(col, "[$,]", "")` (handles `$1,200.00`).
* **`decimal(p, s)`** — p = total digits, s = digits after the point.
  * `decimal(12,2)` = 10 digits before + 2 after → max 9,999,999,999.99. Exact sums.
* `double` — floating point; `SUM()` drifts fractions of a cent. **Never for money.**
* `$` symbol = **presentation layer** (BI tools format it). Never stored in the value.
* Multi-currency → separate `currency_code` column (ISO 4217: `USD`, `CAD`). `$` alone is ambiguous.
* NULL price stays **NULL** (unknown ≠ free).

## 5. Pipeline order

`dedup → nulls → standardize → cast types → dates → aggregate`

* Dedup first → no wasted cleaning of doomed rows; transforms can mask duplicate conflicts.
* Standardize before GROUP BY → dirty keys split revenue silently.
* Cast before math → `'$1200.00'` strings can't be multiplied.

## 6. Always

* Keep the raw column, add `*_clean` (`quantity_clean`, `country_clean`, `unit_price_clean`) — audit trail.
* Assign every result to a variable. `.display()` is **not** an assignment.
* Valid values pass through unchanged — fix only what's broken.
* One stage, one job.
* Silent wrong numbers are worse than loud errors.

## 7. Syntax traps

* Dot before `.over()`; `orderBy` chains on the **Window**, not on `col()`.
* Comparison goes **inside** `filter()`: `filter(col("rn") == 1)`.
* `col()` required for expressions (`.desc()`, `.desc_nulls_last()`, casts) — plain strings only for plain column names.
* No `import *` — import exactly what is used.

## 8. Quick Q&A

* **dropDuplicates vs window dedup?** Arbitrary survivor vs deterministic (rule-based) survivor.
* **Why dedup before cleaning?** Wasted work otherwise; cleaning can mask duplicate conflicts.
* **dropna vs fillna vs when?** Row deletion vs one constant for all NULLs vs conditional rules.
* **Why not fillna(0) for missing price?** 0 = known free; NULL = unknown. Different facts.
* **Why standardize before aggregation?** Dirty keys split groups silently.
* **Mapping table vs string function?** Semantic variation vs mechanical variation.
* **Why DECIMAL not double?** Exact sums; floating point drifts.
* **What is decimal(12,2)?** Twelve total digits, two after the point.
* **What does a future-dated order do to a monthly revenue report?** Creates a phantom future month in the date bucketing and counts revenue that may not be real — flag at cleaning time, filter in the report.
* **Where should the future-order decision live?** Clean layer flags; report layer filters (`is_future_order = 0`). Never silently drop upstream — filter ≠ drop.
* **Why does SUM ignore NULLs, and when is it dangerous?** NULL = unknown; skipping avoids guessing. Dangerous because it's silent — totals look complete but omit unknowns; an all-NULL group sums to NULL not 0; if NULL means 0 in the business, COALESCE first.
* **SUM(revenue)/COUNT(*) vs AVG(revenue)?** Different when NULLs exist — COUNT(*) counts all rows, AVG skips NULLs.

## 9. Date cleaning (drill round 1 — Q5)

* `col("order_date").cast("date")` — NULL-safe; NULL stays NULL, never crashes. Nothing else belongs in the date column.
* **Truth vs. judgment:** the clean column keeps `2050-01-01` as-is; the decision lives in a separate flag `is_future_order = when(col("order_date_clean") > current_date(), 1).otherwise(0)`.
* A NULL comparison falls through to `otherwise` → unknown dates get 0 ("not known to be future") — decide and defend what the flag means for unknowns.
* **Fabrication is worse than dropping:** overwriting the future date with `current_date()` is invisible (no audit trail) AND non-deterministic (changes every rerun). Dropping is at least visible in row counts.
* `|` between Columns = **bitwise OR**, not logical or → DATATYPE_MISMATCH. Use `when(...).otherwise(...)`.
* `current_date()` is a function call (parentheses); `cast` is a Column method (never imported).

## 10. Revenue & aggregation (drill round 1 — Q6)

* `revenue = quantity_clean * unit_price_clean` → INT × DECIMAL(12,2) = DECIMAL(23,2) — type math propagates, exact money.
* **Cleaning flags, reports decide:** ORD1010 stays in the table; the revenue report filters `is_future_order = 0`. The flag doesn't decide — it enables the decision. A data-quality report reads the same table WITHOUT the filter.
* Verified totals: with filter — USA **3840.00**, CANADA **691.50**, UK **270.00**; without — CANADA **1891.50** (the phantom 1200).
* Zero ≠ NULL: ORD1006 (qty 0) and ORD1012 (price 0) contribute real **0.00**; ORD1005/ORD1015 (unknown price) contribute **NULL** and drop out of SUM.

## 11. Tooling lessons (drill round 1)

* **Red lint lines that don't block execution** = the static type checker, not real errors. `call-non-callable` false positives came from `import *` (star imports) — explicit imports fixed them. Multi-line vs one-line formatting is NOT the cause; star-import cells were flagged, explicit-import cells were clean.
* How to tell them apart: hover the message. Type-inference claims (`not callable`, `has no attribute`) + code runs and output is correct → safe to ignore. Cell refuses to run → real error.
* **Module-level functions vs Column methods:** import the factories (`col`, `when`, `current_date`, `trim`, `upper`, `translate`, `lit`); the methods come free on the Column (`.cast`, `.isNull`, `.otherwise`, `.over`). Analogy: SQL `CAST(x AS DATE)` is an operator, never imported.
* Import only what you call — importing `sum` from pyspark.sql.functions while using the `.sum()` method was unused AND shadowed Python's built-in `sum()` session-wide.
* In a notebook, an import from an earlier cell keeps working via the shared session — but breaks the day cells run out of order. Import what each cell uses.
