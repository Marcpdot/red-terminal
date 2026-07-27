# VISION — red-terminal

## One sentence

**red-terminal** is a personal market operating system: continuous multi-engine
situational awareness across global markets, power, geopolitics, and regulation,
plus deep theory-backed analysis of scenarios as they emerge in real time — so
that high-stakes, calculated-risk decisions can be made with maximum evidence
and model support.

This is intentionally a vision most people would call impossible for a single
builder. It is delivered through **milestones** over an open horizon. Scope is
not reduced to make the vision comfortable; delivery is sequenced so the
operating system remains coherent as engines are added.

---

## Why it exists

Capital is grown under uncertainty. Most tools either:

- show charts and headlines without a world model, or
- run isolated models without live situational context, or
- pretend an oracle can decide.

red-terminal does neither. It aims to **see**, **structure**, **simulate**, and
**support decisions** — with explicit assumptions, provenance, and kill criteria.
The operator remains accountable. The system multiplies capacity.

Secondary purpose: build the product and systems skill to ship ambitious software
from first principles, owning domain logic and architecture rather than only
wrapping third-party tools.

---

## What success means

Success is not “the app predicts the market.”

Success is:

1. A living, queryable picture of relevant reality (market + non-market).
2. First-class scenarios that can be tracked as the world unfolds.
3. Named, versioned engines that implement real theory (fundamental, quant,
   geopolitical translation, risk, flow, …).
4. On-demand deep analysis packs grounded in those engines and in point-in-time
   evidence.
5. Decision artifacts that make large calculated risk *disciplined* (edge,
   invalidation, size logic, journal).
6. A learning loop that attributes outcomes to process and engines — not only to
   P&L noise.

If a feature does not strengthen awareness, modeling, scenario handling,
decision quality, or learning, it is outside the product.

---

## System metaphor

| Metaphor | What we take |
|----------|----------------|
| Bloomberg terminal | Density, single operational context, professional workflow |
| Intelligence / command OS | Sensor fusion, situational picture, scenario tracking, briefings |
| Quant research platform | Explicit models, simulation, risk, reproducibility |
| Air-traffic control | Radar over the field — not one flight plan in isolation |

red-terminal is an **operating system for market reality**, not a single-stock
calculator and not a social tip product.

---

## Architectural shape (target)

```text
SENSORS  →  EVIDENCE BUS  →  WORLD MODEL  →  SCENARIO REGISTRY
                                      ↓
                              ENGINE REGISTRY
                                      ↓
                         ANALYSIS / RISK / BRIEFINGS
                                      ↓
                         DECISION PROTOCOL → JOURNAL → LEARNING
```

Everything plugs into contracts. New markets, theories, and data sources extend
the system; they do not fork it.

Detailed engine maps, scenario objects, and interface contracts live in
`ARCHITECTURE.md` and `docs/`. This file states intent only.

---

## Capability pillars

### 1. Sense
Ingest and normalize reality: prices, corporate actions, filings, insiders and
other power-related disclosures, news, regulation, geopolitics and conflict,
macro, liquidity — each with source, time, and coverage gaps.

### 2. Model the world
Entity graph (instruments, issuers, people, institutions, states, commodities,
locations, rules). Time-aware. Situational radar over themes (energy, defense,
tech, resources, corridors, sanctions).

### 3. Track scenarios
Scenarios are first-class objects: triggers, evidence, status, linked entities.
They can be manual or system-suggested. They evolve in real time and can spawn
analysis.

### 4. Run theory engines
Named, versioned engines: fundamentals, quant dynamics, Monte Carlo and stress,
event studies, geopolitical exposure translation, flow/positioning heuristics,
portfolio risk, and more as theory is implemented. Engines declare inputs,
outputs, and known failure modes.

### 5. Detect and escalate
Breaks, anomalies, clusters, and shocks become opportunities to investigate —
not silent trade commands.

### 6. Decide under protocol
High capital at risk requires complete artifacts: thesis, edge versus consensus,
invalidation, size reasoning, kill criteria. The system enforces structure; the
operator decides.

### 7. Execute (adapter)
Execution is a plugin surface. Manual workflow first; broker connectivity later
without rewriting the OS.

### 8. Learn
Decision journal, engine attribution, model promotion and retirement, review
rhythms. The edge compounds in the *operator + system*, not only in a backtest
chart.

### 9. Platform core
Event bus, identity, point-in-time storage, job scheduling, agent labor for
fetch/summarize/wire, audit log, local-first security, terminal UI over time.

---

## Principles

1. **World model first** — a ticker view is a projection of the graph, not the system.
2. **Scenarios are first-class** — equal to instruments in importance.
3. **Named engines** — theory is implemented as versioned engines with explicit
   break surfaces, not as one opaque “AI brain.”
4. **Point-in-time or it did not happen** — research and learning forbid silent
   look-ahead.
5. **Provenance everywhere** — every fact carries source and time; gaps are visible.
6. **High risk requires high artifact quality** — otherwise the decision protocol
   blocks.
7. **AI is labor, not authority** — agents fetch, draft, and connect; they do not
   own conclusions.
8. **Extend by plugin** — sensors, engines, and execution adapters register
   against stable contracts.
9. **Build for an open horizon** — milestones add power; the vision is not rewritten
   downward to match the current milestone.
10. **Own the domain** — generic infrastructure may be borrowed; world model,
    engines, and decision protocol are product.

---

## Explicit non-goals

- Social copy-trading or tip feeds
- Marketing language that implies guaranteed returns or oracle prediction
- A full commercial Bloomberg clone as a near-term identity
- Silent autonomous trading
- Feature work that only *looks* institutional without serving a pillar above

---

## Relationship to prior work

Earlier single-stock simulation and fundamentals work may inform **individual
engines** later. It is not the foundation of red-terminal. This repository starts
from operating-system contracts and grows outward.

---

## Delivery model: milestones

Work is organized in **milestones**, not deadlines and not calendar sprints.

A milestone is a **capability gate**: something concrete becomes true about the
system (for example: engine registry runs one real engine on stored evidence).
Each milestone has explicit **exit criteria**. Work is not “done” because time
passed; it is done when the criteria hold under test or demonstration.

- Milestones do not expire the vision; they fill it.
- Implementation plans may be split by subsystem (sensors, bus, scenarios,
  engines, UI, decision protocol) and advanced on parallel tracks when contracts
  hold.
- No milestone is required to “finish the product.” The product is the
  accumulating OS.
- Between milestones, iteration is expected: build, test, learn, simplify —
  challenge requirements, delete needless parts, then accelerate.

Milestone definitions live in `docs/roadmap-milestones.md` and change as learning
demands. This vision does not.

---

## Operator stance

red-terminal assumes an operator willing to:

- take **large calculated risk** when edge and downside are explicit,
- reject size when artifacts are incomplete,
- treat geopolitics, regulation, and power flows as part of the market picture,
- keep the universe open (where opportunity lives), and
- improve the system as a multi-year craft object.

---

## North-star test

Before accepting major work, ask:

> Does this improve how we **sense**, **structure**, **scenario-track**,
> **model**, **decide**, or **learn** — in a way that compounds the operator’s
> ability to deploy capital under uncertainty?

If no, it does not belong in red-terminal.

---

*This document is the product constitution. Architecture and contracts implement
it. Milestones fill it. They do not replace it.*
