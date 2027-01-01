# Progress against the baseline

- Baseline: [integrated plan](integrated-plan.md), commit `38ff131` (tag `plan-baseline-2026-10-26` to be added from your machine)
- Capacity: Kevin at half time, directing AI coding agents. Working rule (2026-11-08): at most about
  three unmerged results waiting for review, and a standing weekly review session
- Updated: 2027-01-01 (component added; milestone status last reviewed 2026-12-13)

The baseline dates never change. **Forecast** is the current best estimate; **status** is one of
On track, At risk, Late, Done. Each weekly update adds a log entry and revises the tables.

## Demonstration milestones

| ID | Milestone | Baseline | Forecast | Status | Note |
| --- | --- | --- | --- | --- | --- |
| D0 | Foundations aligned | 2026-11-30 | 2026-11-30 | Done | Architecture settled: ADRs 0001–0013 Accepted; spec/ADR conventions unified (PR #3); simulation-interface and security-labeled-traffic specs written. Foundry (ADR 0014, Proposed) moved out of D0 to the D2/D3 backlog (2026-11-24); AOC-DFO restart is a D1 item |
| D1 | The AI-built enterprise, running | 2027-03-31 | 2027-04-30 | At risk | Aircrew-LangChain Phase 2 **done** (2026-12-11) and AOC-DFO at 0.1.0 (58 of 64 tasks). Remaining D1 risk: ENSIM Mission 1 realism audit and ENCAP Phase 2 gate, neither started. Forecast held pending the weekly review |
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
- [x] AKS ADR 0015 Accepted (2026-12-03): one citation form across the shared model (renumbered from the former 0011 citation PR)
- [x] AKS ADR 0016 Accepted (2026-12-05): each component mints IRIs only for its own names

## Active streams

| Stream | Component | Baseline window | State |
| --- | --- | --- | --- |
| AOC-DFO Phases 1–9 | AOC-DFO | 2026-10-26 to 2026-12-31 | **58 of 64 tasks; 0.1.0 changelog written (2026-12-10, A015)** — review outcomes and four joint force nodes merged (#23). Open: tag the 0.1.0 GitHub release (8.6), earlier joint-pub editions (1.7), standing tasks C.1–C.4 |
| Aircrew-LangChain Phases 2–3 | Aircrew-LangChain | 2026-11-01 to 2026-12-31 | **Phase 2 done** 2026-12-11 (PRs #3–#7; gate passed; 137 tests), incl. `decision-traces` tasks 1–5 (#6; 4–5 finished in #10, 2026-12-12). **Phase 3 in progress**: PR 1 attention step (#8) and PR 2 procedure cards (#9) merged 2026-12-12; 173 tests. Next: PR 3 wake rules and comms-check card, PR 4 Phase 3 gate |
| Simulation-interface build-out | Umbrella + ENSIM/GMNS/Turnpoint/Aircrew | from 2026-11-18 | Spec Draft; component adapters (ENSIM sim-services, GMNS federate shim, Python adapters) next. ENSIM active (w3id IRIs published 2026-12-06) |
| Security-labeled-traffic build-out | GMNS + umbrella/AOC-DFO/ENCAP | from 2026-11-24 | Tasks merged 2026-11-24 (PR #10); GMNS ICAM enforcement + label schema not started; R6.1 producer-side task gap open |
| Turnpoint Phases 5–6 (accelerated) | Turnpoint | 2027-09-01 to 2028-03-15 | **Forecast 2026-12-14 to 2027-05-28** (Turnpoint decision 0019, accepted 2026-12-13). Holds one review slot, after D1 work. Phase 5 starts with the plan-model v2 spec. Phase 7 stays on baseline (gated on GMNS M2, `sa-codecs`) |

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

### Update 2026-12-10 — AOC-DFO surged; the D1 risk moves to Aircrew Phase 2

Refreshed against each component repo's current `main` (the page had lagged at 2026-11-24).

- **AOC-DFO is no longer the near-term risk.** It went from ~8 of 64 tasks to **54 of 64**, with
  Phases 1–9 merged through 2026-12-06 — including the Phase 9 mission-thread layer, message
  structure/catalog, element extraction, BFO/CCO mapping, SHACL shapes, and the flow model. ~10 tasks
  remain. This is the biggest mover since the last update.
- **Two ontology ADRs accepted:** **0015** (one citation form across the shared model, 2026-12-03 —
  the former citation PR, renumbered off 0011) and **0016** (each component mints IRIs only for its
  own names, 2026-12-05). ENSIM began publishing its org-doctrine IRIs under `w3id.org/ensim/`
  (2026-12-06), consistent with 0016.
- **The D1 near-term risk is now the unstarted D1 inputs.** With AOC-DFO largely done, D1 waits on
  **Aircrew-LangChain Phase 2** (main is still at Phase 1 from 2026-11-11; no Phase 2 branch exists),
  the ENSIM Mission 1 realism audit, and the ENCAP Phase 2 gate. Aircrew Phase 2 is the chosen next
  focus (2026-12-10): it is unblocked and is where decision-trace tasks 1–5 land.
- **Security-labeled-traffic:** tasks approved (PR #10, 2026-11-24); GMNS-side enforcement not yet
  started; the R6.1 producer-side task gap is still open.
- **Housekeeping:** `docs/specs-index.md` updated in step (AOC-DFO to 54/64 Phases 1–9;
  security-labeled-traffic to tasks-approved; ADR 0016 row added). This update supersedes the open
  progress-refresh PR #14, which had AOC-DFO at 36/64 — close it in favor of this.

### Update 2026-12-12 — Aircrew-LangChain Phase 2 closed; Phase 3 started

Refreshed against each component repo's current `main`.

- **Aircrew-LangChain Phase 2 (authorization) done** 2026-12-11, two days after it was flagged as the
  D1 risk: grant model (#3), reassignment and two-agent control (#4), loadmaster-incapacitation fault
  (#5), decision traces on the authorization nodes (#6), and a consolidated gate test (#7). Full suite
  137 passed; scripted scorecards unchanged. #6 implements **`decision-traces` tasks 1–3**: traces to
  `traces_<run>.jsonl` against the schema pinned at umbrella `5511980`, record-then-commit at four
  decision nodes. Tasks 4–5 were left partly done and finished the same day in #10:
  `runRef.langsmith` now names the turn's LangSmith run, and a failed write ends the run with status
  `trace_recording_failed` and a `trace_record_failed` event instead of crashing it. `decision-traces`
  tasks 1–5 are done; 6–12 wait for the KB repo.
- **Aircrew-LangChain Phase 3** (procedures, cards, attention/wake) started: PR 1, the attention step,
  merged 2026-12-12 (#8); PR 2, procedure cards and card-scoped context, merged the same evening
  (#9): 12 cards; the scripted crew flies the mission on cards with identical transmissions and
  scorecard and 42% fewer turn-prompt characters. Card context is a new agent version,
  `GeneralistV2`. Next: PR 3 (wake rules, comms-check card) and PR 4 (Phase 3 gate).
- **AOC-DFO 0.1.0:** review outcomes, four joint force nodes and the changelog merged 2026-12-10
  (#23, Amendment A015); 58 of 64 tasks. The release is not yet tagged (task 8.6).
- **D1:** the remaining unstarted inputs are the ENSIM Mission 1 realism audit and the ENCAP Phase 2
  gate. Forecast unchanged at 2027-04-30.
- No change: ENSIM (last 2026-12-06), ENCAP (last build 2026-09-20), Turnpoint and GMNS (mid-November).
- **Housekeeping:** removed a duplicate security-labeled-traffic row in the streams table and a
  duplicate ADR 0016 row in `specs-index.md`; README status refreshed in the same PR.

### Update 2026-12-13 — Turnpoint Phases 5–6 accelerated

Kevin's decisions, recorded in Turnpoint decision 0019 (accepted 2026-12-13, Turnpoint #2):

- **Phases 5–6 start now.** Forecast: Phase 5 (unmanned plan model) 2026-12-14 to 2027-02-26, and
  Phase 6 (batch planning and deconfliction) 2027-03-01 to 2027-05-28. Baseline was Sep 2027 to
  Mar 2028; **baseline dates unchanged**. Phase 7 (AOC handoff over UCI) stays on its baseline slot,
  gated on the GMNS MATLAB UCI profile (ADR 0011, M2) and `sa-codecs` (ADR 0008).
- **Priority: one review slot, after D1.** Turnpoint uses one of the roughly three review slots only
  when the ENSIM Mission 1 realism audit and the ENCAP Phase 2 gate are not using it. D1 takes
  precedence, so Turnpoint's forecast slips, not D1's. This adds a step to the agent priority order
  in the integrated plan (Capacity and priority) between steps 1 and 2. The baseline text is not
  edited.
- **First vehicle class: notional cargo UAS** for resupply (CONOPS in
  [program/program-definition.md](program/program-definition.md)). **Phase 6 scale target: about
  100 concurrent plans.** This answers the scale question for Turnpoint Phase 6 only. The
  far-horizon scale in [vision](vision.md) stays open.
- **Ordering change:** the realizable program documentation set was meant to come before Phase 5.
  Phase 5 now comes first, from the CONOPS inputs already recorded. When the program requirements
  are written, they trace to the Phase 5 model, and mismatches are raised as gaps.
- **Effect on D4:** none on the forecast yet (2028-08-31). D4 still follows D3 (KB, ENCAP console).
  The change removes Turnpoint's own phases from the D4 critical path.

### Update 2027-01-01 — Contested-Logistics-C2 joins AKS

- **Decided (Kevin):** `contested-logistics-c2` becomes an AKS component.
  [ADR 0017](adr/0017-contested-logistics-c2-joins-aks.md) is **Proposed**: it limits the component to
  the logistics operator view and gates AKS reliance on live Foundry on ADR 0014.
- **Decided (Kevin):** the fleet is notional: NCU-S, NCU-M (replacing the MV250) and NCU-L (an unmanned
  C-130). A Foundry enrollment exists; its tier and limits are still to be recorded.
- **No change to baseline, forecasts or milestone gates.** Proposed priority: after the D1 inputs.
- `notional-cargo-fleet` requirements and design approved, tasks proposed in the component repo, including the fuel, range and
  delivery-accounting corrections the new classes depend on. Foundations (license, CI) still need a spec.
