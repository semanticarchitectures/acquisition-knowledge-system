# 0016. Each component mints IRIs only for its own names

- Status: Accepted (2026-12-05, Kevin)
- Date: 2026-12-05
- Refines: ontology steering, "Alignment"
- Related: AKS ADR 0001 (umbrella holds specs only), AKS ADR 0005 (one model, many apps), AKS ADR 0008
  (separate repos and shared packages), AOC-DFO Amendment 010 (C5)

## Context

AOC-DFO must record how its classes align with ENSIM's (AOC-DFO task 5.3, R7.3) as axioms in
`aoc-align.ttl`. Axioms need IRIs. ENSIM is a JSON Schema / TypeScript model (`org-doctrine-model`)
with no IRIs, so the alignment has so far been a table in AOC-DFO's `docs/ensim-alignment.md`.

The same question will come back for every component whose model is not RDF (ENSIM, and parts of
GMNS and ENCAP): who gives its names IRIs? Four answers were weighed (AOC-DFO Amendment 010 C5):

| Option | Against it |
|---|---|
| The umbrella mints IRIs for the component | ADR 0001 keeps the umbrella to specs; IRIs kept apart from the code drift when the code renames a type |
| The consumer (here AOC-DFO) mints them | One component would own another's names; every other consumer would depend on it to name ENSIM |
| Keep a prose table until the component publishes an ontology | Nothing can query or check the alignment; it may never change |
| **The component mints its own IRIs** | Work in the component's repo and a namespace registration |

## Decision

1. **Each component mints IRIs only for names it owns**, under a namespace it registers (a w3id.org
   identifier pointing at what the component publishes). A component whose model is not RDF publishes
   a JSON-LD `@context` that maps its type and field names to those IRIs, and a small RDF vocabulary
   that labels and defines them, so the IRIs resolve.
2. **Consumers never mint IRIs for another component's names.** They align to the owner's IRIs, and
   until the owner publishes them, keep the alignment as a documented table.
3. **Alignment axioms live with the consumer** (for AOC-DFO, in `aoc-align.ttl`, which nothing
   imports), pinned to a release of the owner's vocabulary, as with any shared pin (ADR 0006).

First application: ENSIM publishes `https://w3id.org/ensim/` for its org-doctrine types, and AOC-DFO
aligns to it.

## Consequences

- ENSIM gains a JSON-LD context and a vocabulary file, both additive: TypeScript and JSON Schema users
  see no change. Renaming a type now means deprecating its IRI, not deleting it.
- AOC-DFO closes task 5.3 against ENSIM's IRIs and pins the ENSIM release it aligned to.
- The KB, GMNS and later components follow the same rule; none needs the umbrella to host a vocabulary.
- Each component that publishes IRIs needs a w3id registration and a published target, as AOC-DFO
  already has.
