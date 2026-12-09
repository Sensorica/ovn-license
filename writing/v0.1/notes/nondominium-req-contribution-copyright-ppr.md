# Nondominium requirements notes: signed contributions, NDO transfer, Commons Stewardship Grant

Status: Design intention only. Not implemented. Not on the current Nondominium build plan. Captured 2026-11-25 (human Entry 8) and revised same day to replace copyright-co-ownership PPR with Commons Stewardship Grant architecture (Entry 9 / research_log Source 22; publish.md legal lens).

Purpose: Future requirements and specifications backlog for Sensorica/nondominium so authorship evidence, OVN-compatible standing, and license cascade share one trail—without privatizing nondominium resources.

Related doctrine:

- OVN contribution accounting: https://ovn.world/index.php?title=Value_accounting_system
- Custodian (trust, representation, nondominium property): https://ovn.world/index.php?title=Custodian
- Legal structure (association at core; Custodian/Exchange at periphery): https://ovn.world/index.php?title=Legal_structure
- Existing PPRs (custody/participation reputation): https://ovn.world/index.php?title=Private_participation_receipt — do not overload; stewardship-grant PPR is a new category
- Nondominium TELOS: governance without ownership; anti-enclosure: https://github.com/Sensorica/nondominium

## Problem

Copyright law needs an owner or grantee for standing (Canada: Copyright Act ss.13(4), 41.23). Nondominium / OVN refuse private IP ownership of a nondominium resource. Fractional copyright co-ownership among contributors fights that model (enclosure-capable title + joinder mess).

Resolution: three layers—

1. Network fact: signed individual contributions, transferred into the NDO on acceptance.
2. Commons Stewardship Grant: written exclusive licence / enforcement-only assignment to an Enforcement Steward, with hard anti-enclosure restraints; recorded as VF Agreement + stewardship-grant PPR (acknowledgment, not co-ownership).
3. External-use contract: fee promises with determinable beneficiaries (art. 1444-style), funded into NDO/Custodian wallet → BRA.

## Legal theory (non-counsel summary)

| Layer | Object | Legal role | OVN / Nondominium fit |
| --- | --- | --- | --- |
| A | Signed Contribution + transfer | Authorship evidence; BRA/governance input | Contribution accounting; Group→NDO |
| B | Commons Stewardship Grant Agreement + stewardship-grant PPR | s.13(4) writing/signature candidate; exclusive licence or enforcement-only assignment to Steward | Custodian-as-trust; no private co-ownership; PropertyRegime::Nondominium |
| C | External-use Agreement + BeneficiaryRef | Contractual fee claims; third-party beneficiaries | Peripheral interface; Unyt/Custodian settlement |

Enforcement Steward = Custodian (fiduciary) and/or governance-named human representative of the NDO contributor association. Steward may be replaced by NDO governance. Fees/remedies never become private royalties of original authors outside BRA.

Hard gate: acceptance into a `PropertyRegime::Nondominium` NDO REQUIRES Layer B for each author of the accepted contribution set. Unsigned or grant-refusing work stays in Group space or forks under different terms.

## Requirements (draft)

### REQ-CONTRIB-SIGN-01 — Signed contributions in Group accounting

- Every contribution that may later enter an NDO MUST be signed by the individual agent who authored or performed it.
- Signature MUST bind agent identity, contribution payload (or content hash), timestamp, and Group context id.
- Unsigned or anonymized entries MUST NOT qualify as authorship evidence for standing paths.

### REQ-CONTRIB-INDIV-02 — Individual authorship links under Group-agent logging

- A Group MAY log a submission under a Valueflows context (Group) agent for venture accounting and BRA.
- When logging as Group agent, the system MUST retain individual contribution records linking to member agents.
- A Group MAY instead log solely as individuals.
- Group governance MUST expose which logging mode applies per context or submission.

### REQ-CONTRIB-XFER-03 — Transfer of contributions on NDO improvement acceptance

- On NDO acceptance, all relevant signed contribution records MUST transfer (or copy with provenance) into the NDO contribution set.
- Transfer MUST preserve: individual author links, original Group context, content/version hashes, signatures, acceptance event id.
- Rejected submissions MUST NOT merge into the canonical set; fork path MUST carry the signed bundle into a forked NDO.

### REQ-NDO-GRAPH-04 — Cross-Group contribution graph on the NDO

- Authorized agents MUST query all accepted contributions across contributing Groups.
- Results MUST support BRA, governance weight, and counsel/Custodian evidence export.

### REQ-STEWARD-GRANT-05 — Commons Stewardship Grant on acceptance (replaces co-ownership PPR)

