# Dirty Orders Pipeline — Summary (Notebooks 01–06)

One interview drill, six notebooks: a 24-row all-STRING retail-orders table cleaned stage by stage into a revenue report. Each notebook picks up where the previous one ends.

| # | Notebook | The one key move |
| --- | --- | --- |
| 01 | Deduplication | `row_number()` window + `ingested_at` tiebreaker — deterministic survivor, not `dropDuplicates` random pick |
| 02 | Null handling | `when/otherwise` — NULL/negative quantities → 1; NULL stays unknown, never fabricated as 0 |
| 03 | Standardization | `upper(trim(country))` before GROUP BY — dirty keys split revenue silently |
| 04 | Price cleaning | strip `$`, cast `DECIMAL(12,2)` — exact money, never double |
| 05 | Date cleaning | cast to DATE + `is_future_order` flag — truth stays, judgment is flagged, never fabricated |
| 06 | Revenue | `quantity_clean * unit_price_clean` → groupBy country, filter on the flag — cleaning flags, reports decide |

**Final verified numbers:** USA **3840.00** · CANADA **691.50** · UK **270.00** (future-dated ORD1010 excluded; without the filter CANADA = 1891.50).

**Five rules that decided every stage:**

1. Dedup first, cast before math, standardize before aggregating.
2. Keep raw columns, add `*_clean` — audit trail.
3. NULL = unknown, 0 = known zero — never swap them.
4. The clean layer keeps truth and flags judgment; reports decide.
5. Assign every stage — `.display()` is not an assignment.

Full notes: `notes/Interview Revision Notes - Dirty Orders Pipeline.md`.
