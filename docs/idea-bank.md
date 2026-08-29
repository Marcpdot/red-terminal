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

### 2026-08-29 — Game-engine workspace as realtime 3D frontend
**Status:** raw
**Pillars:** platform, sense, world-model, scenario

The operator workspace still needs a surface that can show a living world picture
in real time — not only 2D panels. Spatial layout, sensor coupling, and high-density
state visualization are hard to do well in a conventional desktop UI, while the
backend already (or will) expose live evidence and world-model state.

Use a game engine as a **pure frontend**: Godot, Unreal Engine, or Unity renders
advanced realtime 3D, spatial computing, and sensor-linked views. red-terminal
stays the backend (evidence bus, world model, scenarios, engines, decision
protocol). The engine consumes live streams; it does not own domain logic.
Candidate visual language: particle systems (VFX) for flow/shock/uncertainty,
smart shaders for provenance/confidence/regime, procedural animation for scenario
and entity state changes.

**Open questions:**

- Which engine actually fits a local-first, contract-driven OS (license, embedding,
  headless/export, IPC to a non-game backend)?
- What is the thinnest vertical proof: one live stream → one 3D projection, vs.
  a full spatial workstation?
- How does spatial UI stay a *projection* of the world model rather than a second
  source of truth?
- Sensor coupling: which sensors are first-class (market tape, news, geo, local
  hardware) and what latency budget is real?
- Risk that VFX/shaders become ornamental density that fails the VISION north-star
  test (sense/structure/scenario/decide/learn).
- Operator workflow: keyboard/decision artifacts vs. spatial interaction; can both
  exist without splitting the terminal?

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
