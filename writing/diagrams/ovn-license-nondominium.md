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

Rendered image: [`ovn-license-nondominium.png`](./ovn-license-nondominium.png)

---

## Diagram 1 — Three lenses + standing stack (A–B–C)

```mermaid
flowchart TB
  subgraph legal ["Legal lens — standing architecture"]
    direction TB
    LA["Layer A — Network fact<br/>Signed authorship in Group logs<br/>Transfer into NDO on acceptance<br/>Individual author links retained"]
    LB["Layer B — Commons Stewardship Grant<br/>Agreement + stewardship-grant PPR<br/>Exclusive licence / enforcement-only assignment<br/>Enforcement Steward: Custodian and/or named representative"]
    LC["Layer C — External-use contract<br/>Sector-blind org use outside P2P = fees<br/>Carve-outs: research · education · personal<br/>De minimis + 30-day cure<br/>Assent evidence · fees to NDO/Custodian wallet"]
    LA -.-> LB
    LB -.-> LC
  end

  subgraph economic ["Economic lens — two-layer reciprocity"]
    direction TB
    SPLIT["Group ≠ NDO<br/>Group = economic context · NDO = covered resource"]
    GRP["Group receives tangible benefit<br/>wallet / Custodian fiat"]
    L1["Layer 1 — Automatic currency pool<br/>X% of gross inflows before redistribution<br/>Shape-function split to first-layer dep NDOs<br/>Nondominium NDO always in graph HardLink"]
    L2["Layer 2 — Stigmergic commitments<br/>Upstream Intents on Layer 0 hash<br/>Any contribution type equal · VF cycle + PPR"]
    NBRA["NDO BRA — received share<br/>contributors agents / Groups · optional NDO fund<br/>further cascade to dependency NDOs"]
    NOTES["License fee ≠ contribution<br/>Sponsor ≠ Contributor<br/>Protocol NDO = universal dep not fixed trickle<br/>SPDX: LicenseRef-OVN-0.1<br/>Honest fork ≈ minimum fork kit"]
    SPLIT --> GRP
    GRP -.-> L1
    L1 -.-> NBRA
    L1 -.-> L2
    NBRA --- NOTES
  end

  subgraph infra ["Infrastructure lens — Nondominium substrate"]
    direction TB
    IMPL["Implemented<br/>Groups · PropertyRegime · GovernanceRule<br/>NdoHardLink · Contribution · Agreement / BenefitClause<br/>Operational custody · custody PPRs"]
    PLAN["Planned code / REQs documented<br/>Layer 1 pool + Unyt formula · Layer 2 Intents<br/>Group BRA + NDO BRA · Unyt / Custodian rails<br/>Stewardship grant · external-use attestation<br/>carve-outs · de minimis · cure<br/>Evidence export / minimum fork kit<br/>SPDX LicenseRef-OVN-0.1 · Placeholder NDOs"]
    IMPL -.-> PLAN
  end

  LA -.->|feeds BRA / evidence| NBRA
  LB -.->|requires grant path| PLAN
  L1 -.->|needs lineage graph| IMPL
  LC -.->|settlement destination| NBRA
```

---

## Diagram 2 — Dual BRA + two-layer reciprocity (Group → NDO → agents)

```mermaid
flowchart LR
  subgraph venture ["Group — economic context"]
    ACT["Economic activity<br/>cites / uses NDOs"]
    BEN["Benefit receipt<br/>currency into Group wallet"]
    GREST["Remainder under<br/>Group governance"]
    ACT --> BEN
  end

  subgraph hop1 ["Layer 1 — automatic pool first hop"]
    DEP1["Dependency NDO A wallet"]
    DEP2["Dependency NDO B wallet"]
    PROTO["Nondominium protocol NDO<br/>universal first-layer dep<br/>HardLink · ranked in pool like any NDO"]
  end

  subgraph layer2 ["Layer 2 — stigmergic optional"]
    INTENT["Upstream Intent needs<br/>work · docs · currency-above-floor"]
    COMMIT["Commitment → Event → Claim + PPR"]
  end

  subgraph ndo ["NDO — covered resource BRA"]
    NSPLIT["NDO BRA under NDO governance"]
    AGENT["Individual agents<br/>personal wallets"]
    GCTX["Group context agents<br/>Group wallet / Custodian"]
    NFUND["Optional NDO fund<br/>maintenance / legal"]
    CASCADE["Further cascade<br/>to that NDO's first-layer deps"]
  end

  BEN -.->|"Layer 1 pool X%"| DEP1
  BEN -.->|"Layer 1 pool X%"| DEP2
  BEN -.->|"Layer 1 pool share"| PROTO
  BEN --> GREST
  DEP1 -.-> NSPLIT
  DEP2 -.-> NSPLIT
  PROTO -.-> NSPLIT
  DEP1 -.-> INTENT
  INTENT -.-> COMMIT
  NSPLIT -.-> AGENT
  NSPLIT -.-> GCTX
  NSPLIT -.-> NFUND
  NSPLIT -.-> CASCADE
```

**Flow notes (`publish.md` Economic lens + Source 26).** Tangible benefits are generated in Groups. The license hooks redistribution so a Layer 1 upstream pool (X% of gross inflows, Tier B network parameter) is set aside before the Group redistributes what remains; the pool is split among first-layer dependency NDOs by a ranked shape function (`REQ-OVN-POOL-*`). The bootstrap Nondominium NDO is HardLinked into every NDO graph and receives its share through that same pool — not a privileged fixed trickle. Each NDO then applies its own BRA independently. Separately, Layer 2 lets upstream NDOs post Intent needs; downstream actors may commit and fulfill in any contribution type (`REQ-OVN-INTENT-*`); Layer 2 does not credit against Layer 1. Cascades proceed hop by hop—not as one universal multi-hop royalty formula. Where Unyt/smart agreements exist, settlement can automate; where Custodians hold fiat, the same splits are mandated obligations. External organizational use outside P2P remains fee-bearing (subject to de minimis and cure); research, education, and personal use are carved out.