- On successful acceptance into a Nondominium-regime NDO, each individual author of the accepted set MUST sign a Commons Stewardship Grant Agreement before the contribution is canonical.
- Agreement MUST: (a) place the contribution under the irrevocable OVN License / commons terms of the NDO; (b) grant exclusive licence or limited enforcement-only assignment to the designated Enforcement Steward; (c) restrain the Steward from proprietary relicensing; (d) route fees/remedies to NDO or Custodian wallet for BRA; (e) allow Steward replacement by NDO governance.
- Encode as ValueFlows Agreement with BenefitClause / BeneficiaryRef as needed.
- Issue a stewardship-grant PPR (new category) as bilateral acknowledgment of the grant—NOT a co-ownership title; NOT a custody/participation PPR.
- Payload SHOULD include: NDO id, version/content hash, author agent, grant terms version hash, Steward designation (Custodian agent and/or Representation role), license module version, timestamp, signatures.
- Counsel MUST review electronic writing/signature under Copyright Act s.13(4) and provincial e-commerce statutes before treating as standing-bearing.
- `PropertyRegime::Nondominium` validation MUST reject grants or GovernanceRule updates that would assign private ownership of the resource.

### REQ-STEWARD-06 — Enforcement Steward and representation

- Enforcement Steward MUST be one or both of: (1) Custodian under Custodian Agreement; (2) human agent with RepresentationConferred by NDO governance.
- Spec MUST separate: (a) initiate enforcement; (b) hold representation / standing; (c) receive funds in NDO/Custodian wallet.
- Stewardship Grant terms MUST authorize the Steward role as filled over time (not only a single named natural person frozen at grant time), subject to governance replacement rules.

### REQ-LEGAL-EXPORT-07 — Evidence export

- Export counsel-ready package: signed contributions, transfer/acceptance events, Stewardship Grant Agreements, stewardship-grant PPRs, RepresentationConferred / Custodian linkage, license/version ids.
- Mark private chain vs shareable DHT vs off-band Custodian archive.

### REQ-FORK-08 — Fork carries grants and lineage

- Fork of a Nondominium-regime NDO MUST inherit OVN License terms, contribution graph, and Stewardship Grant lineage (re-issue or point-to-parent—open design choice; default: point-to-parent for prior grants; new grants for new contributions).
- Fork MUST NOT allow dropping Layer B restraints to privatize prior commons contributions.

## Non-goals

- Private copyright co-ownership among contributors as the standing mechanism.
- Replacing Custodian or Exchange firm peripheral roles.
- Claiming Canadian courtroom standing without counsel review.
- Collapsing economic Group BRA into copyright assignment.
- Using existing custody/participation PPRs as copyright instruments.

## Spec sketch (interfaces)

1. `ContributionSigned` — individual agent, Group context, payload hash, signature.
2. `ImprovementSubmitted` — Group → NDO, ContributionSigned set, logging mode (GroupAgent | Individuals).
3. `ImprovementAccepted` / `ImprovementRejected` — NDO governance outcome.
4. `ContributionTransferredToNdo` — signed set into NDO graph with provenance.
5. `CommonsStewardshipGrant` — Agreement entry; terms hash; Steward designation; anti-enclosure clauses.
6. `StewardshipGrantPprIssued` — bilateral acknowledgment receipt (new PPR category).
7. `RepresentationConferred` / Custodian linkage — courtroom actor; MUST reference grant terms authors accepted.
8. Validation: Nondominium regime rejects private-ownership assignment paths.

## Acceptance criteria (future)

- Demo: two Groups contribute to one NDO; both logging modes; NDO query returns all authors; acceptance requires Stewardship Grants; stewardship-grant PPRs issue; export package generated; fee path lands in NDO/Custodian wallet.
- Negative demos: unsigned contribution cannot become canonical on Nondominium NDO; grant that assigns private ownership is rejected; custody PPR cannot substitute for Stewardship Grant.
- Counsel memo on electronic writing/signature, exclusive-licence form, Custodian as exclusive licensee, and joinder (UNVERIFIED until then).

## Open questions for counsel and builders

1. Exclusive licence to Custodian vs to named representative vs dual designation—preferred Canadian form?
2. Does Holochain private entry + agent signature meet “writing” and “signed” for s.13(4) in Quebec and common-law provinces?
3. Employee/contractor works (s.13(3)) when the contributing agent is not first owner?
4. Minimum process to replace Steward without re-collecting every historical grant.
5. Fork: re-issue grants vs point-to-parent for prior Stewardship Grants?
6. Interaction with Drive About Licensing external-use fee account language.
