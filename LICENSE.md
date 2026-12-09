# OVN License 0.1

Common Framework and Software Module

Working draft for P2P economic contexts

Status: conceptual working draft. Not legal advice. Courtroom enforceability, association standing, electronic signature sufficiency, and jurisdiction-specific contract effects remain UNVERIFIED until reviewed by qualified counsel.

SPDX short identifier: `LicenseRef-OVN-0.1`

This identifier is intended for machine-readable metadata in repositories and packages (for example `Cargo.toml`, `package.json`, and REUSE / `SPDX-License-Identifier` headers). It is a custom `LicenseRef` identifier. It is not yet an entry on the SPDX License List and must not be represented as an SPDX-listed or OSI-approved license solely by virtue of this short form.

This draft abstracts the OVN License for any peer-to-peer economic context. Nondominium is included as one implementation profile, not as a required infrastructure. Other P2P economies may implement the same behaviors with Holochain, blockchain, federated ledgers, conventional databases with strong signatures, or hybrid institutional arrangements.

## Part I — Common Framework — Version 0.1

### 1. Purpose and Principles

The OVN License establishes a framework for sharing, improving, using, and economically reproducing productive resources held in commons or under a nondominium property regime.

Conventional open licenses protect freedoms to access, study, use, modify, and redistribute shared artifacts. The OVN License extends that protection to the economic relationships that sustain the production and reproduction of those artifacts.

The license has two tracks:

- P2P economy track: within a recognized P2P economic context, reciprocity is coordinated through contribution accounting, peer governance, lineage records, commitments, fulfillment, and benefit redistribution.
- External-use track: outside a recognized P2P economic context, reciprocity is established through an external-use agreement, including registration, acceptance evidence, and monetary or other terms determined through peer governance.

The goal is not to block experimentation, commercial activity, public-sector use, solidarity-sector use, or independent forks. The goal is to prevent enclosure and persistent extraction from shared productive resources without contributing to the capacity that maintains them.

The OVN License is based on these principles:

1. Openness and reuse. Covered artifacts may be accessed, used, studied, modified, improved, and redistributed under this framework and the applicable resource-specific module.
2. Reciprocity. Use of shared productive resources creates an obligation to reciprocate toward the resources and productive relationships on which the use depends. Reciprocity is not necessarily monetary.
3. Provenance and lineage. The productive history of a shared artifact, including contributors, improvements, dependencies, forks, and accepted transfers, must remain visible and portable.
4. Commons reproduction. Economic benefits received by a shared resource are governed and redistributed to sustain its productive capacity and its upstream dependencies.
5. Autonomy and forkability. Forks and autonomous networks remain legitimate. The original maintainers do not gain permanent control over all future development.
6. Non-enclosure. No user may use this license to claim exclusive control over the original shared artifact, erase its lineage, or prevent legitimate reuse and independent development.
7. Contextual governance. Parameters, terms, acceptance procedures, and benefit redistribution rules are determined by peer governance, not by a universal valuation of the artifact.

### 2. Scope and Applicability

This Common Framework applies to informational and intellectual artifacts intentionally placed under this license and under a shared property regime such as commons or nondominium.

Covered artifacts may include:

- Software, applications, libraries, modules, scripts, build systems, and deployment specifications.
- Hardware designs, schematics, CAD files, technical specifications, and manufacturing documentation.
- Documentation, manuals, technical reports, datasets, methods, procedures, protocols, and other informational artifacts.

The applicable resource-specific module defines additional conditions for each category. This document includes the Software Module. Hardware-design modules and other resource-specific modules are deferred unless explicitly provided.

This license does not apply to physical equipment, tools, facilities, consumables, or other material resources as such. Economic and governance relationships involving those resources are handled by the relevant P2P economy’s resource-governance mechanisms. Informational artifacts describing those resources may still be covered.

Representation of a resource in a P2P system does not automatically place it under this license. Covered status must be explicit and queryable: license identity, module, version, property regime, and canonical artifact identity must be identifiable through the relevant governance or infrastructure.

### 3. Definitions

Artifact means an informational or intellectual resource covered by this license, including its associated files, documentation, designated versions, and canonical records.

Covered artifact means an artifact intentionally placed under this Common Framework and an applicable resource-specific module.

Economic context means a project, venture, group, production process, work context, or other organized setting in which agents coordinate work, use resources, and generate benefits.

Agent means an individual or organizational participant capable of taking actions, signing records, receiving benefits, holding responsibilities, or participating in governance.

Contributor means an agent whose contribution to a covered artifact has been recorded, validated, and recognized through the applicable contribution-accounting and peer-governance processes.

Contribution means a recognized input to a productive value stream. Contributions may include development, maintenance, documentation, testing, design, coordination, infrastructure, care work, funding recognized as contribution by governance, or other forms accepted by the relevant P2P economy. A license payment alone is not a contribution.

P2P economic network means a network whose participants coordinate productive and economic relationships through peer-to-peer principles, contribution accounting, shared governance, and reciprocal benefit redistribution.

Recognized P2P economic relationship means a relationship accepted by the relevant peer governance as participating in the covered artifact’s economic context or lineage.

External user means an individual or organization using a covered artifact without participating in a recognized P2P economic relationship with the artifact’s canonical context or peer-governed resource.

