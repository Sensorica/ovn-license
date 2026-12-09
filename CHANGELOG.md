# Changelog

Versioning restarts at v0.1.0 with the OVN License 0.1. The earlier v1.0 and v2.0 texts and their changelogs are archived in `history/`.

## [0.1.0] - Unreleased

First version of the new line: Tibi's OVN License 0.1 (Common Framework, Software Module, Nondominium implementation profile), with the v2.0 clauses retained after review on 9 December 2026.

### The base text

- `LICENSE.md` starts from `writing/v0.1/OVN-license-0.1.md`, which stays as the readable reference text.
- SPDX custom identifier `LicenseRef-OVN-0.1`.

### Retained from the v2.0 draft

- External-use carve-outs for improving the covered artifact and for interoperability testing (Common Framework §8, Software Module §6; v2.0 §6a, §6e).
- Anti-circumvention of the Layer 1 pool mechanism and a non-zero pool floor (§7.1, §11; v2.0 §5).
- Network validation as the first enforcement lever (§16; v2.0 §4b).
- Good faith and a technical safe harbor (§16; v2.0 §7a, §7d).
- Termination, reinstatement, and survival, tied to the cure period and the legal steward (§19; v2.0 §8).
- No warranty and limitation of liability, adapted to every artifact category (§20; v2.0 §9).
- Later versions of the license (§21; v2.0 §10).

### Changed from the reference text

- PARAM-09: the share of an unreachable contributor, by default to the artifact's own fund, configurable by peer governance (v2.0 §3d had a fixed rule).
- Nondominium profile, Part III §2: in Layer 2 the Group commits, most often toward its direct first-layer dependencies, and PPRs go to individual agents through their Group, never to an NDO.

### Repository

- `writing/` moved to `writing/v0.1/`, one folder per version.
- Annexes: the Nondominium REQ-OVN requirements (from Nondominium commit `fd782f5`) and a Holochain profile recommending dual licensing with CAL-1.0.
- Contribution Pie-Chart schema 0.2, rewritten as the minimum fork kit record.
- v1.0 and v2.0 files archived in `history/`.

### Not carried over from v2.0

- The Contribution Distribution Mechanism and Transactional Activity as the trigger: 0.1 uses the two tracks and two layers instead.
- The broad exclusion of non-transactional internal use: in 0.1, organizational internal use outside a P2P relationship stays external use (Tibi's choice).
- `RATIONALE.md`, the compatibility analyses, and the examples, archived in `history/v2.0/`.

### Known issues

- Every point marked UNVERIFIED in `LICENSE.md`, and the clauses added from v2.0, need legal review.
- Several added clauses go a little beyond v2.0 and need Tibi's call: termination after notice by the legal steward (v2.0 was automatic), reinstatement recorded and communicated to the legal steward, survival widened to anti-enclosure, lineage and accrued external-use payments, and network validation extended to lineage and contribution records.
- Whether the "or any later version" wording needs its own SPDX identifier is open.
- The dual-licensing reading of the Holochain profile is open (see the annex).
