---
inclusion: always
---

# Portfolio: components and dependency rules

AKS is an umbrella. Code lives in component repos. This repo holds specs, architecture and
decisions that span them.

## Components

| Component | Repo | Role in AKS | Stack | Boundary |
| --- | --- | --- | --- | --- |
| **ENCAP** (Enterprise Agent Platform) | [semanticarchitectures/encap](https://github.com/semanticarchitectures/encap) | The runtime: synthesis to OKF, document index, operating model, agents, personnel console | TypeScript monorepo (`@encap/*`) | Owns runtime and governance |
| **Knowledge base (pokb, working name)** | TBD | The corpus and knowledge graph: registered public sources, OKF bundles per echelon, ontology-guided extraction, RDF graph, context graph | Python 3.12, Oxigraph, pySHACL | Data and build pipeline; consumed one-directionally |
| **ENSIM** | [semanticarchitectures/ENSIM](https://github.com/semanticarchitectures/ENSIM) | The simulated enterprise itself (layer 1, D1–D2): org-doctrine model, doctrine processes, missions, HLA federation; also ENCAP's evaluation range | npm/TypeScript + Java | Others read it as a pinned snapshot or join its simulation through the interface the simulation-interface ADR sets; it depends on none of them |
| **Turnpoint** | [semanticarchitectures/turnpoint](https://github.com/semanticarchitectures/turnpoint) | Domain tool agents call over MCP; the pattern for agents-first tool design. Mid horizon: planning for unmanned aircraft. Far horizon: the software between unmanned mission plans and the AOC (Turnpoint decision 0018, accepted 2026-11-11) | Python | Called, never embedded |
| **Aircrew-LangChain** (Airdrop Alpha, LangGraph) | [semanticarchitectures/Aircrew-LangChain](https://github.com/semanticarchitectures/Aircrew-LangChain) | LangGraph agents operating in the simulated enterprise under role-based authority (D1–D2); first decision-trace host | Python, LangGraph | Joins the simulation; consumer of KB tools from D3 |
| **GMNS** (GlobalMobileNetworkSim) | [semanticarchitectures/GlobalMobileNetworkSim](https://github.com/semanticarchitectures/GlobalMobileNetworkSim) | Network transport and standards-conformant C2 messaging testbed (ADR 0007): simulated fiber, GEO, LEO and line-of-sight links with outages; emulated mission systems exchanging real UCI messages; planned SISO C2SIM gateway. Far horizon: carries unmanned-to-AOC traffic under degraded comms | MATLAB; UCI and C2SIM built natively (ADR 0011); Python port deferred | Runs as its own simulation; reached over the simulation interface or C2SIM, never embedded |
| **AOC-DFO** | [semanticarchitectures/aoc-dfo](https://github.com/semanticarchitectures/aoc-dfo) (standalone, ADR 0006) | BFO/CCO ontology of AOC data flows; the alignment target for the KB ontology. Far horizon: models the AOC side of the unmanned-to-AOC interface | OWL | Reference ontology; imported, not modified |
| **Contested-Logistics-C2** | [semanticarchitectures/contested-logistics-c2](https://github.com/semanticarchitectures/contested-logistics-c2) | Logistics operator view: a person monitors a simulated cargo UAS fleet and approves, reroutes or diverts missions (ADR 0017, Proposed). Not a planner or an enterprise simulation | TypeScript, React, Express; local Foundry emulator | Consumer only; nothing depends on it. AKS reliance on live Foundry gated on ADR 0014 |

Repos marked TBD: add the URL here when it exists. Do not guess.

## Dependency direction

```mermaid
flowchart LR
  ENCAP -->|reads bundles, calls graph tools| KB[Knowledge base<br/>corpus + graph]
  ENCAP -->|evaluation harness reads<br/>pinned snapshot| ENSIM
  ENCAP -->|calls over MCP| TP[Turnpoint]
  AL[Aircrew-LangChain] -->|KB tools over MCP| KB
  KB -.->|aligns to| AOC[AOC-DFO ontology]
  TP -.->|planned: UCI traffic over| GMNS[GMNS<br/>network + C2 messaging]
  GMNS -.->|UCI mapping aligns to| AOC
  CL[Contested-Logistics-C2] -.->|planned: plans over MCP| TP
  CL -.->|planned: simulation output| ENSIM
  CL -.->|planned: network state| GMNS
```

Solid arrows point from consumer to dependency. Dashed arrows are alignment or planned links.
Nothing flows back into the corpus, Turnpoint, ENSIM or GMNS, so each stays releasable on its own.

## Rules for agents working in this repo

- A spec here declares its **owning repo(s)** at the top of `requirements.md`. Each task names the
  repo it lands in.
- Never copy component code or data into this repo. Link to it, pinned to a commit or tag.
- A change that would add a dependency against the arrows above needs an ADR first.
- When a spec becomes internal to one component, move it to that repo's `.kiro/specs/` and leave a
  one-line pointer in `docs/specs-index.md`.