External-use agreement means a contract or equivalent accepted instrument by which an external user is authorized to use a covered artifact under terms set by peer governance.

Lineage means the recorded relationships between an artifact and its ancestors, derivatives, forks, improvements, dependencies, citations, integrations, and associated artifacts.

Dependency link means a durable first-layer citation, use, component, derived-from, or other lineage relation from an economic context or covered artifact to an upstream covered artifact.

Canonical artifact means the peer-governed reference artifact used to identify provenance, lineage, contribution history, version identity, license terms, and recognized governance state. Canonical status does not create permanent control over legitimate forks.

Benefit-redistribution rule means a peer-governed algorithm, agreement, policy, or smart agreement that determines how received benefits are allocated among contributors, funds, dependencies, and other legitimate recipients.

Settlement rail means a wallet, account, smart contract, custodial fiat channel, or other mechanism that can receive and dispatch value.

Commons stewardship grant means a signed grant by which an author places an accepted contribution under the relevant commons license terms and grants a purpose-limited enforcement right, exclusive licence, or enforcement-only assignment to a legal steward, subject to anti-enclosure restraints and peer-governed fee sinks.

Legal steward means a fiduciary organization, custodian, association representative, or governance-named natural person authorized to initiate enforcement, hold standing where legally possible, and receive funds for the commons. The exact legal effect is jurisdiction-specific and UNVERIFIED until counsel review.

Resource-specific module means provisions adapting this Common Framework to a category of artifact, such as software, hardware designs, documentation, or methods.

### 4. Rights Granted

Subject to this Common Framework and the applicable resource-specific module, users receive non-exclusive rights to:

- Access and reproduce the covered artifact.
- Use the covered artifact for productive and lawful purposes.
- Study and inspect the artifact.
- Modify, improve, and adapt the artifact.
- Create derivative works and independent forks.
- Redistribute the artifact and authorized derivatives.
- Combine the artifact with other resources, systems, and economic contexts.

No user acquires exclusive ownership or control over the original covered artifact merely by exercising these rights.

### 5. Provenance, Lineage, and Canonical Artifacts

Users must preserve attribution, provenance, lineage, license identity, and canonical artifact information in a form appropriate to the artifact type.

Forks, derivatives, integrations, and redistributions must retain the lineage information required by peer governance and the applicable module. They must not misrepresent themselves as the canonical artifact unless recognized as such by the relevant peer governance.

The relevant P2P economy may certify canonical artifacts through signed manifests, content hashes, version histories, dependency records, contributor signatures, governance records, or other reliable evidence.

Certification proves only what it records. A content hash can show that a file matches a version; it does not by itself establish who created, accepted, governed, or legally authorized that artifact.

### 6. Reciprocity Within P2P Economic Networks

Use of a covered artifact inside a recognized P2P economic relationship requires reciprocity toward the artifact and its upstream dependencies.

The nature, extent, and form of reciprocity are determined by peer governance. This framework does not impose a universal royalty, fixed percentage, or universal economic valuation of every artifact.

Reciprocity may include:

- Monetary allocations.
- Development, improvement, maintenance, or repair work.
- Documentation, translation, training, or knowledge transfer.
- Testing, quality assurance, security work, or compatibility work.
- Infrastructure, hosting, operational support, or tooling.
- Other commitments and fulfilled contributions recognized by peer governance.

Allocations should flow to the relevant shared resource or its peer-governed economic structure, not directly to arbitrarily selected individual upstream contributors. The receiving resource’s own benefit-redistribution rule determines subsequent allocations.

### 7. Reciprocity Architecture

The framework distinguishes two complementary layers.

#### 7.1 Layer 1 — Automatic Currency Pool

When currency or currency-denominated benefit enters the settlement rail of a covered artifact or economic context, a peer-governed upstream pool may be set aside before contributor redistribution, fund retention, or other local benefit allocation.

The pool is distributed to first-layer dependency artifacts or their settlement rails according to a peer-governed formula. The formula may use dependency ranking, shape functions, weights, or other mechanisms chosen by governance.

The pool rate, shape menu, default shape, and ranking process are governance parameters. They should not be hard-coded as immutable license constants unless the adopting P2P economy explicitly chooses that design.

Zero-income periods do not create a debt ledger by default. If no currency enters the relevant settlement rail, the automatic pool does not fire. A P2P economy may define a different rule through governance, but that is not required by this framework.

Anti-circumvention. Where a covered artifact or economic context implements the Layer 1 pool through code, a smart agreement, a validation rule, a settlement-rail configuration, or another mechanism (the pool mechanism), anyone who distributes, deploys, hosts, or operates that artifact or context must not:

- Remove or omit the pool mechanism from the artifact or from any modified version they distribute.
- Disable it or render it inoperative, whether through code changes, configuration, environment variables, runtime flags, or any other means.
- Create, distribute, or use any software, patch, configuration, or process whose purpose or effect is to avoid or reduce its operation.
- Enter into any agreement with a recipient that waives or limits these obligations, except as the good-faith and technical safe-harbor provisions of §16 allow.

Non-zero floor. Pool parameters may be changed only through the peer governance of the covered artifact or economic context, and the changed parameters must continue to allocate to first-layer dependencies. The pool rate must not be set to zero, to a value so low as to be functionally equivalent to zero, or below the minimum recorded by peer governance for the covered artifact (see PARAM-01).

