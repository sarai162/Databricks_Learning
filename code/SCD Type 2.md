# SCD Type 2 — Version History (Revision Card)

**One line:** when an attribute changes, **close** the old row and **insert** a new version — history kept forever, table grows.

**The version row:** `key + attributes + start_date + end_date (NULL = still true) + is_current`

Read every row as a sentence: *"C002 with {Pune, priya@…, GOLD} was true from 2026-12-13 until 2026-12-14."*

## Context (so future-me remembers)

* **Dataset:** the **same `customers`** dataset and the **same v2 extract** as the SCD Type 1 card — same story, but this table REMEMBERS
* **Table:** `workspace.default.dim_customers_scd2` = the same 5 source columns + `start_date` + `end_date` (NULL = still true) + `is_current`
* **Timeline:** v1 extract arrived **2026-12-13** (6 customers) · v2 arrived **2026-12-14** (Priya Pune → Mumbai, Arjun's email, Vikram's tier, C009 new) — fixed dates = extract arrival, never `current_date()`
* **Verified numbers to remember:** MERGE closed **3** · INSERT opened **4** (3 new versions + C009) → table **10 rows / 7 current / 3 closed** · snapshot on 12-13 = **6 rows, Priya appears as Pune** (the row Type 1 erased)
* **The payoff:** *"What city was Priya in on Dec 13?"* → **Pune**. The Type 1 card's table can never answer that.

## The two-statement apply

```sql
-- 1) MERGE — close the changed CURRENT rows (attributes untouched, history kept)
MERGE INTO workspace.default.dim_customers_scd2 t
USING customers_v2 s
ON t.cust_id = s.cust_id
WHEN MATCHED AND t.is_current = 1
  AND (NOT (t.city <=> s.city) OR NOT (t.loyalty_tier <=> s.loyalty_tier))
THEN UPDATE SET t.end_date = DATE '2026-12-14', t.is_current = 0;

-- 2) INSERT — open the new versions (changed customers + brand-new keys) — runs AFTER the MERGE
INSERT INTO workspace.default.dim_customers_scd2
SELECT s.cust_id, s.customer_name, s.city, s.email, s.loyalty_tier,
       DATE '2026-12-14', CAST(NULL AS DATE), 1
FROM customers_v2 s
WHERE NOT EXISTS (
    SELECT 1 FROM workspace.default.dim_customers_scd2 d
    WHERE d.cust_id = s.cust_id AND d.is_current = 1
);
```

**Why one MERGE can't do it (THE interview answer):** MERGE's INSERT clause fires only `WHEN NOT MATCHED` — and a changed customer's key IS matched. The new version of a matched key can never come from a single MERGE. Two statements are structurally forced.

**Why the INSERT runs second:** its test is *"no open row exists for this key."* The MERGE's close creates that gap — run the INSERT first and changed customers get skipped, their new values lost forever.

## Point-in-time (what Type 2 is FOR)

```sql
-- Who was current on date D?
SELECT * FROM workspace.default.dim_customers_scd2
WHERE start_date <= DATE '2026-12-13'
  AND (end_date > DATE '2026-12-13' OR end_date IS NULL);
```

Reads as: *already started by D, and not finished yet (or still open).* Exactly one row per key per date — because old-end = new-start (no gap, no overlap).

## Golden rules

* Old version's `end_date` = new version's `start_date` — the extract's **arrival date**, never `current_date()` (reruns must be deterministic / idempotent)
* `is_current = 1` guard in the MERGE, and inside `NOT EXISTS` — only **open** rows block or get closed
* The two rows are not duplicates — they are **versions**: uniqueness = key **at a point in time**
* `cust_id` is no longer unique → fact tables join on surrogate key or key + point-in-time
* Every consumer must filter (`is_current = 1` or point-in-time) — forget it and you double-count

## My mistakes (so I don't repeat them)

* Snapshot query `start_date >= D` → returned 9 rows instead of 6. The arrow: `<=` = *"already started by D"* — `>=` includes versions that didn't exist yet
* All of Type 1's rules still apply (I made all of those mistakes first, in scd_1)

## Interview one-liners

* **Why SCD2?** The business asks *"what was it then?"* — Type 1 erases that answer forever.
* **Costs / trade-offs?** Table grows per change; consumers must filter; joins need version logic or surrogate keys. Version only slowly-changing, analytically-important attributes — the "slowly" in the name is the design constraint.
* **How would you check correctness?** Data-quality checks: exactly one `is_current = 1` per key, no overlapping windows.
* **In production?** Auto CDC (`APPLY CHANGES`) in a Lakeflow pipeline does both statements for you — knowing that is why you hand-build it once.
