# SCD Type 1 — Overwrite (Revision Card)

**One line:** when an attribute changes, **overwrite the old value in place**. One row per customer, always current, **no history**.

* Answers: *"What is the value NOW?"* · Loses: everything before
* Use for: corrections, attributes where only the latest value matters

## Context (so future-me remembers)

* **Dataset:** `customers` — `cust_id` (business key), `customer_name`, `city`, `email`, `loyalty_tier` — all STRING, 6 customers (C001–C006). **The same dataset runs through all three SCD cards — one story, three endings.**
* **Table:** `workspace.default.dim_customers`
* **The story:** the next extract arrived — Priya moved Pune → Mumbai, Arjun's email changed, Vikram SILVER → GOLD, C009 brand-new. One MERGE later: 7 rows, all latest values — and **Priya's Pune is gone forever**. That's Type 1.
* **Numbers that prove it:** after merge 7 rows · C002 Mumbai · C005 GOLD · C009 in · re-run shows **0 updated** (idempotent)
* **Next card:** the **SCD Type 2** card applies the *same extract* to the *same customers* — same move, opposite outcome: Pune **remembered**.

## The MERGE pattern (the core skill)

```sql
MERGE INTO workspace.default.dim_customers t
USING customers_v2 s
ON t.cust_id = s.cust_id
WHEN MATCHED AND (NOT (t.city <=> s.city) OR NOT (t.loyalty_tier <=> s.loyalty_tier))
THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *
```

## Golden rules

* `ON` = the **business key** (cust_id), never the name
* Update only what **changed** — `<=>` is the null-safe equals; "differs" = `NOT (t.col <=> s.col)`
* Cover **every** tracked attribute in the condition — miss one and its changes vanish silently
* **Parenthesize** compound conditions — `AND` binds tighter than `OR`, a stray `OR` escapes the `WHEN MATCHED` guard
* MERGE is **idempotent** — re-run after a failure, same table; zero work when nothing differs
* `display()` the **metrics row** (`num_updated_rows` …) — it catches bugs the table cannot show

## My mistakes (so I don't repeat them)

* `!=` on `department` only → the **city change was silently dropped** (E104 stayed Chennai) — a decision not verified is not done
* Dropped the `NOT` → "same OR same" is true for everyone → updated **all** rows — the metrics row (7 updated, expected 2) caught it
* Unparenthesized `OR` → the city check escaped the MATCHED clause — worked only by NULL luck

## Interview one-liners

* **Why update only changed rows?** Rewriting millions of unchanged rows daily bloats the write and the Delta log for nothing; the condition makes the MERGE idempotent — zero work when nothing differs.
* **SCD1 vs SCD2?** Type 1 keeps current truth only; Type 2 keeps every version (3 extra columns, table grows).
* **What if a customer disappears from the extract?** `WHEN NOT MATCHED BY SOURCE` — but only safe with a full extract; on a changed-rows-only feed, missing ≠ deleted.
* **Delta safety net?** The table forgets, but `DESCRIBE HISTORY` / time travel can still see pre-merge versions.