Diverting currency-denominated benefit away from the settlement rail in order to avoid the pool is circumvention under this section.

Where no pool mechanism is implemented, these anti-circumvention obligations do not apply; the Layer 1 provisions then express the intended reciprocity until a mechanism is added.

#### 7.2 Layer 2 — Stigmergic Commitments

Covered artifacts and their peer-governed contexts may publish needs, intents, requests, maintenance priorities, documentation gaps, development goals, or other requirements as public signals.

Any compatible agent or economic context may respond by making a commitment, fulfilling it, and having fulfillment recorded and validated through the applicable economic mechanism.

Layer 2 treats contribution types symmetrically. Currency above the Layer 1 floor, software work, documentation, testing, integration, mentoring, infrastructure support, and other accepted forms can all fulfill needs if peer governance recognizes them.

Layer 2 is voluntary unless an accepted commitment is made. Once a commitment is made, failure to fulfill may affect reputation, future governance access, or other peer-governed consequences.

Layer 1 and Layer 2 are structurally independent. In-kind fulfillment under Layer 2 does not substitute for or credit against the Layer 1 currency pool unless a P2P economy explicitly creates such a rule, and doing so is not recommended as a default because it weakens the baseline reproduction floor.

### 8. External Use

An external user must obtain authorization through an external-use agreement before exercising rights that the applicable module or external-use policy reserves for authorized external use.

The external-use agreement should identify:

- The external user and, where applicable, the authorized representative.
- The covered artifact, version, module, and canonical identity.
- The accepted terms and their version.
- The fee schedule or other external-use conditions.
- The payment destination or settlement rail.
- Improvement-sharing obligations.
- Evidence of assent and timestamp.

Carve-outs from external-use fee and registration obligations. Unless peer governance expressly narrows these carve-outs in recorded terms for a covered artifact, the following uses do not by themselves require an external-use agreement or external-use fee:

- Research use.
- Education and teaching use.
- Personal, non-commercial use by a natural person.
- Improvement of the covered artifact itself: using, modifying, testing, debugging, or documenting it in order to improve it, including such work funded by grants, donations, or volunteer labour.
- Interoperability testing: using the covered artifact to test compatibility, interoperability, or integration with other systems, provided the testing does not itself generate economic benefit from the covered artifact.

Organizational use outside a recognized P2P economic relationship — including non-transactional internal deployment by private, public, or solidarity-sector organizations — remains external use and is subject to external-use agreement and fee obligations, subject to any de minimis threshold and cure period. External-use terms are not fundamentally differentiated by sector. The improvement and interoperability carve-outs above apply to organizations as well as to natural persons; ordinary internal deployment does not become either of them.

These carve-outs do not waive attribution, provenance, lineage, anti-enclosure, or minimum fork-kit obligations. They lower risk for individual research, teaching, personal good-faith uses, and work that improves the commons; they do not authorize enclosure, lineage erasure, or fee-free organizational free-riding.

De minimis threshold. Peer governance may set a de minimis threshold below which otherwise fee-triggering external use does not require payment. The existence and amount of any de minimis threshold are governed parameters. A default hypothesis is a low annual or per-period threshold sufficient to spare trivial commercial experiments without exempting sustained extraction. See PARAM-07.

Cure period. Where an external user or fork maintainer is notified of an alleged failure to comply with external-use, fee, registration, or inherited-lineage obligations that are curable by agreement, payment, disclosure, or restoration of the minimum fork kit, the notified party should have at least thirty (30) days from effective notice to cure before formal enforcement is initiated, unless the conduct is willful enclosure, falsification of lineage, or other bad-faith evasion. Cure makes good faith visible; it does not excuse refusal to cure. See PARAM-08.

External-use fees are license payments, not contributions. Payment alone does not create contributor status, governance rights, or benefit-share entitlement.

External-use terms are not fundamentally differentiated by public, private, or solidarity sector. Peer governance may consider context when setting terms, but the basic distinction is whether the user participates in a recognized P2P economic relationship.

External users may become contributors by contributing useful work or resources under normal contribution-recognition processes.

An external user does not acquire authority to create a separate external-use fee regime for a fork or derivative that inherits the canonical artifact’s economic lineage.

### 9. Improvements, Acceptance, and Stewardship Grants

Improvements to a covered artifact should be submitted to the canonical artifact or its peer-governed context through the relevant procedure.

Peer governance may accept, reject, request changes, or leave improvements outside the canonical artifact. Rejected improvements may still be developed in a fork, subject to lineage and inheritance rules.

Acceptance into a non-enclosable covered artifact should require:

- Signed contribution records sufficient to identify authorship and provenance.
- Transfer or association of relevant contribution records into the artifact’s contribution set.
- Commons stewardship grants by the relevant authors, where legal standing or enforcement is intended.
- Governance records identifying the current legal steward and settlement destination.

Private copyright co-ownership among contributors is not the recommended standing mechanism for nondominium or non-enclosable artifacts. The preferred structure is signed authorship evidence plus a purpose-limited commons stewardship grant to a legal steward, with anti-enclosure restraints and peer-governed fee sinks. Legal effect remains UNVERIFIED until counsel review.

### 10. Forks, Derivatives, and Autonomous Networks

Users may create independent forks and derivatives under the applicable license conditions.

Preserving inherited lineage is an anti-enclosure requirement, not a restriction on the right to fork.

