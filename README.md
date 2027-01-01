# Acquisition Knowledge System (AKS)

**Goal:** demonstrate how AI can architect and simulate Air Force enterprise operations, at scale and
realistically, and build on that simulation to show how AI can be used in the enterprise, while
staying safe, secure and reliable under human authority. AKS is first a capability demonstration,
for Air Force and contractor personnel. See [docs/vision.md](docs/vision.md).

The first use of AI in the enterprise gives an Air Force acquisition organization citation-grounded AI agents over a
layered public corpus, backed by a knowledge graph and a context graph of the organization's
structure, mission, relationships, resources and operations. The first tenant is the Mission Planning
program office (PAE C3BM). Later horizons extend the same shared model to mission planning for
unmanned aircraft and to organizing autonomous operations with the Air Operations Center.

This repo holds **intent, architecture, cross-cutting specs and decisions**. It holds no component
code. Code lives in the component repos.

## How the pieces fit

The single vision is realized as **one shared model, many apps** ([ADR 0005](docs/adr/0005-one-model-many-apps.md)):
one ontology, knowledge graph and decision-trace record (BFO 2020 and CCO 2.2, pinned once for every
component), with purpose-built apps and agents on top. One demonstration thread runs through them:

1. **Concept:** a need appears (the AOC cannot handle many times more unmanned missions).
2. **Acquisition:** agents grounded in the knowledge base trace it to authorities; each decision is
   recorded as a trace (KB, ENCAP, ENSIM).
3. **Development:** the capability is built in Turnpoint, spec-driven with AI assistance.
4. **Operations:** Turnpoint plans unmanned missions and hands them to the AOC (AOC-DFO) as UCI
   messages over a degraded network (GMNS); agents fly them in simulation (Aircrew-LangChain, ENSIM).
5. **Feedback:** results return to the graph as evidence against the original requirement.

## Components

Status reviewed against each component repo's `main` on 2026-12-12. Detail and history:
[docs/progress.md](docs/progress.md).

