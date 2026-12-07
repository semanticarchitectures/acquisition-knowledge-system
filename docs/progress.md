# Progress against the baseline

- Baseline: [integrated plan](integrated-plan.md), commit `38ff131` (tag `plan-baseline-2026-10-26` to be added from your machine)
- Capacity: Kevin at half time, directing AI coding agents. Working rule (2026-11-08): at most about
  three unmerged results waiting for review, and a standing weekly review session
- Updated: 2026-12-07

The baseline dates never change. **Forecast** is the current best estimate; **status** is one of
On track, At risk, Late, Done. Each weekly update adds a log entry and revises the tables.

## Demonstration milestones

| ID | Milestone | Baseline | Forecast | Status | Note |
| --- | --- | --- | --- | --- | --- |
| D0 | Foundations aligned | 2026-11-30 | 2026-11-30 | Done | Closed 2026-11-24. Architecture settled: ADRs 0001–0013 Accepted at closure, plus AKS ADR 0015 (citation form, 2026-12-03) and AKS ADR 0016 (component-owned IRIs, 2026-12-05) since; spec/ADR conventions unified (PR #3); simulation-interface and security-labeled-traffic specs written. Foundry (ADR 0014, Proposed) moved out of D0 to the D2/D3 backlog (2026-11-24); AOC-DFO restart is a D1 item |
| D1 | The AI-built enterprise, running | 2027-03-31 | 2027-04-30 | At risk | AOC-DFO Phases 1–5 built and merged 2026-11-24 to 2026-12-06 (36 of 64 tasks); three review gates wait. Aircrew-LangChain Phase 2, the ENSIM realism audit and the ENCAP Phase 2 gate not begun (no commits since 2026-11-11): **now the near-term risk** |
| D2 | At scale, over a realistic network | 2027-08-31 | 2027-12-15 | At risk | Simulation interface **decided (ADR 0012) and specced** — HLA transport + C2SIM-shaped JSON envelope; `simulation-interface` spec Draft. Python port **deferred** (GMNS A3 / ADR 0011): MATLAB authoritative; risk shifts to native MATLAB UCI/C2SIM and the component adapters |
| D3 | AI in the enterprise | 2027-12-15 | 2028-03-31 | At risk | Follows D2 |
| D4 | Plan to AOC over a degraded network | 2028-05-31 | 2028-08-31 | At risk | Follows D3 |
| D5 | Closed loop | 2028-10-31 | 2029-01-31 | At risk | Follows D4 |

Forecasts past D1 reflect the three-stream rule at half time, which the baseline dates predate.

## D0 checklist

- [x] ADR 0009 accepted (2026-10-26); umbrella specs revised to match
- [x] ADRs 0002, 0003, 0004 (option C), 0008 (option A) accepted 2026-11-11
- [x] Umbrella-link PRs merged (2026-11-11): [ENSIM #1](https://github.com/semanticarchitectures/ensim/pull/1),
      [ENCAP #1](https://github.com/semanticarchitectures/encap/pull/1),
      [Aircrew-LangChain #1](https://github.com/semanticarchitectures/aircrew-langchain/pull/1),
      [GMNS #5](https://github.com/semanticarchitectures/GlobalMobileNetworkSim/pull/5),
      [Turnpoint #1](https://github.com/semanticarchitectures/turnpoint/pull/1) (AOC-DFO already linked)
- [x] Turnpoint goal revised (merged 2026-11-11): decision 0018 in [Turnpoint #1](https://github.com/semanticarchitectures/turnpoint/pull/1)
- [x] GMNS Python port spec and ontology files committed (merged 2026-11-11): on branch `specs/python-port` ([GMNS #6](https://github.com/semanticarchitectures/GlobalMobileNetworkSim/pull/6)); shared CCO pin in [GMNS #7](https://github.com/semanticarchitectures/GlobalMobileNetworkSim/pull/7); merge pending
- [x] Decision traces written to files until the KB exists: confirmed (2026-11-06); `decision-traces`
      requirements approved 2026-11-06, design approved 2026-11-07, tasks proposed (approval needed
      before Aircrew-LangChain Phase 2)
- [x] ADR 0010 accepted (2026-11-06): GMNS keeps its message classes, aligns to AOC-DFO later
- [x] GMNS reconciled to reality (2026-11-14): Amendment A3 — MATLAB authoritative, Python port deferred (GMNS #8); umbrella ADR 0011 records it
- [x] Simulation interface decided and specced (2026-11-16/18): ADR 0012 Accepted; `simulation-interface` spec merged (umbrella PR #5)
- [x] Spec/ADR conventions unified (2026-11-14): single `.kiro/specs/` home + two-tier ADR scheme, repo-qualified citations (umbrella PR #3)
- [x] Security-labeled traffic + CDS decided (2026-11-21/22): ADR 0013 Accepted (D1–D7: engine + public US Govt config, lattice-then-ABAC, two-entity review); `security-labeled-traffic` Design approved 2026-11-22
- [x] ~~Palantir Foundry integration~~ — moved out of D0 (2026-11-24): ADR 0014 stays **Proposed**, gated on Developer Edition limits and the shared-ontology reconciliation before a spec; not a foundations item

## Active streams

| Stream | Component | Baseline window | State |
| --- | --- | --- | --- |
| AOC-DFO Phases 1–4 | AOC-DFO | 2026-10-26 to 2026-12-31 | Built ahead of the window: 36 of 64 tasks; Phases 1–5 merged 2026-11-24 to 2026-12-06 (Phase 2 gate 2.7 approved 2026-12-05). Left in the window: 1.7 (earlier joint-pub editions, in progress) and review gates 3.7, 4.6; gate 5.7 also waits. Next: Phases 6–9 |
| Aircrew-LangChain Phase 2 | Aircrew-LangChain | 2026-11-01 to 2026-12-31 | Not started: unblocked since 2026-11-11, no commits since; decision-trace tasks 1–5 land here. **The near-term schedule risk** (window ends 2026-12-31) |
| Simulation-interface build-out | Umbrella + ENSIM/GMNS/Turnpoint/Aircrew | from 2026-11-18 | Spec Draft; component adapters (ENSIM sim-services, GMNS federate shim, Python adapters) next; none started as of 2026-12-07 |
| Security-labeled-traffic build-out | GMNS + umbrella/AOC-DFO/ENCAP | from 2026-11-22 | Tasks merged 2026-11-24 (PR #10); GMNS ICAM enforcement + label schema next; no GMNS commits since 2026-11-14 |
| Component IRIs (AKS ADR 0016) | ENSIM, AOC-DFO | from 2026-12-05 | ENSIM vocabulary published on GitHub Pages (ENSIM #2, 2026-12-06); `w3id.org/ensim/` redirect not resolving as of 2026-12-07; AOC-DFO `aoc-align` maps to ENSIM's IRIs (AOC-DFO #18) |

## Log

### Week of 2026-10-26

- Plan re-sequenced to the two-layer goal and baselined; capacity confirmed at half time.
- ADR 0009 accepted: ENCAP owns the passage index and access model; `knowledge-base-prototype` and
  `kb-mcp-contract` revised (no KB index; scope issued by ENCAP; `kb_search` moved to ENCAP).
- Turnpoint decision 0018 drafted (unmanned aircraft and the AOC interface) in Turnpoint #1.
- Umbrella links added in five component repos as pull requests; ENCAP's PR also amends its plan for
  ADR 0009.
- Portfolio roles for ENSIM and Aircrew-LangChain updated to the re-sequenced plan.

### Week of 2026-10-26, continued (2026-10-29)

- Use case added: focused acquisition portfolio and resource evaluation (vision), recorded in the
  integrated plan's backlog. No change to the baseline or forecasts.

### Week of 2026-11-02 (update 2026-11-06)

- GMNS moved: Python-port specs, ontology and Claude Code governance on branch `specs/python-port`
  (GMNS #6, 2026-11-03); ontology moved to the shared CCO 2.2 pin (GMNS #7). GMNS was already on
  CCO 2.x, so the pin move was a bump, not the IRI migration the plan expected.
- ADR 0010 accepted: GMNS keeps `gmns:C2Message`; AOC-DFO aligns it in `aoc-align` once AOC-DFO has
  message classes (its Phase 3). ADR 0007 and ontology steering corrected.
- No pull request merged yet: the five umbrella-link PRs (open since 2026-10-26) and GMNS #6, #7.
- No commits on ENSIM, ENCAP, Aircrew-LangChain or Turnpoint since the baseline; the Nov 1 starts
  (ENSIM realism audit, ENCAP Phase 2 gate, Aircrew-LangChain Phase 1) have not begun.
- AOC-DFO Phases 1–4 have not started, 1.5 of 9.5 baseline weeks in.
- Forecasts: D0 to At risk (review backlog); D1 forecast moved to 2027-04-30.
- 2026-11-06: Aircrew-LangChain Phase 1 chosen as the third active stream. Built the same day on
  branch `phase-1/mission-order` (commit `94b8c71`, not merged): mission orders with a roster and
  nets, checked against ENSIM's operating model at `aa7b714`; agent ids in the
  `<Type>V<version>.Instance<n>` form the `decision-traces` spec uses; authority keyed by role.
  Gate passed: scripted scorecards unchanged from Phase 0, a two-loadmaster run, invalid orders
  rejected with their reasons. live2 recorded as the `GeneralistV1` baseline.
- Mission orders do not come from ENSIM yet, as the plan assumes for Aircrew-LangChain Phases 1–2:
  ENSIM's step-6 "Mission tasking" artifact has a name and no content. Orders are written in
  Aircrew-LangChain's format (its `docs/mission-order.md`) and validated against ENSIM's records;
  the format is offered as input to the simulation-interface ADR (due 2027-01-31).
- 2026-11-06: decision traces go to files in the trace format until the KB trace store exists,
  through one recording interface so decision nodes do not change when `kb_record_decision`
  arrives (confirmed by Kevin). The `decision-traces` requirements are revised to match (R1.4, R3,
  R7: proposed, awaiting approval); R3.1 previously required `kb_record_decision`, which contradicted
  the plan.
- 2026-11-06: `decision-traces` requirements revision approved. Design revised to match (one
  recording interface, file backend until the KB exists, JSON Schema, replay through
  `kb_record_decision` at D3): proposed, awaiting approval. Tasks follow the design.
- 2026-11-07: `decision-traces` design approved. Tasks revised and proposed: tasks 1 to 5 (agent
  traces to files) land in Aircrew-LangChain Phase 2, before D1; the KB store and the replay are D3.

### Review 2026-11-08

- **Building is faster than the plan assumed; review is the constraint.** Aircrew-LangChain Phase 1
  (baseline Nov–Dec) was built in a day, and its gate was verified independently on 2026-11-08: 108
  tests pass (88 on main), five scripted scorecards unchanged, the two-loadmaster run completes, and an
  invalid order is rejected with every reason. But only one pull request has merged since the
  baseline (GMNS #7, into a branch, not `main`). Seven PRs wait on review, and the Phase 1 branch has
  no PR at all.
- Aircrew-LangChain Phase 1 and its umbrella-link PR both change `README.md`; whichever merges second
  may need a small conflict fix.
- Aircrew-LangChain found that ENSIM does not yet emit mission orders (its "Mission tasking" artifact
  has a name and no content), so the order format is that project's own. Input to the
  simulation-interface ADR due 2027-01-31.
- ENSIM and ENCAP: no commits since September. AOC-DFO: still 8 of 64 tasks; recent work is design
  3.7 and the w3id request, not Phases 1–4.
- Decisions open: ADRs 0002–0004 and 0008; `decision-traces` tasks; Turnpoint decision 0018 (in
  Turnpoint #1); ENCAP's BFO/CCO stance before its Phase 3.
- Agreed 2026-11-08: the capacity rule now limits work waiting for review (about three unmerged
  results), with a standing weekly review session. Baseline dates unchanged.
- Backlog candidate added and scoped: a realizable program documentation set for a mission planning
  system for large-scale autonomous operations that integrates with current mission planning and
  operations; Turnpoint as its reference implementation.
- Decided 2026-11-08: the program's requirements start from FAA Part 108 (with Part 146), and
  military requirements are written as traced deltas against that civil baseline.
- CONOPS input 2026-11-08: contested logistics mission set; unclassified humanitarian assistance in a
  remote area (logistics and security); lifecycle of prepositioning, manned and unmanned airlift,
  sustainment and redeployment. Captured in `docs/program/program-definition.md`.
- Input 2026-11-11: a documented set of common use cases (logistics, security, search and rescue)
  with military, civil and commercial applications; proposed template and first set in
  `docs/program/program-definition.md`.

### Review session 2026-11-11

- Merged: ENSIM #1, ENCAP #1, Aircrew-LangChain #1, GMNS #5, Turnpoint #1 (accepts decision 0018),
  GMNS #6, Aircrew-LangChain #2 (Phase 1). Aircrew-LangChain `main` re-tested: 108 passed.
- Accepted: ADRs 0002, 0003, 0004 (option C), 0008 (option A). Approved: `decision-traces` tasks.
- Review queue now empty. D0 back on track. Next per the plan: AOC-DFO Phases 1–4 and ENSIM's Mission 1
  realism audit (with use case UC-LOG-01); Aircrew-LangChain Phase 2 is unblocked.

### Week of 2026-11-16 — GMNS reconciliation, conventions, simulation interface

- **GMNS reconciled to reality.** A review of the GMNS repo found the Python port had never started
  while the MATLAB codebase had grown substantially (new `+fabric`, `+data`, `+security` packages;
  Phase 10–11 work), yet GMNS's `CLAUDE.md` still asserted "Python is authoritative." Corrected by
  **Amendment A3** (GMNS #8, merged): MATLAB is the authoritative, actively-developed implementation;
  the Python port is deferred and re-scopable. Umbrella **ADR 0011** records the same decision; the
  UCI/C2SIM capabilities are built natively in MATLAB (not in the deferred port).
- **Spec/ADR conventions unified** (umbrella PR #3, merged): the portfolio already mandated
  `.kiro/specs/` and `docs/adr/NNNN`, but four repos diverged. `conventions.md` now states the single
  spec home and a two-tier ADR scheme (umbrella for cross-cutting, component-local for internal) with
  repo-qualified citations ("AKS ADR 0011", "Turnpoint ADR 0007"). Mechanical conformance of the
  divergent repos follows as separate PRs.
- **Simulation interface decided and specced (D2's first gate).** **ADR 0012** (Accepted): the
  interface is two layers — an HLA federation (Portico 2.1.4, via ENSIM's existing JSON-over-stdio
  `federation-kernel` boundary) for transport now, carrying a C2SIM-shaped JSON envelope that
  converges on SISO C2SIM/UCI at D4/D5. This reuses ENSIM's working, verified federation rather than
  rebuilding, and does not block D2 on the (2028) C2SIM gateway. The `simulation-interface` spec
  (umbrella PR #5, merged) turns it into buildable requirements/design/tasks, grounded in ENSIM's real
  boundary and five `c2-interfaces` message types plus Aircrew's `mission-order` format. Component
  adapters are the next build work, each owned in its component repo.

### Week of 2026-11-22 — security-labeled traffic + CDS; Foundry objective

- **Two high-level objectives added** (Kevin, 2026-11-21), as Proposed ADRs first (decision-first
  method): security-labeled traffic + Cross Domain Solutions, and Palantir Foundry integration.
- **ADR 0013 (security-labeled traffic + CDS) Accepted (2026-11-22).** Model traffic whose identity
  defines both security handling and QoS, with CDS gateways between network domains — as a
  general-purpose label/policy/release-gateway **engine** plus a representative, public **US Government
  configuration** (the fidelity decision was refined from "structure-faithful" to "abstract mechanism +
  faithful public instance," mirroring how real MLS/CDS systems separate the guard from approved
  policy). Enforcement resolved to **lattice-then-ABAC with two-entity review**; it extends GMNS's
  existing ICAM `PolicyDecisionPoint`. Guardrail: representative and public only, never real
  classification or accreditation content. `security-labeled-traffic` spec **Design approved
  2026-11-22**; tasks PR open.
- **ADR 0014 (Palantir Foundry) Proposed.** Ingest simulation data into Foundry (free Developer
  Edition), enrich it, and let an operator view/manipulate it — one-directional (sim → Foundry),
  carrying ADR 0013 labels through, reconciling with the shared ontology (ADR 0005). Gated before a
  spec on two unknowns: what the Developer Edition permits (limits + license terms), and whether
  Foundry's Ontology is a projection of the shared model or a parallel one.
- **Housekeeping:** this file had lagged the merged state (it predated ADRs 0011–0014 and the new
  specs); refreshed against the repositories' current `main`. Open PRs at this update:
  `security-labeled-traffic` tasks, and a shared-citation-form ADR.

### Review 2026-11-24 — D0 closed

- **D0 marked Done**, ahead of its 2026-11-30 baseline. Foundry (ADR 0014) moved out of D0: it was
  added 2026-11-21, after the baseline, and is gated on two external unknowns, so it should not hold
  the foundations milestone open. It stays Proposed in the D2/D3 backlog.
- **Review queue cleared to the three-result rule:** `security-labeled-traffic` tasks (PR #10)
  reviewed and merged 2026-11-24 — every requirement R1–R14 and design component C1–C11 is
  cited. Open gap for the GMNS component spec: R6.1's producer side (join-label derived outputs)
  has no explicit task.
- The shared-citation-form ADR (PR #1) is a live ontology decision, not superseded by the
  conventions work (PR #3 covered how ADRs are cited, not how claims cite sources); it collided with
  the merged ADR 0011 and is renumbered to **AKS ADR 0015** (PR #1), still Proposed.
- **Next:** AOC-DFO Phase 1 — the near-term schedule risk (~8 of 64 tasks; Phases 1–4 window ends
  2026-12-31).

### Week of 2026-11-30 (update 2026-12-07)

- **AOC-DFO is no longer the near-term risk.** It went from 8 to 36 of 64 tasks: Phase 1 merged
  2026-11-24 (AOC-DFO #1); corpus follow-ups and the Phase 2 doctrine layer 2026-12-03 to 05 (#2–#14, Amendments 004–007,
  gate 2.7 approved by Kevin 2026-12-05); Phases 3, 4 and 5 2026-12-05 (#15–#17, Amendments
  008–010); task 5.3, `aoc-align` with SKOS mappings to ENSIM's IRIs, 2026-12-06 (#18). Task 4.4 was
  removed earlier by Amendment 001 and is not counted. The Phases 1–4 window (to 2026-12-31) has
  three items left: 1.7 (earlier joint-pub editions, in progress) and review gates 3.7 and 4.6.
- **Review is the constraint again.** AOC-DFO review gates 3.7, 4.6 and 5.7 each have a packet
  (2026-12-05) waiting: three results, the limit set on 2026-11-08.
- **Accepted:** AKS ADR 0015, one citation form across the shared model (PR #1, 2026-12-03), and
  AKS ADR 0016, each component mints IRIs only for its own names (PR #13, 2026-12-05).
- **ENSIM acted on AKS ADR 0016:** it publishes its org-doctrine vocabulary (11 classes, 64
  properties) and a JSON-LD context, generated from its JSON Schema, on GitHub Pages (ENSIM #2,
  2026-12-06). The Pages site loads as of 2026-12-07. The `w3id.org/ensim/` redirect is drafted in
  ENSIM's `docs/w3id/` and does not resolve yet; `w3id.org/aoc-dfo/` resolves to AOC-DFO's Pages site.
- **No commits** since 2026-11-24 on ENCAP, Aircrew-LangChain or Turnpoint (last 2026-11-11) or GMNS
  (last 2026-11-14). So Aircrew-LangChain Phase 2, the ENSIM realism audit, the ENCAP Phase 2 gate,
  the simulation-interface adapters and the GMNS security-labeled-traffic work have not started.
- **Forecasts unchanged.** D1 stays At risk at 2027-04-30: AOC-DFO v1.0 is now ahead, but three of
  D1's other four inputs (Aircrew-LangChain Phase 2, ENSIM realism audit, ENCAP Phases 2–3) have not
  started.
- **Next:** clear the three AOC-DFO review gates, then start Aircrew-LangChain Phase 2 (window ends
  2026-12-31) as the third active stream.
