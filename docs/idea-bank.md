# Idea bank

Capture only. Promotion into milestones or architecture requires an explicit
decision (see `docs/decisions.md` when that file exists).

Ideas here are **not commitments**. They do not override `VISION.md`.
Silent autonomous trading remains a VISION non-goal unless the constitution is
changed on purpose.

## How to add an entry

Use this template:

```markdown
### YYYY-MM-DD — Short title
**Status:** raw | interesting | needs-decision | deferred | rejected
**Pillars:** sense | world-model | scenario | engines | detect | decide | execute | learn | platform

Context / problem in one short paragraph.

Sketch of the idea.

**Open questions:** …
```

Newest entries at the top of ## Entries.

---

## Entries

### 2026-07-27 — Paper-portfolio tracker against system scenarios
**Status:** raw
**Pillars:** learn, decide, scenario, execute (adapter)

When scenario and analysis output is usable enough to act on, run a **shadow
book**: simulated capital that follows the system’s scenario horizon, thesis,
and sizing sketch — without real brokerage orders.

**Why**

1. Measure whether process + engines actually improve outcomes over time.
2. Build a structured dataset (point-in-time inputs, thesis, rules, outcome).
3. Use that data later to improve engines, playbooks, and — only if explicitly
   decided — learned policies. Human-in-the-loop and decision protocol stay in
   front of any automation.

**Sketch**

- Open a paper position when an opportunity/scenario package is “accepted” under
  the decision protocol (even if size is notional).
- Track P&L, drawdown, and thesis validity over the stated horizon.
- Close or mark invalid when kill criteria fire or horizon ends.
- Export runs as training/evaluation records with provenance (data versions,
  engine versions, scenario id).

**Not implied by this idea**

- Live autonomous trading.
- Skipping decision artifacts because a model “says so.”

**Open questions**

- What exact artifact counts as “system recommended X”?
- Fill and slippage model for paper fills.
- Alignment of horizon between scenario object and tracker.
- Point-in-time feature freeze for any future learning pipeline.
- Promotion path: paper metrics → engine/rule changes vs. any policy model.
