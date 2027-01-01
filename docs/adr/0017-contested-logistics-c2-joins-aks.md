# 0017. Contested-Logistics-C2 joins AKS as the logistics operator view

- Status: Accepted (Kevin, 2027-01-01)
- Related: [ADR 0005](0005-one-model-many-apps.md), [ADR 0008](0008-separate-repos-and-shared-packages.md),
  [ADR 0009](0009-encap-owns-index-and-access-model.md), [ADR 0012](0012-aks-simulation-interface.md),
  [ADR 0014](0014-palantir-foundry-integration.md) (Proposed),
  [ADR 0016](0016-component-owned-iris.md)

## Context

[contested-logistics-c2](https://github.com/semanticarchitectures/contested-logistics-c2) (reviewed at
commit `c8d53ef`, 2026-12-28) is a TypeScript web app for planning, dispatching and monitoring a
50-aircraft cargo UAS fleet in a fictional typhoon-relief operation. It includes a local emulator of a
Foundry ontology (7 object types, 7 actions) and its own fleet simulation. Its scenario matches the
program's mission set, contested logistics for humanitarian assistance
([program definition](../program/program-definition.md)).

It overlaps existing components: it builds routes (Turnpoint), simulates a fleet (ENSIM) and is
operator-facing (ENCAP's console, ADR 0009). It is also a concrete candidate for the Foundry consumer
ADR 0014 describes, with an ontology that is not yet reconciled with the shared model (ADR 0005).

## Decision

Contested-Logistics-C2 becomes an AKS component. Its role: **the logistics operator view**, where a
person monitors a simulated cargo fleet and approves, reroutes or diverts missions.

1. **Own repo, own specs** (ADR 0008), following the umbrella conventions.
2. **Operator view only.** Its route builder and fleet simulation stay as local fixtures so the app
   runs standalone. They are not extended into a second planner or a second enterprise simulation.
   Turnpoint plans; ENSIM simulates the enterprise; GMNS models the network.
3. **Consumer only.** It may read Turnpoint over MCP and simulation output in the ADR 0012 form. No
   component depends on it. Operator actions change its own state only; sending them to a simulation
   needs a new ADR.
4. **Its ontology is a projection** of the shared model, never a parallel one. This proposes an answer
   to ADR 0014 question 3 for this component only.
5. **Foundry work may continue; AKS reliance on it is gated.** A Foundry enrollment exists (Kevin,
   2027-01-01) and the component already has live sign-in (commit `ab6f037`, 2026-12-30). Development
   against it may proceed with public or notional data only. AKS does not cite it as evidence or fix
   its ontology mapping until ADR 0014 is accepted.
6. **The fleet is notional** (Kevin, 2027-01-01): NCU-S (small), NCU-M (medium, replacing the named
   commercial MV250) and NCU-L (large, an unmanned C-130). Specified in the component's
   `notional-cargo-fleet` spec.
7. **Humans decide.** Automated dispatch proposes; a person approves. Today `autoDispatchFleet`
   assigns aircraft directly, so this is a change the component owes.

## Options considered

1. **Standalone demo outside AKS.** Rejected (Kevin, 2027-01-01).
2. **Component with its current full scope.** Not recommended: it duplicates Turnpoint and ENSIM and
   adds an unreconciled model.
3. **Component limited to the operator view** (chosen).
4. **Merge it into ENCAP's console.** Not recommended: ENCAP's console serves governance and
   personnel; this one serves fleet operations, and ADR 0008 keeps repos separate.

## Consequences

- AKS gains a working operator-facing app for its CONOPS mission set.
- One more component competes for review at half-time capacity. Proposed: its work ranks after the D1
  inputs, and it is not added to the baseline or to any milestone gate.
- The component owes, before AKS cites its results as evidence: a license (Apache 2.0) and CI;
  sources, or a "representative" label, for aircraft performance figures; and corrected simulation
  accounting. Tests in [contested-logistics-c2#1](https://github.com/semanticarchitectures/contested-logistics-c2/pull/1)
  reproduce eight defects, including diverted cargo credited as delivered and fuel that cannot run out.
- Until the ontology is mapped, its object types are outside the shared model. That is a known gap
  against ADR 0005.

## Open questions

- [x] Does a Foundry enrollment exist? Yes (Kevin, 2027-01-01). The component's old aircraft object type
      was never created in it, so the fleet rename needs no migration.
- [ ] Which tier is the enrollment, and what are its limits and terms (ADR 0014 question 1)?
- [x] Named commercial aircraft or notional? Notional: NCU-S, NCU-M, NCU-L (Kevin, 2027-01-01).
- [ ] Should Turnpoint's notional cargo UAS (its decision 0019) use the same classes, so that one
      vehicle is modeled one way?
- [ ] Is the boundary with ENCAP's console in option 4 right (ADR 0014 question 4)?
- [ ] Which milestone, if any, should show it? D4 is the natural candidate.
