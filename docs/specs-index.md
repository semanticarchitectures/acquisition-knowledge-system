# Specs index

| Spec | Purpose | Owning repo(s) | Status |
| --- | --- | --- | --- |
| [knowledge-base-prototype](../.kiro/specs/knowledge-base-prototype/requirements.md) | Public corpus to cited knowledge graph of the Mission Planning program office | Knowledge base | Draft |
| [kb-mcp-contract](../.kiro/specs/kb-mcp-contract/requirements.md) | One MCP contract for every KB consumer | Knowledge base, ENCAP | Draft |
| [decision-traces](../.kiro/specs/decision-traces/requirements.md) | Context graph: decision trace schema and capture paths | Knowledge base, Aircrew-LangChain, ENSIM | In progress: tasks 1–5 done in Aircrew-LangChain ([#6](https://github.com/semanticarchitectures/Aircrew-LangChain/pull/6) 2026-12-11, [#10](https://github.com/semanticarchitectures/Aircrew-LangChain/pull/10) 2026-12-12); 6–12 (KB store, replay) wait for the KB repo (D3) |
| [ensim-acquisition-missions](../.kiro/specs/ensim-acquisition-missions/requirements.md) | Acquisition mission set for evaluation | ENSIM | Draft (requirements only) |
| [aoc-dfo](https://github.com/semanticarchitectures/aoc-dfo/tree/main/.kiro/specs/aoc-dfo) (in component repo) | AOC data flow ontology, mission-thread layer, KB alignment target | AOC-DFO | In progress: 58 of 64 tasks, Phases 1–9 merged; 0.1.0 changelog 2026-12-10 (A015), release tag pending (task 8.6) |
| [simulation-interface](../.kiro/specs/simulation-interface/requirements.md) | D2 simulation interface: HLA transport + C2SIM-shaped JSON envelope (ADR 0012) | ENSIM, GMNS, Turnpoint, Aircrew-LangChain | Draft |
| [security-labeled-traffic](../.kiro/specs/security-labeled-traffic/requirements.md) | Label/policy/CDS engine + public US Govt configuration; lattice-then-ABAC, two-entity review (AKS ADR 0013) | GMNS, AOC-DFO, ENCAP | Tasks approved (PR #10 merged 2026-11-24); open gap: R6.1 producer side (join-label derived outputs) has no GMNS task yet |
| [notional-cargo-fleet](https://github.com/semanticarchitectures/contested-logistics-c2/blob/claude/peaceful-mayer-yb43s1/.kiro/specs/notional-cargo-fleet/requirements.md) (in component repo) | NCU-S, NCU-M and NCU-L classes replace the MV250 | Contested-Logistics-C2 | Requirements approved 2027-01-01; design drafted |

Statuses: Draft, Requirements approved, Design approved, In progress, Done, Moved (with link).

## Decisions

| ADR | Title | Status |
| --- | --- | --- |
| [0001](adr/0001-umbrella-repo-specs-only.md) | Umbrella repo holds specs; code stays in components | Accepted |
| [0002](adr/0002-rdf-graph-store-oxigraph.md) | Embedded RDF store (Oxigraph) | Accepted |
| [0003](adr/0003-authority-split-okf-and-graph.md) | OKF for documents; RDF graph for entities, claims, traces | Accepted |
| [0004](adr/0004-where-the-kb-mcp-server-runs.md) | Where the KB MCP server runs | Accepted (option C) |
| [0005](adr/0005-one-model-many-apps.md) | One shared model, many apps | Accepted |
| [0006](adr/0006-aoc-dfo-repo-and-shared-ontology-pins.md) | AOC-DFO standalone repo; one shared BFO/CCO pin | Accepted (rationale amended by 0007) |
| [0007](adr/0007-gmns-joins-aks.md) | GMNS joins AKS as network transport and C2 messaging testbed | Accepted (alignment task amended by 0010; stack/role amended by 0011) |
| [0008](adr/0008-separate-repos-and-shared-packages.md) | Separate repos plus shared packages, or a monorepo | Accepted (option A; seam-origin amended by 0011) |
| [0009](adr/0009-encap-owns-index-and-access-model.md) | ENCAP owns passage index and access model; KB owns the graph | Accepted |
| [0010](adr/0010-gmns-message-classes-align-to-aoc-dfo.md) | GMNS keeps its message classes; aligns them to AOC-DFO later | Accepted |
| [0011](adr/0011-gmns-stays-matlab-uci-c2sim-native.md) | GMNS stays MATLAB; UCI/C2SIM built natively; Python port deferred | Accepted (amends 0007, 0008) |
| [0012](adr/0012-aks-simulation-interface.md) | AKS simulation interface: HLA transport now, C2SIM/UCI content profile at D4/D5 | Accepted |
| [0013](adr/0013-security-labeled-traffic-and-cross-domain-solutions.md) | Security-labeled traffic streams and Cross Domain Solutions (representative, public) | Accepted |
| [0014](adr/0014-palantir-foundry-integration.md) | Palantir Foundry as an operator-facing consumer of simulation data | Proposed |
| [0015](adr/0015-shared-citation-form.md) | One citation form across the shared model | Accepted |
| [0016](adr/0016-component-owned-iris.md) | Each component mints IRIs only for its own names | Accepted |
| [0017](adr/0017-contested-logistics-c2-joins-aks.md) | Contested-Logistics-C2 joins AKS as the logistics operator view | Proposed |
