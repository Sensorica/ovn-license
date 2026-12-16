# OVN License in Nondominium — Three-Layer Diagram

Graphical map of how the OVN License is designed to operate on the Nondominium stack, matching the three lenses in [`publish.md`](../publish.md): **Legal**, **Economic**, and **Infrastructure** (technical). Normative REQ binding for the software module, protocol overlay, and two-layer reciprocity lives in Nondominium `documentation/requirements/post-mvp/ovn-license-integration.md` (Source 26 in `research_log.md`); the interoperable abstraction is the Annex in `publish.md` (R1–R12 / N1–N12).

**Caption.** Courtroom standing remains UNVERIFIED until Canadian counsel review. Operational `EconomicResource.custodian` is not the legal Enforcement Steward / Custodian trust. This graphic covers the **software module** only (hardware-design module deferred — `REQ-OVN-HW-*`). Protocol sustainability is the bootstrap Nondominium NDO as a **universal first-layer dependency** (mandatory HardLink + Layer 1 pool share — no fixed-rate trickle; `REQ-OVN-PROTO-*`, `REQ-OVN-POOL-*`). SPDX short identifier: `LicenseRef-OVN-0.1` (custom `LicenseRef`; not SPDX-listed / not OSI-approved by short form alone). Honest fork compliance ≈ minimum fork kit; anti-dishonesty levers = evidence · legal steward · inherited obligations. Solid strokes mark code substrate today; dashed strokes mark planned closure (REQs may already exist as docs).

**Legend**

| Stroke | Meaning |
|--------|---------|
| Solid box / solid arrow | Implemented substrate in the Nondominium codebase today |
| Dashed box / dashed arrow | Planned or design intention (not yet closed in code; may be specified as REQ) |
| Purple accent | Legal standing path |
| Teal accent | Economic benefit / BRA / reciprocity path |

**Structural invariant (R4 / REQ-OVN-L-04):** Group = economic context; NDO = covered resource. Do not collapse them.

**Updated 2026-12-15.** Diagrams 1 and 2 follow [`LICENSE.md`](../../../LICENSE.md) as merged in #2 (the 0.1 text with the retained v2.0 clauses) and the decisions recorded in the 0.1-to-main brainstorm board, kept in this folder as the reference for this version: [`brainstorm-0.1-vers-main.md`](../brainstorm-0.1-vers-main.md) (source) and [`brainstorm-0.1-vers-main.html`](../brainstorm-0.1-vers-main.html) (offline page). Changes: in Layer 2 the Group commits, mostly toward its direct dependencies, and PPRs go to individual agents through their Group, never to an NDO; the Layer 1 pool has a non-zero floor and anti-circumvention (§7.1); two external-use carve-outs, improving the work and interoperability testing (§8); the four enforcement levers with network validation first (§16); suspension, termination, reinstatement and survival (§19); no warranty (§20); later versions (§21); the unreachable contributor share (PARAM-09); the minimum fork kit record (`spec/`, pie-chart schema 0.2); the Holochain profile with CAL-1.0 (`annexes/`).

Rendered image: [`ovn-license-nondominium.png`](./ovn-license-nondominium.png), regenerated on 2026-12-15 from Diagram 1 with an image model (Nano Banana, reference: the previous illustration) and corrected by hand where the model misspelled a heading and repeated a bullet. The Mermaid source above is authoritative where the two differ.

---

## Diagram 1: three lenses, standing stack (A, B, C) and enforcement