Forks and derivatives must preserve required attribution, provenance, license identity, and lineage information, including inherited economic relationships where those are defined by the relevant P2P architecture.

A fork may develop into an autonomous P2P network. Its autonomy does not permit it to erase inherited lineage, privatize prior commons contributions, or bypass external-use obligations inherited from the canonical artifact.

The originating contributors or network do not gain permanent control over autonomous forks merely by virtue of their original contribution.

### 11. Prevention of Enclosure

Users must not use rights granted under this license to enclose the covered artifact or its productive history.

In particular, users must not:

- Claim exclusive ownership over the original covered artifact.
- Remove, falsify, or conceal required attribution, provenance, or lineage.
- Misrepresent a derivative as the canonical artifact.
- Impose restrictions that prevent others from exercising the rights granted by this license.
- Use contractual or technical arrangements to create unnecessary dependence on a particular provider.
- Conceal economic benefits while avoiding applicable reciprocity obligations.
- Use forks or derivatives to establish a separate external-use regime that bypasses inherited lineage.
- Remove, disable, or bypass a Layer 1 pool mechanism, contrary to §7.1.

Commercial services, hosting, integration, support, and other value-added activities are not prohibited merely because they generate revenue. The relevant distinction is whether they support or enclose the commons.

### 12. Governance

Peer governance determines matters assigned to it under this license, including:

- Recognition of contributors.
- Canonical artifact identity.
- Acceptance or rejection of improvements.
- External-use terms.
- Benefit-redistribution rules.
- Reciprocity parameters.
- Legal steward designation and replacement.
- Fork recognition, lineage disputes, and evidence export.

Governance access and voting or decision weight are determined by the relevant P2P economy. The OVN model commonly relates governance access to contribution history and benefit-redistribution mechanisms, but this framework does not require one governance algorithm.

Changes to fee schedules, benefit-redistribution rules, pool rates, shape functions, steward designations, and other parameters must be recorded and made accessible. Changes must not silently alter previously accepted external-use agreements.

### 13. Minimum Operability Requirements

For the OVN License to function as more than aspirational text, a P2P economy should provide the following minimum capabilities.

R1 — Explicit license and property-regime binding. Each covered artifact must carry a queryable license identity, module, version, property regime, and canonical identity. License identity SHOULD include the SPDX short identifier `LicenseRef-OVN-0.1` where machine-readable metadata is used.

R2 — Agent identity and signatures. Participants must be able to sign contribution records, stewardship grants, acceptances, commitments, and external-use agreements.

R3 — Contribution accounting with individual authorship links. Contributions may be logged by groups or organizational contexts, but individual author links must be retained for work entering a covered artifact.

R4 — Separation of economic context and covered artifact. Work organization and venture benefit distribution must be distinguishable from artifact governance and artifact benefit distribution.

R5 — Improvement submission and acceptance. Improvements from an economic context must be accepted or rejected by the covered artifact’s peer governance before becoming canonical.

R6 — Commons stewardship grant. Acceptance into a non-enclosable artifact should require a grant that places the contribution under license terms and confers a purpose-limited enforcement right on a legal steward.

R7 — Legal steward record. The system must identify who can initiate enforcement, who may hold standing where law permits, and where funds or remedies are received.

R8 — First-layer dependency links. Use, citation, component, or derived-from relationships must be recorded so reciprocity has a graph.

R9 — Benefit redistribution. Benefits received by an economic context should allocate to first-layer dependencies before local redistribution, and benefits received by a covered artifact should flow through that artifact’s own benefit-redistribution rule.

R10 — P2P vs external-use classification. The system must distinguish recognized P2P use from external use and retain evidence of external-use assent.

R11 — Fork inheritance. Forks must preserve license identity, lineage, and stewardship restraints for inherited contributions. See Software Module §10 minimum fork kit.

R12 — Evidence export. The system must export signed contributions, transfers, stewardship grants, legal steward designations, license/version identifiers, lineage, and settlement destinations. Upstream evidence exports should be sufficient for the Software Module minimum fork kit.

### 14. Open Experimental Parameters

The following parameters are hypotheses and should remain governed, not silently hard-coded.

PARAM-01 — upstream pool rate. Fraction of gross currency inflows allocated to first-layer dependencies. Initial hypotheses may be low, for example 1–3 percent, but the proper value is empirical and governance-dependent. Peer governance records a minimum rate for the covered artifact; the rate may not be zero or functionally equivalent to zero (§7.1).

PARAM-02 — default distribution shape. Default split among ranked dependencies, for example a Zipf-like shape. Different economies may prefer cooperative, natural, or keystone profiles.

PARAM-03 — shape parameters. Numerical parameters defining the curve used to distribute the upstream pool.

PARAM-04 — commitment grace period. Time after a due date before non-fulfillment affects reputation or creates a breach record.

PARAM-05 — intent-publication authority. Who may publish needs or intents on behalf of a covered artifact.

PARAM-06 — unclaimed placeholder-flow behavior. What happens when benefits flow to a placeholder artifact whose real contributors have not yet joined or claimed it.

PARAM-07 — external-use de minimis threshold. Amount or activity level below which otherwise fee-triggering external use does not require payment. Should remain low enough to spare trivial experiments and high enough not to shelter sustained extraction.

