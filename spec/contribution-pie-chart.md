# Contribution Pie-Chart Specification

**Schema version:** 0.2, for the OVN License 0.1
**Status:** Draft, seeking review

Schema 0.1 was written for the OVN License v1.0 and the unmerged v2.0. It is archived in `history/v1.0/spec/` and `history/v2.0/spec/`.

## What the file is

The Contribution Pie-Chart is a portable, machine-readable contribution and lineage record for an artifact covered by the OVN License 0.1.
Its canonical name is `pie-chart.json`, in the artifact's root.

The OVN License 0.1 does not require this file.
It requires that a fork keep a minimum fork kit (Software Module §10) and that a conforming P2P economy can export its evidence (Common Framework R12).
This file is one way to carry both, in a standard shape that tooling generates, so that an honest fork stays nearly free:

| Minimum fork kit item (Software Module §10) | Field |
|---|---|
| 1. License file and license identity | `license` |
| 2. Canonical identity of the upstream artifact | `artifact.canonical_id`, `lineage.upstream[].canonical_id` |
| 3. Upstream link or lineage pointer | `lineage.upstream` |
| 4. Contribution and lineage record for inherited work | `contributors`, `evidence`, `history` |

It also carries, where the artifact has them, the R12 items beyond the fork kit: first-layer dependency links (R8), the legal steward (R7), stewardship grants (R6), and settlement destinations.

Inside a P2P economy that already records all of this (for example the Nondominium profile, through its contribution records and PPRs), the file is an export of that record, not a second register to maintain by hand.
Outside any P2P network, for example in an ordinary Git repository, the file is the record.

## Top-level structure

```json
{
  "schema_version": "0.2",
  "license": { },
  "artifact": { },
  "lineage": { "upstream": [], "dependencies": [] },
  "contributors": [ ],
  "stewardship": { },
  "settlement": [ ],
  "governance": { },
  "evidence": [ ],
  "metadata": { },
  "history": [ ],
  "extensions": { }
}
```

Required: `schema_version`, `license`, `artifact`, `lineage`, `contributors`, `metadata`.
`stewardship`, `settlement`, `governance`, and `evidence` are optional in the schema and expected wherever the artifact has a legal steward, settlement rails, recorded governance, or exportable evidence.

## Fields

### `license`

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | License identifier, `LicenseRef-OVN-0.1` for this version. |
| `version` | string | yes | License version, `0.1`. |
| `module` | enum | yes | `software`, `hardware-design`, `documentation`, `dataset`, or `method`. |
| `or_later` | boolean | no | `true` when the artifact is licensed under "OVN License 0.1 or any later version" (Common Framework §21). |

### `artifact`

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Artifact name. |
| `canonical_id` | string | yes | Canonical artifact identity: a repository URL, an NDO hash, or another identifier recognized by peer governance. |
| `repository` | string | no | Where the source lives. |
| `version` | string | yes | The version this record describes. |
| `property_regime` | enum | yes | `commons` or `nondominium`. |

### `lineage`

`upstream` lists the artifacts this one was forked or derived from: `canonical_id` and `relation` (`fork` or `derived-from`) are required, `repository` and `version` are optional.
An artifact with no upstream has an empty array.

`dependencies` lists first-layer dependency links (R8): `name`, `canonical_id` and `relation` (`component`, `use`, `citation`, or `derived-from`) are required.
`rank` (an integer from 1) is the dependency's rank for the Layer 1 pool (PARAM-02, PARAM-03).
`placeholder: true` marks an external dependency placeholder whose real contributors have not yet joined (Common Framework §15).

### `contributors`

At least one entry.

| Field | Type | Required | Description |
|---|---|---|---|
| `identifier` | string | yes | Unique, stable identifier: a URL, a DID, an agent public key, or another identifier peer governance accepts. |
| `name` | string | yes | Display name. |
| `kind` | enum | yes | `person` or `organization`. Individual author links are kept even when work was logged by a group (R3). |
| `roles` | array of strings | no | Kinds of contribution. |
| `share` | number | no | Share of benefit redistribution, in percent. See the share rule below. |
| `status` | enum | no | `active` (default) or `unreachable` (PARAM-09). |
| `inherited_from` | string | no | `canonical_id` of the upstream artifact whose record this contribution comes from. |

### `stewardship`

`legal_steward` names who may initiate enforcement and receive remedies (R7): `name`, `identifier`, `designated` (date), and optionally `record`, a link to the governance decision.
`grants` points at the evidence of commons stewardship grants (R6).

### `settlement`

Settlement destinations, each with a `purpose` (`layer1-pool`, `external-use`, `benefit-redistribution`, or `fund`), a `kind` (wallet, account, custodian rail, smart agreement), and a `destination`.

### `governance`

`description` of how the artifact is governed, and optionally a `record` link, the `benefit_redistribution` rule, and the governed `parameters` keyed by their identifiers (`PARAM-01` to `PARAM-09` in the OVN License 0.1).

### `evidence`

Pointers to the evidence the record summarizes: `kind` (`contribution-export`, `ppr-export`, `signed-manifest`, `content-hash`, or `vcs-history`), `location`, and optionally `format` and `signed`.
The file points at evidence rather than copying it.

### `metadata`, `history`, `extensions`

`metadata` holds `created` and `last_updated` (ISO 8601 dates) and optionally `generated_by`, the tool that produced the file.
`history` records changes with a `date`, a `description`, and optionally a `shares_snapshot` of `{ identifier: share }`.
`extensions` is a free namespace for platform-specific fields (for example `holochain`), not validated by the core schema.

## Validation rules

A file is valid when it validates against [`contribution-pie-chart.schema.json`](contribution-pie-chart.schema.json) and meets these rules, which JSON Schema cannot express:

1. **Unique identifiers.** Every `contributors[].identifier` is unique.
2. **Share rule.** Shares are all present or all absent. When present, they sum to 100, within 0.01.
3. **Unreachable contributors stay.** A contributor marked `unreachable` keeps their entry and share; what happens to the benefit their share would receive is the governed PARAM-09 rule, recorded in `history`.
4. **No silent removal.** A recognized contributor is never removed from the file. A change of shares is recorded in `history`.
5. **Ranks are distinct.** Where `rank` is used, no two dependencies share a rank.

Shares may be absent because the OVN License 0.1 lets peer governance choose its benefit-redistribution rule: a static split is one such rule, not the only one.

## Examples

- [`examples/minimal.pie-chart.json`](examples/minimal.pie-chart.json): a single-maintainer library in an ordinary Git repository.
- [`examples/fork-with-lineage.pie-chart.json`](examples/fork-with-lineage.pie-chart.json): a fork of an NDO, with inherited contributors, ranked dependencies, a placeholder, a legal steward, settlement rails, and evidence exports.

The examples use fictional names and identifiers.
