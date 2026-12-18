# SCD Type 3 — One Step of History (Revision Card)

**One line:** keep the previous value of ONE tracked attribute in a column on the single row — current truth + one step back, table never grows.

**The previous-value row:** `key + attributes + previous_<tracked>` — `previous_city` = the value `city` replaced (NULL = never moved).

Read the row as a sentence: *"C002 lives in Mumbai NOW, and lived in Pune before that."* — and nothing older.

## Context (so future-me remembers)

* **Dataset:** the **same `customers`** dataset and the **same v2 extract** as the Type 1 and Type 2 cards — third table over the same story, third memory model
* **Table:** `workspace.default.dim_customers_scd3` = the same 5 source columns + `previous_city` — **no `start_date`/`end_date`/`is_current`**: one row per customer, so there is nothing to version
* **Timeline:** v1 arrived **2026-12-13** (6 customers) · v2 **2026-12-14** (Priya Pune → Mumbai, Arjun's email, Vikram's tier, C009 new) · v3 **2026-12-15** (Priya Mumbai → Pune — the **second move**)
* **Verified numbers to remember:** v2 MERGE **3 updated / 1 inserted** → table **7 rows** (never more) · v3 MERGE **1 updated / 0 inserted** → Priya `city` = Pune, `previous_city` = **Mumbai** — the original 2026-12-13 Pune is **unrecoverable** · both MERGEs re-ran → **all zeros** (changed-only, null-safe conditions) · employees practice: same pattern verified **[3,2,0,1]** then **[2,2,0,0]**, re-run zeros
* **The payoff:** *"Where did Priya live before Pune?"* → **Mumbai**. *"And before that?"* → gone. Depth = 1 is the whole trade-off.

## The single-MERGE apply (the heart)

```sql
MERGE INTO workspace.default.dim_customers_scd3 t
USING customers_v2 s
ON t.cust_id = s.cust_id
-- clause 1: TRACKED attribute changed → shuffle old value into the previous column
WHEN MATCHED AND NOT (t.city <=> s.city)
THEN UPDATE SET t.previous_city = t.city, t.city = s.city,
                t.customer_name = s.customer_name, t.email = s.email, t.loyalty_tier = s.loyalty_tier
-- clause 2: untracked attributes changed → plain Type-1 update in place
WHEN MATCHED AND (NOT (t.customer_name <=> s.customer_name)
                  OR NOT (t.email <=> s.email)
                  OR NOT (t.loyalty_tier <=> s.loyalty_tier))
THEN UPDATE SET t.customer_name = s.customer_name, t.email = s.email, t.loyalty_tier = s.loyalty_tier
-- clause 3: brand-new key → insert with previous_city NULL (never moved)
WHEN NOT MATCHED
THEN INSERT (cust_id, customer_name, city, email, loyalty_tier, previous_city)
     VALUES (s.cust_id, s.customer_name, s.city, s.email, s.loyalty_tier, NULL);
```

**Why ONE MERGE suffices (THE interview answer):** a change never creates a new row — it **updates the matched row in place**. Type 2 needed two statements because MERGE's INSERT fires only on unmatched keys and the new version of a matched key had to come from somewhere. Here there is no new row, so nothing is structurally forced.

**The shuffle, and why it's safe:** `previous_city = t.city, city = s.city` — MERGE's `UPDATE SET` reads the **pre-merge target row** on the right-hand side. Both `t.city` references mean "old city" — no temp variable, no ordering worry (unlike sequential Python assignment).

**Clause order:** first matching `WHEN MATCHED` wins → tracked clause before the generic clause; unchanged rows match nothing → untouched → re-runs give zeros.

## Golden rules

* **Track ONE attribute** (at most two) — the one the reports interrogate; `previous_` columns for everything means you actually wanted Type 2
* NULL = never moved — it's a **contract**; filling it when an *untracked* attribute changed records a move that never happened and breaks every `IS NOT NULL` report
* Non-tracked attributes are Type 1 — updated in place, old values gone (that's accepted, by design)
* One row per key **forever** — the table never grows on a change; `cust_id` stays unique (unlike Type 2); no consumer filters needed
* Changed-only, null-safe conditions (`NOT (t.x <=> s.x)`, parenthesized) or idempotency dies
* The second move **overwrites** — depth = 1, the older value is gone forever; that's the trade-off you signed up for, not a bug

## My mistakes (so I don't repeat them)

* Skipped the **prediction-as-comment** before the second-move run — the point was proving the overwrite was understood BEFORE seeing the output
* First pass left the **idempotency re-run** unproven — changed-only conditions only earn trust when the re-run shows zeros
* Answered half a spoken question — *"what if the MERGE had filled E104's previous_department with 'HR'?"* → the table would lie: a move that never happened, and E104 wrongly counted in every who-changed-departments report
* All of Type 1's rules still apply (made those mistakes first, in scd_1)

## Interview one-liners

* **Why SCD3?** Reports need current + previous **side by side in one row** ("region at start of the year"), the row count must stay flat, and only one attribute's history matters.
* **SCD3 vs SCD1?** Type 1 for every attribute **plus** one previous-value column for the tracked one. Everything except that column is overwritten in place.
* **The limitation?** Depth = 1 — the second move overwrites, nothing older is recoverable. Need two moves back or durations → Type 2.
* **Why one MERGE?** A change updates the matched row in place — no new row for a matched key, so MERGE's insert-only-on-unmatched-keys limitation never bites.
* **"Give me 3-year department history on a Type 3 dim"?** It can't — tell them the dim can't answer it. Switching to Type 2 fixes **tomorrow's** history; the moves Type 3 already dropped need source extracts to replay.
* **In production?** Same honest note as Type 2: Auto CDC (`APPLY CHANGES`) handles Type 1/2 in pipelines; hand-building all three is why you understand what the tool does.