PARAM-08 — external-use and lineage cure period. Default hypothesis: thirty (30) days from effective notice for curable failures, excluding willful enclosure, falsification of lineage, or other bad-faith evasion.

PARAM-09: unreachable contributor share. What happens to the benefit share of a recognized contributor who cannot be reached after a documented good-faith effort over a governed period (one hypothesis: ninety (90) days). Default hypothesis: the share accrues to the covered artifact’s own fund until the contributor is reached again (amounts already accrued stay with the fund unless peer governance decides otherwise), while the contributor’s identity and prior share remain in the contribution history. The economics are complex enough that peer governance should configure this rule rather than inherit a fixed one.

### 15. External Dependency Placeholders

A P2P economy may allow participants to instantiate placeholder records for external open-source or commons projects they depend on.

The placeholder creates an economic anchor and invitation path. It must not treat the instantiator as a contributor to the external project. The contributor set begins empty until real maintainers or authors join and are recognized through an appropriate verification process.

Placeholder records can help route reciprocity toward projects outside the network and invite their maintainers into the P2P economy. Verification should be designed to prevent impostors from claiming flows intended for the real developers.

Behavior for funds or commitments directed to unclaimed placeholders is an open experimental parameter and should be governed explicitly.

### 16. Enforcement and Evidence

The practical weight against dishonest forks and lineage erasure does not rest on making honest compliance costly. It rests on four levers. The first depends on architecture and is optional; the other three are required by this framework:

1. Network validation: where the P2P economy runs on a distributed network, its validation rules may reject records or transactions that remove required lineage, disable a Layer 1 pool mechanism, or falsify contribution records. A node that does so produces data incompatible with the network and so forms a separate, incompatible fork. This framework does not require any specific network architecture, and this lever imposes no obligation beyond those stated elsewhere.
2. Evidence — content hashes, signed manifests, contribution and lineage records, and R12 evidence exports that make erasure detectable by comparison with upstream records.
3. Legal steward — R7 identification of who may initiate enforcement, hold standing where law permits, and receive funds or remedies.
4. Inherited obligations — forks and derivatives may not bypass external-use regimes, settlement destinations, or stewardship restraints inherited from the upstream covered artifact.

Good faith. A party that makes a good-faith effort to comply with this license is not in violation by reason of unintentional errors, technical failures, or reasonable differences in interpreting its terms.

Technical safe harbor. A technical failure of a Layer 1 pool mechanism or its settlement rail (such as a software bug, network outage, or configuration error) that temporarily prevents allocation is not by itself a violation of §7.1 or §11, provided the responsible party makes a good-faith effort to correct the failure within a reasonable time.

Affiliates, contributors, or stewards may identify, document, and initiate procedures addressing suspected violations. For curable failures, notice and the cure period in §8 should ordinarily precede formal enforcement. Formal legal action must be undertaken only by persons or entities authorized under applicable law and governance. This may include a custodian, fiduciary organization, exclusive licensee, enforcement-only assignee, governance-named representative, or other legal steward. The proper structure is jurisdiction-specific and UNVERIFIED until counsel review.

External-use agreements must retain evidence of acceptance by an authorized representative of the external user and identify the artifact, version, terms, and payment destination.

Reliable technical records, including signed manifests, contribution logs, content hashes, governance records, lineage graphs, and settlement records, may support enforcement and dispute resolution. Upstream R12 evidence exports are the preferred baseline for comparison when a fork is alleged to have erased lineage.

When a fork appears to erase lineage, an affiliate should collect and preserve, where available:

- The alleged fork’s published license file, notices, and claimed identity.
- Any missing or altered attribution, upstream link, contribution record, or evidence package relative to the Software Module minimum fork kit.
- Upstream canonical identity, version, content hashes, and signed manifests for the inherited work.
- The upstream R12 evidence export or equivalent contribution-accounting / provenance package.
- The current legal steward designation and settlement destination for the upstream covered artifact (R7).
- Evidence that the fork or its users are exercising rights while bypassing inherited external-use obligations, fee sinks, or stewardship restraints.
- Dates, URLs, repository states, and other reproducible observations sufficient for later comparison.

Collection by an affiliate is documentation and escalation support. It does not by itself authorize formal legal action.

### 17. Relationship With Resource-Specific Modules

This Common Framework must be read with the applicable resource-specific module.

Modules adapt the framework to particular artifact categories. A module may clarify legal and technical details for software, hardware designs, documentation, datasets, or methods. No module may silently remove the fundamental principles of provenance, reciprocity, forkability, and non-enclosure.

### 18. Legal Interpretation and Limitations

This license is intended to establish a framework for sharing and economically reproducing productive commons within and beyond P2P economies.

It does not claim rights over activities or materials outside the rights of the licensor or outside the legal scope of the relevant intellectual property, contract, association, or other legal regime.

If a provision is unenforceable under applicable law, it should be interpreted or treated according to that law without automatically invalidating the rest of the framework, to the extent permitted.

### 19. Termination, Reinstatement, and Survival

Suspension for curable failures. When a party fails to comply with external-use, fee, registration, inherited-lineage, or Layer 1 anti-circumvention obligations, and does not cure within the cure period after effective notice under §8, its rights under this license are suspended. They are reinstated automatically once the failure is cured and the party has acted in good faith.

