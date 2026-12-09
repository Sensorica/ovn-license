# The OVN License Between Law, Economy, and Code: A Three-Lens Analysis

Open licenses solved a hard problem: they kept shared software and designs legally reusable. They did not solve a harder one. When productive commons are used as infrastructure for commercial or institutional advantage, the networks that built those commons often see little return of capacity—money, maintenance, documentation, or reciprocal development. The Open Value Network (OVN) License is an attempt to close that gap. Its designers describe the difference this way: GPL-style copyleft protects the continued availability of the commons; the OVN model seeks to protect the economic capacity to maintain, improve, and reproduce it (Drive About Licensing discussion synthesis; research_log Source 1).

This article analyses that effort from three angles. The legal lens asks whether a pan-Canadian framing—federal copyright plus Quebec civil law and common-law provincial contract and association doctrines—can carry a license written for a non-registered association and for resources that are not legal persons. The economic lens examines mandatory reciprocity, Sensorica’s citation-to-upstream-benefit practice, four-sector interfaces, and an honest list of possible harms. The infrastructure lens maps what the Nondominium codebase already encodes against what the living Drive draft still needs for enforcement by code. A recommendations annex closes with priorities for drafting and engineering. This is not a license text and not legal advice.

## Intention, process, and the living draft

The authoritative working text is the Sensorica co-creation document About Licensing on Google Drive (Source 1). Version labels that appear in that document or in older files (for example “0.1” or “1.0”) are drafting labels only; they do not mark two competing standards. The Drive Common Framework and its Software Module are the source under active design. An earlier short text—fixed percentage floors plus a Contribution Pie-Chart—still appears on the OVN wiki and as LICENSE.md in the Nondominium repository ([GitHub license tab](https://github.com/Sensorica/nondominium?tab=License-1-ov-file); Sources 2, 3). That earlier text is a superseded sketch, not a production license regime. Nondominium is not yet in use by adopters; once the Drive draft is completed, LICENSE.md can be replaced without a migration of existing deployments.

The Drive Framework applies to informational artifacts—software, hardware designs, documentation, methods—placed under a commons or nondominium property regime. Physical equipment is handled by network resource mechanisms, not by this license text. The Framework grants familiar open rights (access, study, modify, fork, redistribute) and then adds reciprocity, provenance and lineage, commons reproduction, forkability, and non-enclosure as principles.

Process matters. The Framework grew from Sensorica’s historical legal notes (including earlier reliance on Creative Commons BY-SA and debates about commercialization paths), from Peer Production License / copyfair prior art on the P2P Foundation wiki, from OVN doctrine on contribution accounting and peripheral legal interfaces, and from a clustered design dialogue that clarified the external-use gateway (Sources 6, 7, 8). Design threads settled several points now reflected in the draft: external fees are governed parameters of a shared resource, not private royalties of original authors; license payments are not contributions; improvements accepted into the canonical artifact can open a path into P2P contribution accounting; external users should not invent a separate proprietary fee regime around a lineage-inheriting fork (Source 8).

Relative to the earlier pie-chart sketch, the Drive Framework keeps the spirit of NDO-level contribution history and redistribution but refuses a universal royalty formula inside P2P networks. Reciprocity is mandatory; its form is adaptive (development, maintenance, documentation, infrastructure, or money). Outside recognized P2P arrangements, an external-use agreement with registration and peer-governed monetary terms applies. That external track is explicitly not differentiated by public, private, or solidarity sector as a fundamental rule (Source 1, §7.6)—a deliberate departure from Peer Production License sector gates (Source 6). The earlier sketch’s fixed floors (0.5 percent non-commercial / 2 percent commercial) remain useful as a historical contrast and as language still echoed in some venture memos (Source 10), not as the intended end state.

The analysis below treats the Drive About Licensing document as the sole normative draft.

## Legal lens: pan-Canadian roadblocks and sector interfaces



### Association, custodian, and exchange firm

OVN doctrine places formal legal entities at the periphery of the network. In Canada, Sensorica has used a non-registered association: affiliates associate by agreement or by shared practice, methods, and infrastructure. Liability for material resources and conduct can rest with affiliates unless transferred to a Custodian—a trust-like role that holds assets, absorbs certain liabilities, and interfaces with governments and institutions. Market product liability and sales are routed through an Exchange firm, typically a limited-liability corporation (Sources 4, 7). Historical Sensorica examples include exchange and custodian entities under names such as Tactus and CAKE / ACES-CAKE (Source 4).

That architecture is friendly to Fourth Sector practice: the network remains open and informal while interfaces touch public, private, and solidarity counterparts without renaming the network as a ministry project, startup, or classic NGO (Source 15). Custodian and Exchange firm remain important bridges, but they are not the only economic or representational path for an NDO.

In the Nondominium design, an NDO also has an organizational facet: the ensemble of its contributors forms a non-registered association around that resource. The NDO can bank and receive funds through its own wallet, integrating Unyt on Holochain (human framing, Source 18; planned Unyt monetary activation in Source 14). Peer governance of the resource’s evolution lives in the NDO’s own governance zome—analogous to a GitHub repository’s maintainership over the code, not over the companies that contribute to it (Source 19). That governance can confer representation rights on named individuals—agents authorized to act for the contributor association, including to appear in court (Source 18).

Work is organized in Groups; benefit redistribution runs at both Group and NDO levels (Sources 19, 20, 25). Nondominium implements Groups as open ventures (Layer 2). Groups contain projects or other contexts of work; it is within Groups that work on project-type NDOs is organized and where contributions are first logged. Groups have their own governance for in-group activity: which NDOs to work on, how to plan, how to redistribute benefits that remain after license-linked dependency payouts, and related rules. Different Groups may work on the same NDO. Improvements produced in a Group are submitted to the NDO; acceptance or rejection is decided under the NDO’s governance. If improvements are rejected, the NDO can be forked—again like a repo. When accepted, relevant Group-logged contributions transfer into the NDO’s contribution set. Contributors to an NDO may be individuals (Valueflows agents) or Groups (Valueflows context / organizational agents). Contributors can belong to various organizations; in this architecture, Groups are those organizations (Source 19). Network-level Custodian/Exchange interfaces; NDO-level wallets, resource governance, and NDO BRA; and Group-level economic organization are complementary layers—not a story in which redistribution lives only in Groups.

### Who is the licensor, and who can enforce?

Copyright in Canada generally begins with the author. Assignments and grants of an interest in copyright are invalid unless in writing and signed by the owner or authorized agent (Copyright Act, s.13(4); Source 11). Persons who derive rights by assignment or written grant may protect those rights in their own name; the copyright owner is ordinarily joined (s.41.23; Source 11). Older design notes referred to section 36; that section was repealed in 2012, and the separate-rights rule now lives in s.41.23.

The hard problem is not identifying authors. It is reconciling that statute with OVN and Nondominium doctrine. Canadian copyright needs an owner or grantee for standing. Nondominium’s TELOS is resource governance without ownership; Sensorica practice states that contributions do not grant private IP ownership of a nondominium resource; the Custodian’s role is to hold legal title and representation as a trust so the network itself does not become a proprietary owner (Sources 4, 17, 22; [https://ovn.world/index.php?title=Custodian](https://ovn.world/index.php?title=Custodian); [https://github.com/Sensorica/nondominium](https://github.com/Sensorica/nondominium)). Fractional “copyright co-ownership” among contributors would fight that model: it multiplies joinder problems and looks like enclosure-capable title. The compatible legal theory is the same dual-layer pattern OVN already uses for material assets—network facts inside the association and contribution ledger; purpose-limited legal instruments at the periphery (Sources 4, 22).

#### Three-layer standing architecture

Layer A — Network fact (Nondominium Groups and NDOs). Design intention—not implemented and not yet on the build plan—is that contributors sign contributions in the Group’s contribution accounting, so authorship remains directly traceable to the individual who produced the work (Source 21). When a Group submits an improvement to an NDO and the NDO accepts it, the relevant signed contributions transfer into the NDO. A Group may log the submission under a Group (context) agent for venture accounting while underlying records still link to individual members, or it may log as individuals. The NDO accumulates a cross-Group contribution graph. That layer answers who wrote what. It feeds BRA, governance weight, and counsel-ready proof. Mere affiliation or an unsigned log entry does not create Copyright Act standing.

Layer B — Commons Stewardship Grant (the missing s.13(4) instrument). On the same acceptance event, each author signs a Commons Stewardship Grant—CLA-like in form, OVN-shaped in substance—recorded as a ValueFlows Agreement (Nondominium already models Agreement, BenefitClause, and BeneficiaryRef) plus a new PPR category that acknowledges the grant. That PPR is not a co-ownership title and must stay distinct from custody and participation PPRs ([https://ovn.world/index.php?title=Private_participation_receipt](https://ovn.world/index.php?title=Private_participation_receipt)). The grant does three things only (Source 22):

1. Places the contribution under the irrevocable OVN License / commons terms of the canonical NDO.
2. Grants an exclusive licence—or a limited assignment for enforcement only—to a designated Enforcement Steward, creating a written interest that can support standing under ss.13(4) and 41.23 if counsel confirms the electronic form.
3. Hard-restraints the Steward: no private proprietary relicensing; fees and remedies flow to the NDO or Custodian wallet for BRA redistribution; the Steward is replaceable by NDO governance.

Preferred Steward options match OVN periphery: a Custodian acting as fiduciary under a Custodian Agreement, and/or a human representative named by the NDO’s governance for the contributor association (Sources 4, 18, 22). For a Nondominium-regime NDO, acceptance of a contribution into the canonical artifact should require this grant; work that is unsigned or grant-refusing stays in Group space or proceeds as a fork under different terms—never silent private co-ownership of the commons.

Layer C — Contract track for external fees. External-use remains copyright conditions plus an accepted external-use contract. Quebec’s stipulation for the benefit of a third person can give a determinable beneficiary a direct right to demand performance (Civil Code of Québec, arts. 1440, 1444 and following; Source 12). Once Layer A exists, contributor classes, the named representative, and the Custodian become easier to identify as beneficiaries of fee promises. That still does not replace Layer B. Common-law provinces rely on related but non-identical privity and third-party beneficiary doctrines; a complete pan-Canadian map remains a counsel task (UNVERIFIED).

#### Initiation versus standing

Affiliates may detect, document, and start an enforcement process; the party that actually litigates must be a copyright owner, assignee, exclusive licensee with a written grant, and/or a properly structured contractual claimant (Source 8). Under this architecture, the courtroom actor is the Enforcement Steward—governance-named representative and/or Custodian—backed by signed authorship records (Layer A) and Stewardship Grants (Layer B), while funds land in the NDO or Custodian wallet for redistribution (Sources 8, 18, 21, 22). Courtroom recognition of the whole stack remains UNVERIFIED until counsel reviews electronic writing, signature, exclusive-licence form, and joinder.

### External use: copyright conditions plus contract

Framework §7 requires external users to register, accept an external-use agreement, and pay peer-governed fees to the resource’s designated account. Canadian electronic commerce statutes in Ontario, British Columbia, and Alberta recognize that offer and acceptance may be expressed by clicking an icon (Sources 13). Clickwrap with affirmative assent and retained version evidence is stronger than browsewrap. That helps form a contract. It does not automatically bind a corporation when an unauthorized employee clicks, and it does not, by copyright alone, turn every internal beneficial use into an infringing act if no fee is paid (Source 8). The defensible structure discussed in the design process is dual: a copyright license with conditions, plus a clearly accepted external-use contract for payment, registration, and improvement-sharing.

Public repositories complicate the story. An organization can clone from GitHub without passing a portal. Authorized copies and unauthorized copies then travel different legal routes—contract breach versus copyright claims—and both must be designed for (Source 8).

### Sector interfaces and open-source branding

Because external-use terms are not fundamentally sector-gated, public agencies, firms, and solidarity organizations meet the same gateway: pay and/or enter P2P contribution relations, with improvements flowing back to the canonical artifact under peer governance (Source 1). Custodian channels remain the natural path for grants and public money; Exchange firms remain the path for commercial liability (Sources 4, 15).

Economic conditions of this kind are unlikely to satisfy classical OSI open-source definitions that reject field-of-use discrimination. The Framework discussion treats that as a conscious choice, not an accident (Source 1). Clarity here reduces later credibility damage.

### Compact reference index (starting points for counsel)

- Copyright Act (Canada), ss. 13, 34, 41.23: [https://laws-lois.justice.gc.ca/eng/acts/C-42/](https://laws-lois.justice.gc.ca/eng/acts/C-42/)
- Civil Code of Québec, arts. 1440, 1444–1450: Légis Québec
- Ontario Electronic Commerce Act, 2000, s.19; BC Electronic Transactions Act, s.15; Alberta Electronic Transactions Act, s.27
- OVN Legal structure / Custodian / Exchange firm: [https://ovn.world/index.php?title=Legal_structure](https://ovn.world/index.php?title=Legal_structure)
- Custodian roles (trust, representation, nondominium property): [https://ovn.world/index.php?title=Custodian](https://ovn.world/index.php?title=Custodian)
- Private participation receipt (custody/participation; not copyright title): [https://ovn.world/index.php?title=Private_participation_receipt](https://ovn.world/index.php?title=Private_participation_receipt)
- About Licensing (Drive working draft): [https://docs.google.com/document/d/12E9LpzyZGY8WS8PnomUOicMgAhLC9Q2X2yoOmV0zsYs/edit](https://docs.google.com/document/d/12E9LpzyZGY8WS8PnomUOicMgAhLC9Q2X2yoOmV0zsYs/edit)
- Nondominium TELOS / hApp: [https://github.com/Sensorica/nondominium](https://github.com/Sensorica/nondominium)



## Economic lens: reciprocity, loyalty, four sectors, and harm



### Mandatory reciprocity, adaptive contribution

Inside a recognized P2P network, use of a covered artifact creates an expectation of reciprocity toward the artifact and its upstream dependencies. The Framework refuses to pretify that expectation into a universal valuation of the resource’s causal share of downstream revenue. Valuation stays contextual: peers decide whether and how a dependency increased the probability of producing something valuable, and what reciprocity fits (Source 1). Forms include money, development, maintenance, documentation, testing, and infrastructure support. A license fee alone from an external party (operating outside a recognized P2P framework) is defined as not a contribution (Source 1).

That stance extends Sensorica’s 5 percent infrastructure rule—an existing governance practice that sends a share of revenue using network infrastructure to the Custodian—into a federated world where infrastructure itself is modeled as NDOs cited and used across Groups (Sources 5, 1, 19). The 5 percent figure is praxis, not a rate the Framework freezes into law. In Nondominium, tangible benefits are generated by Groups as economic actors (Layer 2). The OVN License, as implemented on that stack, hooks the Group-level benefit redistribution algorithm so that dependency reciprocity fires when benefits arrive. Benefit redistribution also continues at the NDO level once an NDO receives its share (Sources 19, 20).

### Citation, upstream flow, and loyalty

Sensorica practice has long treated citation of a design from project B inside project A as more than academic courtesy. Citation creates an association that can open B into A’s contribution and benefit-redistribution logic, so benefits can flow upstream (human framing, Source 16; aligned with lineage and BRA doctrine in Sources 1 and 5). In the Group/NDO split, a Group’s economic process cites or uses NDOs; when the Group receives currency in its wallet (or in a Group Custodian fiat account), the license-linked Group BRA immediately sends a percentage to those first-layer dependency NDOs—into each NDO’s wallet or its Custodian—before the Group redistributes what remains under Group governance (Sources 1, 20). Economically, that is a loyalty machine. Downstream Groups that inherit lineage remain tied to the productive history they depend on. When upstream maintainers later need help—review, porting, documentation, co-funding—the relationship is already economically legible, not only socially polite.

Framework §§5–6 and 8 encode that idea as lineage preservation, upstream allocations to first-level dependencies, and inheritance on forks. The Group is the economic actor that generates benefits and triggers the first hop; each NDO is the unit of economic lineage that receives, retains, redistributes to its own contributors, and may cascade further (Sources 1, 10, 19, 20).

### Cascading commons reproduction

The intended money path is recursive and two-tiered (Sources 20, 25).

1. A Group receives tangible benefits from its economic activities.
2. Under the OVN License / Group BRA, a percentage is immediately redistributed to first-layer dependencies—NDOs cited or used in the process that produced the benefit—via transfer to each NDO’s wallet or Custodian.
3. The remainder stays under Group governance: affiliates may take shares under the Group’s own BRA; the Group may reserve funds for rent, materials, or other commons costs.
4. When an NDO receives its share (from a Group payout, an external-use fee, or a further cascade), the NDO’s own BRA and governance apply—independently of any one Group’s rules.
5. Those NDOs may cascade a percentage to their own first-layer dependency NDOs. Cascades proceed hop by hop through the dependency tree rather than as one universal multi-hop royalty formula (Source 1).

#### From NDO wallet to contributors (agents and context agents)

Step 4 needs an explicit outflow path (Source 25). The NDO contribution graph—built from transferred Group logs and any direct individual contributions—identifies who is entitled under the NDO BRA. Entitled parties are Valueflows agents in two senses:

- Individual agents (persons) who authored or otherwise logged contributions that the NDO accepted.
- Context / organizational agents (Groups) when the accepted contribution set was logged under a Group agent (with individual authorship links retained for standing and evidence, as above).

The NDO BRA, under NDO governance, then splits the receivable among those agents, and may retain a share in an NDO fund for maintenance, legal costs, or other resource purposes. Settlement goes to each recipient’s wallet or Custodian rail:

- An individual agent receives into their personal (or designated) wallet.
- A Group (context agent) receives into the Group wallet or Group Custodian account. That receipt is a Group-level benefit event: the Group’s own BRA and governance may then redistribute further among Group affiliates, reserve materials/rent, or treat the inflow as venture income—without rewriting the NDO’s contribution history.

So the full stack is: Group generates benefits → license-linked hop to NDOs → NDO BRA to contributor agents (persons and/or Groups) and optional NDO fund / further NDO dependencies → if a Group is a payee, Group BRA may split again inside that venture. Work stays at Group level; redistribution is multi-homed (Sources 19, 20, 25).

Where smart agreements and digital-currency wallets exist, the cascade can be automated. Where traditional nonprofit Custodians hold fiat, the same splits are mandated as Custodian obligations rather than left to informal goodwill (Source 20). Protocol design for circular paths and duplicate citations remains open (Source 1). Group governance (how we work and split what remains after the first hop) stays distinct from NDO governance (what enters the artifact, how NDO-received benefits are shared among agents and context agents, and when a fork is warranted) (Sources 19, 20, 25).

#### Two-layer reciprocity architecture

The Nondominium reference implementation elaborates the first-hop and cascade story into two complementary economic layers (Source 26).

Layer 1 is automatic currency distribution. When currency enters an NDO wallet, a peer-governed share of gross inflows is set aside as an upstream pool before any contributor redistribution. That pool is split among first-layer dependency NDOs by a ranked shape function (for example Cooperative, Natural/Zipf, or Keystone concentration profiles). Pool rate and shape menu are network-governance parameters, not compile-time constants; each NDO chooses how to rank its dependencies. The bootstrap Nondominium NDO is a universal first-layer dependency of every other NDO—without the hApp, no NDO exists—so it is HardLinked into every graph and receives its share through the same pool mechanism rather than through a privileged fixed trickle. Layer 1 simply does not fire until income exists; there is no debt ledger for idle periods.

Layer 2 is stigmergic commitment machinery. Upstream NDOs publish Intent entries on their Layer 0 identity hashes—needs for maintenance, documentation, development work, currency above the automatic floor, integration support, or mentoring. These Intents are public DHT signals. Downstream NDOs, and any other actor in the ecosystem, may respond with ValueFlows Commitments and fulfill them through EconomicEvent, Claim, and bilateral participation receipts. At this layer currency and in-kind contributions stand on equal footing. Unfulfilled commitments damage reputation; fulfilled ones strengthen loyalty. Layer 2 is voluntary and structurally independent of Layer 1: in-kind fulfillment does not credit against the automatic currency pool.

Together the layers form a loyalty machine with a floor and a relationship surface. Compliance with Layer 1 alone is the minimum threshold. Layer 2 is how communities invest in the health of the commons they depend on. The same pattern also supports a growth path: agents may instantiate placeholder NDOs for external open-source dependencies, invite the real maintainers to claim contributor status, and begin accruing Layer 1 flows that reward joining the network (Source 26).

### Benefits and harms across sectors

For the Fourth Sector, the license offers a recognizable economic boundary: open reuse without permanent enclosure, plus a pathway that turns external users into contributors. For the private sector, it offers lawful use under explicit terms and a bridge into contribution accounting, while blocking free-riding forks that invent their own fee regimes (Sources 1, 8). For the public sector, custodian-mediated grants and clear licensing of digital deliverables can reduce ambiguous IP claims in collaborations. For the solidarity sector, cooperatives and nonprofits can participate in P2P reciprocity without being collapsed into a residual “non-commercial” carve-out that the Framework deliberately avoids as a fundamental external-use rule (Sources 1, 6, 15).

A deliberate design aim is to invite commoners and traditional open-source developers into the NDO in its native environment—Groups, contribution accounting, Stewardship Grants, BRA—rather than treating classical FOSS packaging and OSI branding as the destination (Source 23). The license is meant to pull energy from third-sector open-source practice toward p2p peer production, which OVN practice presents as a more sustainable reproductive model: contributions can earn benefits and governance inside the network instead of depending indefinitely on unpaid labour plus wage work elsewhere (Sources 15, 23; peer-production sustainability debate at [https://ovn.world/index.php?title=Peer_production](https://ovn.world/index.php?title=Peer_production)). External-use fees are intended to stay low—a nuisance that signals reciprocity and nudges extractive users toward joining as contributors, not a barrier that keeps commoners out. Fixed floors in the earlier sketch and peer-governed external terms in the Drive draft should be read in that light: mild friction for free-riders, open door for those willing to work in the NDO’s own stack (Sources 1, 2, 23).

Residual risks still deserve space. Contextual reciprocity may be hard to audit, inviting under-enforcement and quiet free-riding. Aggressive enforcement could chill research, education, and solidarity reuse even when the Framework intends openness. Dual-licensing patterns around reciprocity licenses can drift toward enclosure if peripheral firms capture distribution. Leaving the obsolete LICENSE.md text in place after the Drive draft is finished could confuse early experimenters—but that is a documentation hygiene issue for a pre-adoption codebase, not a live dual-regime crisis (Sources 2, 3, 10). Sector actors may also misread Fourth Sector interfaces as a requirement to incorporate as a charity or coop, collapsing identity (Source 15). Packagers who insist on classical OSI labels may still refuse reciprocity terms; the design answer is invitation into the NDO, not pursuit of OSI compliance as a goal (Sources 1, 23).

### The EU CRA as a parallel, not a transplant

The European Commission’s Cyber Resilience Act materials on open source introduce open-source software stewards: legal persons who provide sustained support for FOSS products intended for commercial activities, with lighter cybersecurity policy and vulnerability-reporting duties and without administrative fines under the cited Article 64(10) carve-out (Source 9). That is not Canadian law and not an OVN reciprocity rule. It is a useful parallel: large digital economies are beginning to attach stewardship obligations to commercially relevant commons software. The OVN License argues for economic stewardship; the CRA argues for security stewardship. Both push against the myth that commons software can be endlessly extracted without institutional responsibility.

## Infrastructure lens: what Nondominium can already enforce

Nondominium is the Holochain-based resource engine intended to make nondominium property and OVN economic relations operational (Sources 10, 14, 17). Architecturally, Groups (open ventures) are already part of the implemented stack; Layer 2 economic logic—planning and the Group BRA that the OVN License hooks—is intended to run on Groups. NDOs remain organization-agnostic resources that multiple Groups may share, and each NDO also runs its own BRA when it receives cascaded funds (Sources 19, 20). Relative to the Drive Framework, the codebase already provides substrate for resources and Groups, not a closed automated cascade. Because the stack is still pre-adoption, engineering can track the Drive draft as it stabilizes and then drop in the completed license text.

Already present: Groups as organizational containers for open-venture work; a PropertyRegime enumeration including Nondominium; GovernanceRule records with access, usage, transfer, and maintenance payloads; operational resource custodians and private participation receipts for custody events; immutable NdoHardLink types (Component, DerivedFrom, Supersedes) for structural lineage; Contribution entries linked to NDOs and agents; Agreement records with BenefitClause and BeneficiaryRef pointing at agents or NDO components (Sources 14, 19). LICENSE.md still carries the earlier floor-based sketch ([repo license](https://github.com/Sensorica/nondominium?tab=License-1-ov-file)).

Planned or documented but not fully coded for license and Layer 2 closure: Group BRA hooked to the OVN License (immediate first-layer dependency payout on benefit receipt); NDO BRA for received shares (contributor split, NDO fund, further dependency cascade); Custodian fiat mandates when Unyt/smart-agreement automation is not used; submission of Group improvements into NDO governance with accept/reject/fork paths; contributors modeled as individual agents or Group context agents; automatic cascade on hard-link / citation graphs (REQ-NDO-EXT-15 and related); Unyt wallets for Groups and NDOs; affiliation and custodian agreement signing; governance-conferred representation records; version DAG / ForkedFrom graphs; digital-asset content addressing (Sources 14, 18, 19, 20). A sibling benefit-redistribution simulator exists outside the runtime. OvnBuilder ships custodian templates but not an OVN license or pie-chart template.

Requirements for the standing stack and protocol overlay are no longer only informal notes. Signed Group→NDO contribution transfer, Commons Stewardship Grant (Agreement + stewardship-grant PPR), Enforcement Steward designation, dual-level BRA, protocol Nondominium NDO bootstrap/HardLink with Layer 1 pool sustainability, two-layer reciprocity (`REQ-OVN-POOL-*`, `REQ-OVN-INTENT-*`), and counsel-ready evidence export are now catalogued as `REQ-OVN-*` in the Nondominium repository (Source 26). They remain unimplemented in code; contribution entries are still economic and genealogical substrate, not a closed copyright-standing instrument, until those phases land (Sources 21, 22, 26).

Gaps against the Drive Framework are therefore precise. There is no end-to-end automated Group→NDO→NDO cascade settlement. There is no machine-readable entitlement artifact tied to the living draft. There is no signed Group→NDO contribution-transfer and Commons Stewardship Grant path in runtime. There is no external-use registration, acceptance evidence, or payment path wired to Group and NDO wallets/Custodians. There is no runtime classification of P2P versus external use. Fork UX does not yet fully encode the Group-submit → NDO-govern → accept-or-fork path with license economics and stewardship grants retained. Operational “custodian” on a resource is not the same thing as a Group Custodian fiat account, the legal Custodian trust, the NDO’s contributor-association facet, or Group governance (Sources 4, 14, 18, 19, 20, 21, 22, 26). Phase B wiring of property-regime constraints into transition evaluation remains incomplete.

In short: the protocol can begin to make dependencies and Group/NDO separation visible; it cannot yet automate the dual-level redistribution cascade or close the three-layer standing stack the license requires. Visibility without settlement matches an intermediate design idea in the Drive discussion—use creates accountability—but it is not enforcement. The designed binding that closes those gaps is summarised in the next section (Source 26).

## Reference implementation: Nondominium

The Drive Common Framework and Software Module state what reciprocity and coverage mean. Nondominium states how those behaviours map onto Holochain Groups, NDOs, Agreements, PPRs, and settlement rails. The normative engineering home is `documentation/requirements/post-mvp/ovn-license-integration.md` on the Nondominium hApp (Source 26; GitHub branch `ovn-license-integration`). Visual stack: [diagrams/ovn-license-nondominium.md](diagrams/ovn-license-nondominium.md). The Annex that follows this article abstracts the same mechanisms so other P2P networks can implement without adopting Holochain names.

### Two layers — do not collapse

| Layer | What it binds | Trigger |
| --- | --- | --- |
| Software-module OVN License | Digital NDOs under Commons or Nondominium when the artifact is software (and packaged software docs/methods) | License mark + R1–R12 behaviours (`REQ-OVN-L-*`, `REQ-OVN-N-*`, `REQ-OVN-ASSET-*`) |
| Protocol sustainability overlay | Any NDO of any nature or regime | Universal-dependency architecture: every NDO HardLinks the bootstrap Nondominium NDO (`REQ-OVN-PROTO-03`); share flows via Layer 1 pool (`REQ-OVN-POOL-*`) when currency enters a wallet — no separate fixed-rate trickle |

Physical equipment instances (for example a concrete 3D printer as a Physical NDO) are not copyright-licensed under the software module. They still hit the protocol overlay when currency benefits enter their wallet (Layer 1 pool includes the protocol NDO via HardLink). Hardware designs await a separate OVN resource-specific module (`REQ-OVN-HW-*`); they must not be marked as covered by the software-module identity/version. Hybrid NDOs split by face: software package under the software module; hardware-design face deferred; Physical instance events under the protocol overlay on inflows only (Sources 1, 26).

Zero-fee gift, free lend, or free share produces no wallet inflow and therefore no Layer 1 pool fire. Rent, sale, external-use fee, cascade receipt, or other currency inflow fires the Layer 1 pool, which includes the protocol NDO among first-layer recipients. License payments and protocol-NDO pool receipts are not contributions and do not create governance standing by themselves (`REQ-OVN-PROTO-06`; Source 1 design thread).

### Covered resource vs economic context

In annex vocabulary, the covered resource is the NDO; the economic context is the Group (open venture). Work organization—who plans, which NDOs are used, how remaining venture benefits are split—stays Group-scoped. What enters the canonical artifact, stewardship grants, NDO BRA on NDO-received shares, and fork decisions stay NDO-scoped (R4; revised Group/NDO governance in Source 26). Multiple Groups may work on one covered NDO.

### Mapping R1–R12 onto the stack

| Annex | Nondominium binding (Source 26) |
| --- | --- |
| R1 | Machine-readable OVN software-module identity/version + Commons/Nondominium regime; DHT presence alone ≠ coverage |
| R2–R3 | Holochain-signed contribution records; individual authorship links retained when a Group logs as context agent |
| R4 | Group vs NDO governance separation (venture BRA vs artifact governance) |
| R5 | Group improvement submit → NDO accept/reject → transfer signed contribs with provenance |
| R6–R7 | Commons Stewardship Grant (Agreement + stewardship-grant PPR) and legal steward with separable initiate / standing / receive-funds; not operational custody |
| R8 | First-layer dependency links via NdoHardLink and/or citation/use events |
| R9 | Dual-level BRA: Group first hop to dependency NDOs, then NDO BRA to person and/or Group agents, optional fund, further cascade; Unyt automation or Custodian fiat mandate |
| R10 | P2P vs external-use classification with retainable assent evidence |
| R11–R12 | Fork inherits license, lineage, and grant restraints; counsel-ready evidence export |

Nice-to-haves N1–N12 map onto Unyt settlement, digital integrity / versioning, external-use portal, Flowsta recognition, sponsor-versus-contributor, Exchange firm periphery, BRA simulators, and selective disclosure (`REQ-OVN-N-*`).

### Protocol Nondominium NDO

When the hApp goes live, a bootstrap Nondominium NDO is provisioned by default: Digital, Nondominium regime, software-module OVN License bound, carrying the hApp’s canonical package. Every Group anchors it for discovery. Every newly created NDO creates an immutable HardLink to it, in addition to resource-specific Component / DerivedFrom / Supersedes links. That HardLink declares a structural obligation: the protocol NDO is a universal first-layer dependency of every other NDO, because without the hApp none of them exist. Sustainability therefore flows through the same Layer 1 pool mechanism used for all first-layer dependencies (`REQ-OVN-POOL-*`) — not through a privileged fixed-rate trickle. Pool rate and shape parameters are Tier B network-governance values; the structural requirement that the protocol NDO remain in every dependency graph cannot be stripped (`REQ-OVN-PROTO-04`). Software-module covered NDOs also carry peer-governed first-layer dependency outflows. Spending from the protocol NDO treasury is only via that NDO’s governance. Future CapabilitySlot tools may be fueled from those funds under the same governance (`REQ-OVN-PROTO-01`–`09`, `REQ-OVN-POOL-*`).

### Canonical package and phasing

A software-module covered NDO must carry a Layer-1 information store sufficient to use it (code, docs, manifests)—the NDO is the canonical trust root. A single repository or package pointer is acceptable now; full versioning DAG remains later (`REQ-OVN-ASSET-*`). Implementation phasing in Nondominium `implementation_plan.md` §12.8 runs: spec/data → protocol NDO bootstrap → asset store → Unyt/Custodian settlement and dual-level BRA → external-use portal after Drive software draft freeze → evidence export and fork inheritance → CapabilitySlot funding → deferred hardware module.

### Generalization bridge

Other recognized P2P networks need the Annex behaviours—license binding, signed authorship, context/resource split, stewardship grants, dual-level redistribution, lineage, external-use classification, fork inheritance, evidence export—not Holochain Groups, NDOs, Unyt, or PPRs as such. Those names are one concrete mapping of the annex vocabulary. Courtroom enforceability of the standing stack remains UNVERIFIED until Canadian counsel review (Sources 11, 22, 26).

## Recommendations annex

These priorities are for humans, counsel, and builders. They are not legal advice.

1. Representation and standing architecture. Implement the three-layer stack: signed Group→NDO authorship evidence; Commons Stewardship Grant (Agreement + stewardship-grant PPR, not co-ownership) creating an exclusive licence or enforcement-only assignment to an Enforcement Steward; Custodian and/or governance-named representative as courtroom actor. Draft grant terms that bind the Steward against proprietary relicensing and route fees/remedies to NDO/Custodian wallets for BRA. Require the grant for acceptance into a Nondominium-regime NDO. Pair representation records with counsel-reviewed electronic writing/signature under Copyright Act ss.13 and 41.23. Draft external-use terms with third-party beneficiary language (Quebec art. 1444 and analogues), using the NDO contribution graph to keep beneficiaries determinable. Separate initiate / represent / receive-funds. Capture engineering specs in the requirements note in this post folder.
2. Finish the Drive draft, then replace the repo license. Treat About Licensing as the only normative text. When that draft is complete enough to publish, replace Nondominium LICENSE.md (and update the wiki page) in one coordinated step. Do not treat the current GitHub license file as a second standard that must be “aligned” as if it had adopters.
3. External-use acceptance path. Design a recorded clickwrap (or equivalent) flow for authorized copies: identity of organization and authorized representative, artifact version, fee schedule version, payment destination, and retention of evidence. State consequences for copies obtained outside that channel.
4. Engineering closed loop. Prioritize Layer 2 Group BRA hooked to the OVN License (immediate % to first-layer NDO dependencies on benefit receipt); NDO BRA for received funds (contributors, NDO fund, further cascade); Unyt/smart-agreement automation and/or Custodian fiat mandates; citation/use events that identify first-layer dependencies; Group→NDO improvement submission with accept/reject/fork and required Commons Stewardship Grant on Nondominium-regime acceptance; contributors as agents or Group context agents; entitlement artifacts that match the Drive draft; and eventually external-use attestation objects. Keep Group governance, NDO governance, operational custody, legal Custodian trust, and Enforcement Steward roles distinct in data models and UX language.
5. Counsel review gate. Before any production reliance, Canadian counsel should review pan-Canadian association, copyright, consumer/adhesion, and electronic contracting issues. Mark all enforceability claims UNVERIFIED until that review exists.
6. Economic communication. Venture memos that still cite fixed floors from the earlier sketch should be updated to the Drive Framework’s dual-track story (contextual P2P reciprocity; external-use agreement) once that story is stable. Communicate external fees as a low nuisance that invites contribution into the NDO’s native environment, not as a wall against FOSS commoners. Keep Sponsor (money that attracts attention without buying governance) distinct from Contributor (logged work that earns governance) (Sources 10, 23).



## Conclusion

**Diagram:** full-stack Legal · Economic · Infrastructure map — [diagrams/ovn-license-nondominium.md](diagrams/ovn-license-nondominium.md) (Mermaid) and [diagrams/ovn-license-nondominium.png](diagrams/ovn-license-nondominium.png).

The OVN License is best understood as a three-layer instrument—and its standing problem has the same shape. Law must keep authorship evidence in the contribution graph, place Commons Stewardship Grants (not private co-ownership) at the NDO acceptance gate, and put Enforcement Stewards—Custodian and/or governance-named representatives—in front of courts without enclosing the commons. Economy must treat Groups as the actors that generate tangible benefits and fire first-hop dependency payouts, then let each NDO apply its own BRA and cascade further—without pretending to meter the universal value of every dependency. Infrastructure must keep Group governance and NDO governance distinct, record lineage and stewardship grants, and settle the cascade through Unyt/smart agreements or Custodian mandates. The Nondominium reference-implementation section above is the concrete map of those mechanisms onto one codebase (Source 26). The work’s centre of gravity is the Drive About Licensing draft. Older floor-based wording in the wiki and in Nondominium’s LICENSE.md is a disposable placeholder for a stack that still has no production adopters. Completing the Drive text under counsel and peer governance, then swapping the repo license and closing the standing and redistribution loops in code, is the real next build. The annex that follows abstracts those mechanisms so any recognized P2P framework—not only Nondominium—can implement what the license needs (Sources 24, 26).

## Annex: Interoperable requirements for any recognized P2P framework

The Drive Common Framework states that the OVN License is rooted in OVN practice but is intended for other P2P networks that share its principles; OVN is one implementation of P2P economics, not a prerequisite (Source 1). This annex abstracts the Nondominium reference implementation and the mechanisms analysed above into infrastructure-agnostic requirements. Implementers may use Holochain, a blockchain, a federated ledger, a conventional database with strong signatures, or a hybrid. What matters is behaviour: can the network distinguish P2P reciprocity from external use, preserve lineage, redistribute benefits, and put reachable stewards in front of courts without enclosing the commons?

Vocabulary in this annex is deliberately general.


| General term                | Meaning                                                                                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Covered resource            | An informational artifact under a shared (commons or non-enclosable) property regime and this license                                                                                 |
| Economic context            | An open venture, project, or work organization that generates benefits and may use several covered resources                                                                          |
| Agent                       | An individual or organizational participant that can sign records                                                                                                                     |
| Contribution record         | A signed account of work, capital, care, or other input tied to agents and (eventually) a covered resource                                                                            |
| Benefit-redistribution rule | Peer-governed algorithm or policy that splits received benefits among entitled agents and funds                                                                                       |
| Lineage / dependency link   | A durable, first-layer citation or use relation from a resource (or process) to an upstream covered resource                                                                          |
| Legal steward               | A fiduciary legal person and/or governance-named natural person authorized to hold enforcement rights and receive funds for the commons                                               |
| Commons stewardship grant   | Signed grant by which an author places a contribution under the commons license and confers a purpose-limited exclusive licence (or enforcement-only assignment) on the legal steward |
| Settlement rail             | Wallet, account, smart contract, or custodian fiat channel that can receive and dispatch value                                                                                        |


Recognition that a network is a “recognized P2P economic network” under the license remains a peer-governance and social judgment; this annex only lists technical and organizational capabilities that make the license operable once that recognition exists.

### Minimum required features

Without these, the license cannot function as designed—only as aspirational text.

R1 — Explicit license and property-regime binding. Each covered resource must carry a machine-readable (or at least unambiguously queryable) mark of: license identity and version; shared property regime (commons or non-enclosable equivalent); and that representation in the network alone does not imply coverage.

R2 — Agent identity and signatures. Participants must be able to cryptographically or otherwise reliably sign contribution records, grants, and acceptances. Anonymous unsigned logs are insufficient for authorship evidence and stewardship grants.

R3 — Contribution accounting with individual authorship links. The network must log contributions in an economic context. If an organization logs as a collective agent, individual author links must still be retained for work that may enter a covered resource.

R4 — Separation of economic context and covered resource. Work organization (who plans, who receives venture revenue, which resources are used) must be distinguishable from resource governance (what enters the canonical artifact, how the resource evolves, when a fork is warranted). Multiple economic contexts may work on one covered resource.

R5 — Improvement submission, acceptance, and contribution transfer. When an economic context proposes an improvement to a covered resource, peer governance of that resource must accept or reject it. On acceptance, relevant signed contribution records must transfer into the resource’s contribution set with provenance preserved.

R6 — Commons stewardship grant at acceptance. Acceptance into a non-enclosable covered resource must require each author of the accepted set to sign a commons stewardship grant: irrevocable commons license terms; exclusive licence or enforcement-only assignment to a designated legal steward; ban on proprietary relicensing by the steward; fees and remedies routed to a commons settlement destination for redistribution; steward replaceable by resource governance. Private co-ownership of copyright among contributors must not be the standing mechanism.

R7 — Legal steward role. The network must support designation of a legal steward (fiduciary organization and/or named natural person) with three separable capacities: initiate enforcement; hold standing to act; receive funds. Records must show who currently holds the role.

R8 — First-layer dependency / lineage links. Processes or resources that use upstream covered resources must record first-layer dependencies so benefit hops and license inheritance have a graph to follow.

R9 — Dual-level benefit redistribution with resource-to-contributor outflow. Tangible benefits received by an economic context must trigger: (a) immediate allocation of a peer-governed share to first-layer dependency covered resources (or their stewards’ settlement rails); (b) redistribution of the remainder under that context’s own rules. When a covered resource receives a share, its own benefit-redistribution rule must apply: pay entitled contributors—who may be individual (person) agents or organizational / context agents—optionally retain a resource fund, and optionally cascade further to first-layer dependency resources. If an organizational / context agent is a payee, that receipt may trigger a further redistribution under that organization’s own rules. Settlement may be automated on a digital rail or mandated to a traditional fiduciary for fiat.

R10 — P2P versus external-use classification. The network (or its portal) must distinguish use inside a recognized P2P arrangement from external use that requires registration, an external-use agreement, and peer-governed monetary terms. Evidence of acceptance (version of terms, identity, assent, timestamp) must be retainable.

R11 — Forkability with license and lineage inheritance. Forking a covered resource must remain possible under peer rules, must carry the license and contribution/lineage history forward, and must not allow dropping stewardship-grant restraints to privatize prior commons contributions.

R12 — Evidence export. The network must export a counsel-ready package: signed contributions, transfers, stewardship grants, steward designation, license/version ids, and settlement destinations. Enforceability in any jurisdiction remains a counsel matter; the infrastructure only supplies evidence.

### Nice-to-have features

These improve automation, auditability, invitation of commoners, and resilience. They are not required for a minimal operable license.

N1 — Automated settlement on programmable rails. Smart agreements or equivalent that fire R9 splits on benefit-receipt events without manual bookkeeping.

N2 — Content-addressed artifacts and version DAGs. Cryptographic content addressing, version graphs, and derived-from / forked-from links that make lineage and package integrity cheap to verify.

N3 — Machine-readable entitlement and fee-schedule objects. Portable artifacts describing who is owed what under which license version, for simulators, auditors, and cross-network bridges.

N4 — External-use attestation and portal. Clickwrap (or equivalent) flows that bind authorized organizational representatives, record fee-schedule versions, and state consequences for copies obtained outside the portal.

N5 — Circular-dependency and duplicate-citation handling. Protocol rules for cycles and repeated citations so cascades neither loop forever nor double-pay unfairly.

N6 — Contribution quality / participation receipts. Bilateral signed receipts for reliable participation (distinct from stewardship grants), usable for reputation and governance weight without creating global farmable scores.

N7 — Cross-network recognition hooks. Declarations or bridges by which one P2P network recognizes another’s agents, resources, or reciprocity fulfilment for license purposes.

N8 — Low-fee nuisance defaults. Peer-governed default external fee schedules set low enough to invite commoners into the native environment while creating mild friction for extractive free-riding—not a high wall.

N9 — Sponsor versus contributor distinction. Capital that attracts attention without buying governance stays distinct from logged contribution that earns governance and benefit shares.

N10 — Market-interface firm (optional periphery). A limited-liability commercial interface for product liability and sales, contractually bound to share with the contribution ledger—without becoming the owner of the commons.

N11 — Simulation and audit tooling. Offline or sibling simulators for benefit redistribution and cascade stress tests before mainnet or production rules change.

N12 — Privacy-preserving selective disclosure. Ability to keep sensitive participation detail private while still proving stewardship grants and payment compliance to stewards or counsel.



### Implementation notes (any stack)

Map R1–R12 onto whatever primitives the stack already has: accounts and multisigs; NFTs or resource NFTs for covered resources; graphs or oracles for lineage; DAO modules for resource governance versus venture treasuries; CLA or contributor-agreement flows for stewardship grants; escrow or streaming payments for cascades. Do not collapse venture treasury governance into resource governance. Do not treat a token vote that can privatize the commons as compatible with a non-enclosable property regime. Prefer features that invite traditional open-source contributors into the network’s native contribution and benefit systems rather than forcing them through high external fees (Source 23).

This annex is a specification guide for builders of recognized P2P frameworks. It is not legal advice and does not certify that any particular implementation satisfies copyright, association, or consumer law in Canada or elsewhere (Source 24).

## Selected sources

Full evidence map: research_log.md in this post folder.

- About Licensing (Drive working draft — normative source): [https://docs.google.com/document/d/12E9LpzyZGY8WS8PnomUOicMgAhLC9Q2X2yoOmV0zsYs/edit](https://docs.google.com/document/d/12E9LpzyZGY8WS8PnomUOicMgAhLC9Q2X2yoOmV0zsYs/edit)
- Earlier sketch (wiki, historical): [https://ovn.world/index.php?title=OVN_license](https://ovn.world/index.php?title=OVN_license)
- Earlier sketch in repo (replaceable): [https://github.com/Sensorica/nondominium?tab=License-1-ov-file](https://github.com/Sensorica/nondominium?tab=License-1-ov-file)
- Legal structure: [https://ovn.world/index.php?title=Legal_structure](https://ovn.world/index.php?title=Legal_structure)
- Custodian: [https://ovn.world/index.php?title=Custodian](https://ovn.world/index.php?title=Custodian)
- Peer Production License: [https://wiki.p2pfoundation.net/Peer_Production_License](https://wiki.p2pfoundation.net/Peer_Production_License)
- Copyright Act (Canada): [https://laws-lois.justice.gc.ca/eng/acts/C-42/](https://laws-lois.justice.gc.ca/eng/acts/C-42/)
- Civil Code of Québec arts. 1440, 1444: Légis Québec
- CRA — Open source: [https://digital-strategy.ec.europa.eu/en/policies/cra-open-source](https://digital-strategy.ec.europa.eu/en/policies/cra-open-source)
- Nondominium repository: [https://github.com/Sensorica/nondominium](https://github.com/Sensorica/nondominium)
- Nondominium OVN License integration REQs (Source 26): [https://github.com/Sensorica/nondominium/blob/ovn-license-integration/documentation/requirements/post-mvp/ovn-license-integration.md](https://github.com/Sensorica/nondominium/blob/ovn-license-integration/documentation/requirements/post-mvp/ovn-license-integration.md)

