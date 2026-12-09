# Holochain Profile: OVN License 0.1 with the Cryptographic Autonomy License 1.0

Annex to the OVN License 0.1. Working draft, not legal advice. The interaction of the two licenses described here is UNVERIFIED until reviewed by qualified counsel.

## Scope

The OVN License is general: it is designed to cover software, hardware designs, documentation, datasets, and methods, on any infrastructure (0.1 provides the Software Module only).
This profile concerns one case only: a covered artifact that is a Holochain application (hApp), such as a Nondominium Object (NDO) whose software is a hApp.
For that case it recommends offering the software under both the OVN License 0.1 and the [Cryptographic Autonomy License 1.0](https://opensource.org/license/cal-1-0) (CAL-1.0).
Nothing in this profile changes the OVN License for other artifacts.

## Why two licenses

CAL-1.0 is an OSI-approved copyleft license written for distributed and cryptographic applications.
It protects what the OVN License does not address: the user's ability to run the software independently of a third party's infrastructure, and the user's access to, and control of, their own data processed by the software.

The OVN License 0.1 protects what CAL-1.0 does not address: provenance and lineage, reciprocity through the Layer 1 pool and Layer 2 commitments, external-use terms, stewardship, and non-enclosure.

Dual licensing means offering both license texts, each governing its own domain.
The two texts stay whole: their clauses are not merged, rewritten into one another, or selectively combined.

## Which license governs what

| Concern | Governed by |
|---|---|
| Source availability, modification, distribution, and running the software as a service | CAL-1.0 |
| User data rights and independent operation | CAL-1.0 |
| Attribution, provenance, lineage, and the minimum fork kit | OVN License 0.1 |
| Layer 1 pool, its anti-circumvention and non-zero floor, Layer 2 commitments | OVN License 0.1 |
| External use, cure period, stewardship, termination | OVN License 0.1 |

Both licenses apply together: a recipient accepts the obligations of each in its domain.
They pull in the same direction on one point: CAL-1.0 keeps the software's functions reachable by its users, and the OVN License keeps the Layer 1 pool mechanism present and working in redistributed versions.

## Open question

CAL-1.0 is a copyleft license that limits additional restrictions on recipients.
Whether the OVN License's external-use terms and Layer 1 anti-circumvention count as such restrictions, and how the "both apply" reading holds in a given jurisdiction, is the question counsel must answer before a project relies on this profile.
The v2.0 analysis of the same pairing is archived in `history/v2.0/compatibility/CAL-1.0.md`.

## File setup

```
your-happ/
  LICENSE                 Dual-license notice (template below)
  LICENSE-CAL-1.0         Full text of CAL-1.0
  LICENSE-OVN-0.1.md      Full text of the OVN License 0.1
  pie-chart.json          Minimum fork kit record (spec/contribution-pie-chart.md)
```

## Dual-license notice

```
This software is offered under two licenses, both of which apply:

1. Cryptographic Autonomy License 1.0 (CAL-1.0)
   Governs source availability, distribution, user data rights,
   and independent operation.
   Full text: LICENSE-CAL-1.0

2. OVN License 0.1
   Governs provenance and lineage, reciprocity (Layer 1 pool and
   Layer 2 commitments), external use, stewardship, and non-enclosure.
   Full text: LICENSE-OVN-0.1.md
   Minimum fork kit record: pie-chart.json
```

## Machine-readable declaration

```
SPDX-License-Identifier: CAL-1.0 AND LicenseRef-OVN-0.1
```

`LicenseRef-OVN-0.1` is a custom identifier, not an SPDX-listed license (see `LICENSE.md`, header).