Termination. Rights under this license terminate when a party willfully encloses the covered artifact, falsifies lineage or contribution records, willfully circumvents a Layer 1 pool mechanism contrary to §7.1, or otherwise evades its obligations in bad faith, and the legal steward or another party authorized under §16 has given effective notice. Such conduct is not entitled to the cure period, though peer governance may still accept a cure.

Reinstatement. Terminated rights may be reinstated by the peer governance of the covered artifact upon a showing that the violation has been cured and that reasonable restitution has been made for value that should have flowed under Layer 1, external-use terms, or other applicable obligations during the violation. Reinstatement is recorded and communicated to the legal steward.

Survival. Anti-enclosure, lineage, and Layer 1 anti-circumvention obligations, and payment obligations already accrued under external-use agreements, survive suspension or termination. Termination does not retroactively authorize conduct that occurred during the violation.

### 20. No Warranty and Limitation of Liability

To the extent permitted by applicable law, covered artifacts, including software, designs, documentation, and their canonical records, are provided "as is", without warranty of any kind, express or implied, including the warranties of merchantability, fitness for a particular purpose, and non-infringement.

To the extent permitted by applicable law, no contributor, legal steward, or peer-governance body is liable for any indirect, incidental, special, exemplary, or consequential damages arising out of or in connection with this license or the use of a covered artifact, regardless of the cause of action or the theory of liability.

No warranty is made that a Layer 1 pool mechanism, settlement rail, benefit-redistribution rule, or evidence export will operate without error, allocate value in a timely manner, or achieve any particular economic outcome. These mechanisms are provided under the same terms as the rest of the covered artifact.

### 21. Versions of This License

Sensorica publishes versions of the OVN License in its canonical license repository. Each version has a distinguishing version number.

If a covered artifact is licensed under "OVN License 0.1 or any later version", users may follow the terms of version 0.1 or of any later version published there. Adopting a later version does not silently alter previously accepted external-use agreements (§12).

## Part II — OVN License 0.1 — Software Module

### 1. Purpose

This Software Module establishes conditions for using, modifying, integrating, distributing, hosting, and maintaining software artifacts placed under the OVN License. It supplements the Common Framework.

Its purpose is to preserve software as a shared productive resource while ensuring that economic relationships generated through its use remain visible and open to reciprocity.

Machine-readable declaration. Covered software repositories and packages SHOULD declare this Software Module with the SPDX short identifier `LicenseRef-OVN-0.1`. Examples:

```toml
# Cargo.toml
license = "LicenseRef-OVN-0.1"
```

```json
# package.json
"license": "LicenseRef-OVN-0.1"
```

```text
# REUSE / source header
SPDX-License-Identifier: LicenseRef-OVN-0.1
```

The license file remains the primary human-readable license text. The SPDX short identifier does not replace it and does not by itself establish SPDX-list membership or OSI approval.

### 2. Scope

This module applies to software artifacts intentionally placed under the OVN License, including:

- Applications and software packages.
- Libraries, frameworks, modules, and reusable components.
- Source code and executable binaries.
- APIs, interfaces, protocols, scripts, configuration files, build systems, and deployment specifications.
- Software documentation and technical specifications included in the licensed package.

This module does not automatically apply to:

- Physical computers, servers, networking equipment, or other hardware.
- Data processed by the software, unless separately licensed.
- Independent software that merely communicates or interoperates without incorporating or deriving from the covered software.
- Third-party dependencies not placed under this license.
- Hardware designs, except under a future hardware module.

### 3. Third-Party Components

Covered software may incorporate or depend on components governed by other licenses.

The OVN License applies only to portions for which relevant contributors or rights holders can grant the required rights. Third-party components remain subject to their own licenses.

Maintainers should make significant dependencies and their licenses identifiable through a dependency manifest, Software Bill of Materials, package metadata, or equivalent.

### 4. Software Rights

Subject to the Common Framework and this module, users may:

- Run and use the software.
- Copy and reproduce it.
- Study and inspect source code.
- Modify, adapt, and extend it.
- Integrate it into other software systems.
- Distribute original or modified versions.
- Host and operate it as a service.
- Fork it and develop independent versions.

These rights are non-exclusive and subject to reciprocity, lineage, anti-enclosure, and external-use provisions.

### 5. Software Use Inside a Recognized P2P Economy

Running, deploying, integrating, or hosting software inside a recognized P2P economic relationship must be represented through that economy’s economic and governance mechanisms.

The P2P economy determines how the software participates in contribution accounting, dependency lineage, benefit redistribution, and Layer 2 commitments.

The obligation is to reciprocate, not necessarily to pay. However, if the P2P economy implements an automatic Layer 1 currency pool, currency inflows are subject to that pool before local redistribution.

### 6. External Software Use

An entity using the software without participating in a recognized P2P economic relationship with its canonical context is an external user.

External software use is subject to an external-use agreement under the Common Framework, subject to the Common Framework’s carve-outs, de minimis threshold, and cure period. Research, education, personal use by a natural person, improvement of the covered software itself, and interoperability testing do not by themselves trigger external-use fee or registration obligations. Organizational internal deployment outside a recognized P2P economic relationship remains external use, whether or not the software is offered to third parties. Those carve-outs do not waive lineage, attribution, anti-enclosure, or minimum fork-kit duties.

The external-use agreement should address:

