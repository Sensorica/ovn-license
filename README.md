# OVN License

> [!WARNING]
> Working draft. Not legal advice. The OVN License 0.1 has not been reviewed by counsel and is not OSI-approved. Points whose legal effect is unknown are marked UNVERIFIED in the text.

The OVN License is a framework for sharing, improving, using, and economically reproducing productive resources held in commons or under a nondominium property regime.
Open licenses protect the freedom to access, study, use, modify, and redistribute shared artifacts; the OVN License extends that protection to the economic relationships that sustain them.

It has two tracks:

- **P2P economy track.** Inside a recognized P2P economic context, reciprocity runs through contribution accounting, peer governance, lineage records, commitments, and benefit redistribution.
- **External-use track.** Outside such a context, reciprocity runs through an external-use agreement whose terms peer governance sets.

Inside a P2P economy, reciprocity has two layers: an automatic currency pool to first-layer dependencies (Layer 1), and stigmergic commitments answering the needs a dependency publishes (Layer 2).

The license is general: it is designed to cover software, hardware designs, documentation, datasets, and methods, on any infrastructure; 0.1 provides the Software Module only. Nondominium is one implementation profile, not a requirement.

## What is in this repository

| Path | What it is |
|---|---|
| [`LICENSE.md`](LICENSE.md) | The license text: OVN License 0.1, Common Framework, Software Module, and the Nondominium profile, with the legal clauses retained from the v2.0 draft. |
| [`writing/v0.1/OVN-license-0.1.md`](writing/v0.1/OVN-license-0.1.md) | The readable reference text of 0.1, without the added legal clauses. It shows the intentions with less weight. |
| [`writing/v0.1/`](writing/v0.1/) | The writing set that produced 0.1: the article [`publish.md`](writing/v0.1/publish.md), research log, sources, reviews, and the record of human input. Each version gets its own folder. |
| [`annexes/`](annexes/) | The Nondominium requirements cited by Part III, and the Holochain profile (dual licensing with CAL-1.0). |
| [`spec/`](spec/) | The Contribution Pie-Chart, schema 0.2: a portable minimum fork kit record. |
| [`history/`](history/) | The earlier texts, v1.0 and the never-merged v2.0, with their changelogs, rationale, compatibility analyses, examples, and pie-chart schema 0.1. |

## Versions

Versioning restarts at **v0.1.0** with this text, following semantic versioning. Versions below 1.0 are working drafts.

Two earlier texts exist and are not part of this line:

- **v1.0**, the "OVN License for Digital Resources" with fixed percentage floors, tagged and released on GitHub. Archived in [`history/v1.0/`](history/v1.0/).
- **v2.0**, a rewrite around a Contribution Distribution Mechanism, never merged. Archived in [`history/v2.0/`](history/v2.0/). The clauses of v2.0 that the 0.1 text lacked were reviewed one by one; those retained are now in `LICENSE.md` (see [`CHANGELOG.md`](CHANGELOG.md)).

The 0.1 version number is lower than 1.0 and 2.0 on purpose: it starts a new line. To keep the old tags from colliding with a future 1.0, they will be renamed after this restart (for example `legacy-v1.0`), and the v2.0 branch will be kept as the tag `archive/v2.0`.

## How to apply the license

1. Copy `LICENSE.md` into your project root.
2. Declare it in machine-readable metadata with the custom identifier `LicenseRef-OVN-0.1` (`Cargo.toml`, `package.json`, or a REUSE header `SPDX-License-Identifier: LicenseRef-OVN-0.1`). It is not an SPDX-listed or OSI-approved identifier.
3. To accept later versions, state "OVN License 0.1 or any later version" (Common Framework §21).
4. Keep a minimum fork kit record. A `pie-chart.json` following [`spec/`](spec/) is one way, and P2P tooling can generate it.

For a Holochain application, see the [Holochain profile](annexes/holochain-profile-cal-1.0.md): it recommends offering the software under both the OVN License and the Cryptographic Autonomy License 1.0.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Legal review is the first need. Discussion of the license's direction: [issue #1](https://github.com/Sensorica/ovn-license/issues/1).
