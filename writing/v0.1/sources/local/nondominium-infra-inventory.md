# Nondominium infrastructure inventory (OVN license enforcement)

Compiled 2026-11-24 from local clone `/home/sensorica/Development/nondominium` and case-study note `Principles-of-P2P/case-study/Nondominium/nondominium-economic model.md`.

## Already in code

- LICENSE.md — OVN Digital Resources v1.0 text (0.5% / 2% floors); no contribution-pie-chart file in repo
- PropertyRegime enum (Private, Commons, Collective, Pool, CommonPool, Public, Nondominium) — Layer 0; Phase B regime enforcement in evaluate_transition not wired
- GovernanceRule CRUD + RuleData (Access/Usage/Transfer/Maintenance); TransferType includes Benefit; min_affiliation fields unsigned/unenforced
- EconomicResource.custodian — operational custody, not legal OVN Custodian trust
- NdoHardLink immutable (Component | DerivedFrom | Supersedes) — structural lineage
- Contribution entries + validation + NDO/agent links; README still points to off-chain Google Form
- Agreement + BenefitClause + BeneficiaryRef (Agent or NdoComponent) — cascade data model; auto-fire on hard-link not implemented (REQ-NDO-EXT-15)
- ForkNdoModal.svelte — UX friction only; no fork→lineage→pie-chart pipeline

## Planned / documented, not coded

- Unyt monetary Agreement activation
- Affiliation ToP + Custodian agreement + Benefit Redistribution Algorithm signing
- Version DAG / ForkedFrom / R-VERS-OVN-01..03
- DigitalAsset content-addressed integrity
- Sibling Benefit-redistribution-algorithm simulator not integrated
- OvnBuilder has custodian/exchange templates; no OVN-license or pie-chart template

## Gaps vs Common Framework 0.1

No external-use registration/acceptance evidence; no P2P vs external classification gate; no license-floor settlement; no automatic upstream cascade; Framework 0.1 contextual reciprocity not in runtime (v1.0 floors are docs/economics only).