- Internal organizational deployment.
- Hosted services and software-as-a-service use.
- Commercial integration and distribution.
- Support, implementation, installation, and managed services.
- Improvement-sharing obligations.

The parties should not assume that copyright licensing alone creates an enforceable payment obligation for every form of internal or hosted use. Where necessary, the external-use agreement should operate as a separate contractual instrument accepted by the external user.

External-use payment goes to the settlement destination designated for the canonical software artifact or its legal steward. Payment alone does not create contributor or governance status.

Before formal enforcement for curable external-use or inherited-lineage failures, the notified party should ordinarily receive the Common Framework cure period (default thirty days) to execute an agreement, pay any applicable fee above the de minimis threshold, restore the minimum fork kit, or otherwise cure.

### 7. Modification and Improvements

Users may modify, adapt, extend, and improve the software without prior permission, provided they respect this license.

Where a modification constitutes an improvement or derivative of the covered software, and the user is subject to P2P or external reciprocity obligations, the relevant improvements must be made available to the canonical artifact or its peer-governed context according to applicable procedures.

This obligation concerns improvements to the covered software itself. It does not automatically require disclosure of independent software, unrelated business logic, private data, or systems that merely interoperate with the covered software.

An external user who provides improvements becomes a contributor only when those improvements are recorded, validated, and recognized through contribution-accounting processes.

### 8. Distribution and Integration

Redistribution of the software, whether source or executable, must preserve:

- License identity and terms.
- Attribution and provenance information.
- Canonical artifact identity and version.
- Recorded lineage and dependency relationships.
- Notices concerning third-party components and licenses.

Software may be integrated into larger applications, platforms, and production systems. Where integration incorporates or derives from the covered software, licensing and lineage obligations continue to apply to the covered portions.

The license does not automatically extend to independent components merely because they interact with, depend on, or communicate with the covered software. The boundary between derivative work and independent work must be interpreted according to applicable law.

### 9. Commercial Distribution and Services

Commercial activity is not prohibited merely because it involves covered software.

Permitted activities may include installation, configuration, integration services, hosting, managed services, support, training, complementary software, and commercial products that incorporate covered software.

Such activities remain subject to P2P reciprocity or external-use terms. Commercialization must not enclose the covered software, conceal lineage, or prevent users from exercising granted rights.

### 10. Forks and Software Lineage

Users may create independent forks of covered software. A fork may pursue a different technical direction, governance arrangement, development strategy, or application context.

Forking does not extinguish lineage. The preservation of attribution, provenance, contribution history, and inherited economic relationships is an anti-enclosure requirement: it keeps prior commons work visible and non-appropriable. It is not intended to create friction against forking or independent development.

Forks must preserve attribution, provenance, inherited license identity, and inherited economic relationships defined by the applicable P2P architecture.

Minimum fork kit. For an honest fork of covered software, compliance with inherited-lineage obligations is satisfied by retaining or regenerating the following, without requiring hand-maintained duplicate registers:

1. The license file and license identity (module, version, and SPDX short identifier where used).
2. The canonical artifact identity of the upstream covered software, or a clear statement of the inherited identity if the fork later becomes a new canonical artifact under peer governance.
3. An upstream link or equivalent lineage pointer to the artifact from which the fork was derived.
4. A contribution and lineage record for inherited work. This record may be generated by tooling from the upstream evidence export, contribution-accounting system, or equivalent signed provenance package.

Records produced automatically by a conforming P2P economy — including contribution-accounting exports and, in the Nondominium profile, Private Participation Receipts (PPRs) and related evidence packages — satisfy R3, R11, and R12 for inherited contributions when they are retained with the fork and remain inspectable. Manual reconstruction of contribution history is not required where such tooling output is available.

A dishonest fork that discards these materials does not escape the obligation; it simply fails compliance. The license therefore aims to make honest compliance nearly free, while keeping lineage erasure detectable. For documentation and escalation when lineage is erased, see Common Framework §16.

A fork may become an autonomous P2P project or network. Its autonomy does not permit it to erase inherited lineage or establish a separate external-use regime that bypasses inherited obligations.

Acceptance of new contributions into the fork remains subject to the Common Framework’s improvement and stewardship provisions. The minimum fork kit covers inheritance of prior commons work; it does not replace contribution-recognition requirements for new work.

### 11. Canonical Software Artifact and Certification

The canonical software artifact is the peer-governed reference version used to identify provenance, lineage, licensing conditions, recognized development history, and accepted releases.

Canonical status does not grant exclusive control over all forks or derivative versions.

The canonical context should provide reliable means to identify version, verify integrity, and distinguish certified releases from unofficial copies. Methods may include hashes, signed manifests, release metadata, dependency records, build information, and governance signatures.

### 12. Maintenance and Continuity

Software is a productive resource that requires ongoing maintenance.

The P2P economy should establish procedures for identifying and coordinating security updates, vulnerability remediation, bug fixing, compatibility maintenance, dependency updates, testing, documentation, user support, release management, hosting, and operational continuity.

This module does not require original contributors to provide ongoing support or guarantee continuity. It preserves the rights of users and contributors to continue developing, maintaining, and forking the software under the license.

### 13. Relationship With Other Licenses

Before placing software under the OVN License, contributors should verify that they have the rights to do so and that the proposed licensing conditions are compatible with incorporated components.