```mermaid
flowchart TB
  subgraph legal ["Legal lens: standing and enforcement"]
    direction TB
    LA["Layer A: network fact<br/>Signed authorship in Group contribution records<br/>Transferred into the NDO on acceptance (§9)"]
    LB["Layer B: Commons Stewardship Grant<br/>Agreement + stewardship-grant PPR<br/>Purpose-limited enforcement rights<br/>Enforcement Steward: Custodian and/or named representative (R7)"]
    LC["Layer C: external-use contract (§8)<br/>Organizational use outside P2P = fees, sector-blind<br/>Ordinary internal deployment stays external use<br/>Carve-outs: research · education · personal ·<br/>improving the work, grants included · interoperability testing<br/>De minimis (PARAM-07) + 30-day cure (PARAM-08)<br/>Assent evidence · fees to NDO / Custodian rail"]
    ENF["Enforcement levers (§16)<br/>1. Network validation, where the architecture allows<br/>2. Evidence: hashes, signed manifests, R12 exports<br/>3. Legal steward (R7)<br/>4. Inherited obligations<br/>Good faith · technical safe harbor"]
    TERM["Suspension, termination, reinstatement, survival (§19)<br/>Curable failure left uncured: rights suspended, restored on cure<br/>Willful enclosure or bad faith: termination on notice<br/>Reinstatement by peer governance, with restitution<br/>No warranty, limited liability (§20) · later versions (§21)"]
    LA -.-> LB
    LB -.-> LC
    LC -.-> ENF
    ENF -.-> TERM
  end

  subgraph economic ["Economic lens: two-layer reciprocity"]
    direction TB
    SPLIT["Group ≠ NDO<br/>Group = economic context · NDO = covered resource"]
    GRP["Group receives tangible benefit<br/>Unyt wallet / Custodian fiat rail"]
    L1["Layer 1: automatic currency pool (§7.1)<br/>X% of gross inflows before redistribution<br/>Ranked shape function to first-layer dep NDOs<br/>Protocol NDO always in the graph via HardLink<br/>Non-zero floor (PARAM-01) · anti-circumvention<br/>No income: no pool, no debt"]
    L2["Layer 2: stigmergic commitments (§7.2)<br/>Dep NDOs publish Intents on their Layer 0 hash<br/>The Group commits, mostly to its direct deps<br/>Its members fulfill · PPRs to those agents through the Group<br/>Any contribution type equal · no credit against Layer 1"]
    NBRA["NDO BRA: received share<br/>Individual agents · Group context agents<br/>Optional NDO fund · further cascade to its own deps<br/>Unreachable contributor share to the NDO fund (PARAM-09)"]
    NOTES["License fee ≠ contribution<br/>Sponsor ≠ Contributor<br/>Protocol NDO = universal dep, no fixed trickle<br/>SPDX: LicenseRef-OVN-0.1<br/>Honest fork ≈ minimum fork kit"]
    SPLIT --> GRP
    GRP -.-> L1
    L1 -.-> NBRA
    GRP -.->|"the Group commits"| L2
    NBRA --- NOTES
  end

  subgraph infra ["Infrastructure lens: Nondominium substrate"]
    direction TB
    IMPL["Implemented<br/>Groups · PropertyRegime · GovernanceRule<br/>NdoHardLink · Contribution · Agreement / BenefitClause<br/>Operational custody · custody PPRs"]
    PLAN["Planned code / REQs documented<br/>Layer 1 pool + Unyt formula, non-zero floor<br/>Layer 2 Intents · Group Commitments · PPRs to agents<br/>Group BRA + NDO BRA · Unyt / Custodian rails<br/>Stewardship grant · external-use attestation<br/>carve-outs · de minimis · cure<br/>Validation rules against pool removal and lineage erasure<br/>R12 evidence export / minimum fork kit (pie-chart.json, schema 0.2)<br/>SPDX LicenseRef-OVN-0.1 · Placeholder NDOs<br/>Holochain profile: OVN + CAL-1.0 dual licensing"]
    IMPL -.-> PLAN
  end

  LA -.->|feeds BRA / evidence| NBRA
  LB -.->|requires grant path| PLAN
  L1 -.->|needs lineage graph| IMPL
  LC -.->|settlement destination| NBRA
  ENF -.->|validation rules, R12 export| PLAN
```

---