| Component | Role | Status (2026-12-12) | Repo |
| --- | --- | --- | --- |
| Knowledge base (`pokb`, working name) | Corpus and knowledge/context graph | Spec only (`knowledge-base-prototype`, `kb-mcp-contract` Draft); no repo yet. Critical path for D3 | TBD |
| ENCAP | Runtime: synthesis, index, operating model, agents, console | Pre-alpha. Phase 1 (OKF format) and Phase 2 synthesis agent built with a competency-question gate run (Sept 2026); Phase 2 gate not closed. No build work since 2026-09-20 | [encap](https://github.com/semanticarchitectures/encap) |
| AOC-DFO | AOC data-flow ontology; KB alignment target; AOC side of the far-horizon interface | **0.1.0 ready** (changelog 2026-12-10): Phases 1–9 merged, 58 of 64 tasks. Open: release tag (8.6), earlier joint-pub editions (1.7), standing tasks C.1–C.4 | [aoc-dfo](https://github.com/semanticarchitectures/aoc-dfo) |
| ENSIM | The simulated enterprise; ENCAP's evaluation range | Missions 1–3 modeled; Mission 1 runs end to end over the HLA federation. Org-doctrine IRIs published under `w3id.org/ensim/` (2026-12-06, ADR 0016). Mission 1 realism audit not started | [ENSIM](https://github.com/semanticarchitectures/ENSIM) |
| Aircrew-LangChain | LangGraph agents; first decision-trace host | **Phase 2 (authorization) done** 2026-12-11, incl. decision traces on authorization nodes (`decision-traces` tasks 1–5; 4–5 finished in #10, 2026-12-12). Phase 3 (procedures, cards, attention/wake) in progress: PR 1 (attention step) and PR 2 (procedure cards; scripted mission flies on cards with 42% fewer prompt characters) merged 2026-12-12. Next: PR 3 wake rules and comms-check card, PR 4 Phase 3 gate | [Aircrew-LangChain](https://github.com/semanticarchitectures/Aircrew-LangChain) |
| Turnpoint | Mission planning tool agents call over MCP; unmanned planning next | Phases 1–3 done; decision 0018 (unmanned aircraft, AOC interface) accepted 2026-11-11. Phases 5–6 accelerated (decision 0019, accepted 2026-12-13): forecast Dec 2026–May 2027; Phase 7 stays on baseline | [turnpoint](https://github.com/semanticarchitectures/turnpoint) |
| GMNS | Network transport and C2 messaging testbed (UCI, planned C2SIM) | MATLAB authoritative; UCI/C2SIM built natively (ADR 0011); Python port deferred. Security-labeled-traffic enforcement (ADR 0013) and the simulation-interface federate shim not started | [GlobalMobileNetworkSim](https://github.com/semanticarchitectures/GlobalMobileNetworkSim) |
| Contested-Logistics-C2 | Logistics operator view over a simulated cargo UAS fleet ([ADR 0017](docs/adr/0017-contested-logistics-c2-joins-aks.md)) | Added 2027-01-01. Working local demo; 11 tests pass at `c8d53ef`. Fleet spec, CI and defect tests in review ([#1](https://github.com/semanticarchitectures/contested-logistics-c2/pull/1)); no license yet. Simulation corrections needed before its results are evidence | [contested-logistics-c2](https://github.com/semanticarchitectures/contested-logistics-c2) |

Dependency rules: [.kiro/steering/portfolio.md](.kiro/steering/portfolio.md).

## Milestones

Six demonstration milestones in the goal's order: simulation first, then AI used in the enterprise.
Each is gated by component milestones. Baseline dates are fixed; forecasts move. Full plan,
timeline and dependencies: [docs/integrated-plan.md](docs/integrated-plan.md).

| ID | Milestone | Layer | Baseline | Forecast | Status |
| --- | --- | --- | --- | --- | --- |
| D0 | Foundations aligned | | Nov 2026 | Nov 2026 | Done (ADRs 0001–0013, 0015, 0016 Accepted) |
| D1 | The AI-built enterprise, running | 1: AI architects and simulates | Mar 2027 | Apr 2027 | At risk |
| D2 | At scale, over a realistic network | 1: AI architects and simulates | Aug 2027 | Dec 2027 | At risk |
| D3 | AI in the enterprise: grounded and on the record | 2: AI used in the enterprise | Dec 2027 | Mar 2028 | At risk |
| D4 | AI in operations: plan to AOC over a degraded network | 2: AI used in the enterprise | May 2028 | Aug 2028 | At risk |
| D5 | Closed loop | Both | Oct 2028 | Jan 2029 | At risk |

Forecasts are from the last progress update (2026-12-10). Since then Aircrew-LangChain Phase 2 has
closed, which removes one D1 input; D1 now waits mainly on the ENSIM Mission 1 realism audit and the
ENCAP Phase 2 gate, neither started.

## Current focus

- **Aircrew-LangChain Phase 3** (procedures, cards, attention/wake): PRs 1–2 merged; next PR 3
  (wake rules, comms-check card), then the Phase 3 gate (PR 4).
- **AOC-DFO 0.1.0**: tag the GitHub release to close task 8.6.
- **Next D1 inputs to start:** ENSIM Mission 1 realism audit; ENCAP Phase 2 gate.
- **D2 build-out:** simulation-interface adapters (ENSIM sim-services, GMNS federate shim, Python
  adapters) and GMNS security-labeled-traffic enforcement; the R6.1 producer-side task gap is open.
- **Open decision:** [ADR 0014](docs/adr/0014-palantir-foundry-integration.md) (Palantir Foundry),
  Proposed, D2/D3 backlog.

## How this repo works

It follows Kiro-style spec-driven development:

- **`.kiro/steering/`** — standing context every agent session loads: product, portfolio, tech,
  structure, conventions, and ontology rules.
- **`.kiro/specs/<name>/`** — one spec per feature or cross-repo contract, each with
  `requirements.md` (EARS), `design.md` and `tasks.md`, approved phase by phase.
- **`docs/architecture/`** — the reference architecture and source design documents.
- **`docs/adr/`** — architecture decision records.

Start with [docs/specs-index.md](docs/specs-index.md).

## Start here

1. [Vision and goal](docs/vision.md)
2. [Integrated milestone plan](docs/integrated-plan.md) and [progress against it](docs/progress.md)
3. [Reference architecture](docs/architecture/reference-architecture.md)
4. [KB prototype architecture](docs/architecture/kb-prototype-architecture.md)
5. [Spec: knowledge-base-prototype](.kiro/specs/knowledge-base-prototype/requirements.md)
6. [Specs and decisions index](docs/specs-index.md)

## Boundary

Phase 1 is **public, unclassified data only**. Do not commit CUI, internal program documents or
classified material to this repo or any component repo.

## License

Apache 2.0. See [LICENSE](LICENSE).