The OVN License should not be represented as OSI-approved unless it satisfies the Open Source Definition and approval requirements. Its reciprocity and external-use provisions may distinguish it from conventional open-source licenses even where it grants broad rights to inspect, modify, and redistribute software.

### 14. Interpretation and Precedence

This Software Module supplements the Common Framework.

The Common Framework governs general principles: property regime, contribution recognition, reciprocity, external-use agreements, lineage, peer governance, forkability, stewardship, and non-enclosure.

This module specifies how those principles apply to software. Where a software-specific provision requires interpretation, it should be interpreted consistently with the Common Framework and applicable law.

## Part III — Implementation Profile: Nondominium

This profile illustrates how the OVN License can be implemented in one concrete infrastructure. It is not required for adoption of the license.

### 1. General Mapping

In Nondominium:

- Covered artifact maps to Nondominium Object (NDO).
- Economic context maps to Group.
- Agent maps to Holochain agent, Person, Group context agent, or other recognized ValueFlows agent.
- Dependency link maps to NdoHardLink or typed citation/use event.
- Benefit-redistribution rule maps to Agreement, GovernanceRule, or Unyt Smart Agreement.
- Settlement rail maps to Unyt wallet or Custodian fiat rail.
- Contribution record maps to Contribution and related signed author records.
- Contribution quality and accountability maps to Private Participation Receipts (PPRs).
- Legal steward maps to Custodian and/or governance-named representative.
- Canonical artifact maps to the NDO’s Layer 0 identity plus Layer 1 package/specification and accepted contribution graph.

### 2. Nondominium Two-Layer Interaction

```
Group generates income
  -> Upstream pool (X% of gross inflows) set aside before anything else (Layer 1)
      -> Distributed to first-layer dependency NDO wallets by ranked shape function
      -> Nondominium protocol NDO is always among those deps
         (HardLink via REQ-OVN-PROTO-03; ranked/weighted like any other NDO)
  -> Remainder under Group / NDO governance
      (Group BRA to contributors, NDO fund, further cascade, etc.)

Each dependency NDO receives its Layer 1 share
  -> NDO BRA applies: contributors, NDO fund, further cascade to its own deps
  -> NDO governance publishes/maintains Intent entries (needs) on its Layer 0 hash

A Group browses the Intents of its first-layer dependency NDOs
  -> Decides whether to commit (voluntary, stigmergic)
  -> The Group creates the Commitment -> its members fulfill it
  -> PPRs are issued to the individual agents who fulfilled it,
     through their Group (Layer 2); an NDO never receives PPRs
  (Commitments on a dependency’s own dependencies are possible but rarer)
```

Layer 1 sustains upstream NDOs as a baseline financial floor. The Nondominium protocol NDO participates as a universal first-layer dependency under the same rules; it has no privileged fixed trickle.

Layer 2 builds the collaborative relationship through Intent entries, Commitments, EconomicEvents, Claims, and PPRs. The committing party is the Group, most often toward its direct first-layer dependencies. PPRs record the participation of individual agents and are issued to those agents through their Group, never to an NDO. Currency above the Layer 1 floor and in-kind work are equal at this layer. Layer 2 does not substitute for Layer 1.

### 3. Nondominium Standing Stack

Nondominium implements or specifies three layers for legal standing:

- Layer A: signed authorship evidence in Group contribution records, transferred into the NDO on acceptance.
- Layer B: Commons Stewardship Grant encoded as Agreement plus stewardship-grant PPR, granting purpose-limited enforcement rights to an Enforcement Steward.
- Layer C: external-use contract with assent evidence and fees/remedies routed to the NDO or Custodian settlement rail.

This stack remains UNVERIFIED until counsel review.

### 4. Protocol NDO

The Nondominium hApp itself is represented by a bootstrap Nondominium NDO. Every Group anchors it for discovery, and every new NDO creates a mandatory HardLink to it. This makes the protocol NDO a universal dependency.

Sustainability flows through the normal Layer 1 pool. The protocol NDO is ranked and weighted like any other dependency. There is no separate fixed protocol trickle in this profile.

### 5. External Dependency Placeholder NDOs

Nondominium may allow a Group or NDO to instantiate a placeholder NDO for an external open-source dependency such as Holochain, ValueFlows, hREA, or another project.

The instantiator is not a contributor to that external project. The placeholder begins with an empty contributor list and serves as an economic anchor plus invitation path. Real maintainers may later join, prove connection to the project, claim contributor status, and receive flows or fulfill Layer 2 commitments.

Unclaimed placeholder flow behavior is an open governance parameter.

### 6. Nondominium Requirements Reference

The Nondominium implementation profile is specified in `documentation/requirements/post-mvp/ovn-license-integration.md` on the Nondominium branch `ovn-license-integration` (commit `fd782f5`), reproduced in this license repository as `annexes/nondominium-ovn-license-integration.md`, especially:

- `REQ-OVN-L-*` for software-module minimum features.
- `REQ-OVN-PROTO-*` for protocol NDO anchoring and mandatory HardLinks.
- `REQ-OVN-POOL-*` for Layer 1 automatic currency distribution.
- `REQ-OVN-INTENT-*` for Layer 2 stigmergic commitment machinery.
- `REQ-OVN-PLACEHOLDER-*` for external dependency placeholders.
- `PARAM-*` entries for open experimental parameters.



End of OVN License 0.1 — Working Draft