## Diagram 2: dual BRA and two-layer reciprocity (Group, NDO, agents)

```mermaid
flowchart LR
  subgraph venture ["Group: economic context"]
    ACT["Economic activity<br/>cites / uses NDOs"]
    BEN["Benefit receipt<br/>currency into Group wallet"]
    GREST["Remainder under<br/>Group governance"]
    MEMB["Group members<br/>fulfill the Group's Commitments"]
    ACT --> BEN
  end

  subgraph hop1 ["Layer 1: automatic pool, first hop"]
    DEP1["Dependency NDO A wallet"]
    DEP2["Dependency NDO B wallet"]
    PROTO["Nondominium protocol NDO<br/>universal first-layer dep<br/>HardLink · ranked in pool like any NDO"]
  end

  subgraph layer2 ["Layer 2: stigmergic, voluntary"]
    INTENT["Intents published by dep NDOs<br/>on their Layer 0 hash<br/>work · docs · currency above the floor"]
    COMMIT["Commitment made by the Group<br/>→ Events → Claim"]
    PPR["PPRs to the individual agents<br/>through their Group<br/>never to an NDO"]
  end

  subgraph ndo ["NDO: covered resource BRA"]
    NSPLIT["NDO BRA under NDO governance"]
    AGENT["Individual agents<br/>personal wallets"]
    GCTX["Group context agents<br/>Group wallet / Custodian"]
    NFUND["Optional NDO fund<br/>maintenance / legal<br/>unreachable contributor shares (PARAM-09)"]
    CASCADE["Further cascade<br/>to that NDO's first-layer deps"]
  end

  BEN -.->|"Layer 1 pool X%, non-zero floor"| DEP1
  BEN -.->|"Layer 1 pool X%, non-zero floor"| DEP2
  BEN -.->|"Layer 1 pool share"| PROTO
  BEN --> GREST
  DEP1 -.-> NSPLIT
  DEP2 -.-> NSPLIT
  PROTO -.-> NSPLIT
  DEP1 -.->|publishes| INTENT
  DEP2 -.->|publishes| INTENT
  INTENT -.->|"the Group browses and commits"| COMMIT
  COMMIT -.-> MEMB
  MEMB -.-> PPR
  NSPLIT -.-> AGENT
  NSPLIT -.-> GCTX
  NSPLIT -.-> NFUND
  NSPLIT -.-> CASCADE
```

**Flow notes (`LICENSE.md` §7, Part III §2, and Source 26).** Tangible benefits are generated in Groups. The license hooks redistribution so a Layer 1 upstream pool (X% of gross inflows, PARAM-01) is set aside before the Group redistributes what remains; the pool is split among first-layer dependency NDOs by a ranked shape function (`REQ-OVN-POOL-*`). The pool rate has a non-zero floor recorded by peer governance, and removing, disabling or diverting around the pool mechanism is circumvention (§7.1). When no currency enters the settlement rail, the pool does not fire and no debt accrues. The bootstrap Nondominium NDO is HardLinked into every NDO graph and receives its share through that same pool, not through a privileged fixed trickle. Each NDO then applies its own BRA independently; the share of a contributor who cannot be reached accrues to the NDO fund (PARAM-09). Separately, at Layer 2, upstream NDOs publish Intent needs on their Layer 0 hash; a Group browses the Intents of its direct dependencies, decides to commit, and its members fulfill the Commitment in any contribution type (`REQ-OVN-INTENT-*`). PPRs go to the individual agents who fulfilled it, through their Group, never to an NDO. Layer 2 does not credit against Layer 1. Cascades proceed hop by hop, not as one universal multi-hop royalty formula. Where Unyt/smart agreements exist, settlement can automate; where Custodians hold fiat, the same splits are mandated obligations. External organizational use outside P2P, ordinary internal deployment included, remains fee-bearing (subject to de minimis and cure); research, education, personal use, improving the work and interoperability testing are carved out (§8).
