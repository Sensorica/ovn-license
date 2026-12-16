---
provenance:
  human_contribution: [brief, structural decisions, model corrections, diagram requests, all card decisions, Tibi's position relayed]
  assistant: claude (SoushAI, Claude Code)
  assistant_role: repository analysis, drafting, diagrams, decision cards, folding comments
  reviewed: true
  verification: repository facts checked with git and gh in session; legal reading unverified by counsel
---

# Licence OVN : *la 0.1 de Tibi vers main*

> **SoushAI analysis.** Drafted by Soushi's AI assistant, reviewed and shared by Soushi.

Tibi a poussé le 8 décembre à 21 h 48 la branche `writing/ovn-license-0.1` : le texte « OVN License 0.1 » (cadre commun, module logiciel, profil Nondominium) et tout le dossier d'écriture qui l'a produit.
Ce board compare ce texte à la v2.0 jamais fusionnée de la branche `v2.0`, trie les idées de la v2.0 qui manquent à la 0.1, et pose les questions du passage à `main` et de la remise à zéro des releases et des tags.
Soushi a tranché toutes les cartes le 9 décembre à 0 h 21 : elles sont repliées dans « Décidé ».
La PR [Sensorica/ovn-license#2](https://github.com/Sensorica/ovn-license/pull/2) est fusionnée par squash le 9 décembre à 20 h 20 (commit [8c335df](https://github.com/Sensorica/ovn-license/commit/8c335df)). Les étapes d'après la fusion attendent Soushi dans « Après la fusion », vérifiées le 15 décembre à 18 h.

```board-idea
headline: |
  La 0.1 change de nature.
  La v2.0 garde les clauses qui protègent.
detail: "La 0.1 n'est plus une licence logicielle avec un pie chart : c'est un cadre pour économies P2P, à deux voies (réseau P2P, usage externe) et deux couches de réciprocité. Elle a gagné l'architecture ; elle a perdu au passage le socle juridique classique que la v2.0 avait rédigé (garantie, responsabilité, terminaison, anti-contournement). Ce sont ces clauses-là qu'il faut ramener, adaptées, pas l'économie de la v2.0."
```

## Liens {wide}

- [Sensorica/ovn-license](https://github.com/Sensorica/ovn-license), dépôt public, branche par défaut `main`.
- [Branche writing/ovn-license-0.1](https://github.com/Sensorica/ovn-license/tree/writing/ovn-license-0.1), commit [fc8f0c5](https://github.com/Sensorica/ovn-license/commit/fc8f0c5) ; texte : [writing/OVN-license-0.1.md](https://github.com/Sensorica/ovn-license/blob/writing/ovn-license-0.1/writing/OVN-license-0.1.md).
- [Branche v2.0](https://github.com/Sensorica/ovn-license/tree/archive/v2.0), commit [826f614](https://github.com/Sensorica/ovn-license/commit/826f614) (24 février 2026), avec [LICENSE.md](https://github.com/Sensorica/ovn-license/blob/archive/v2.0/LICENSE.md), [CHANGELOG.md](https://github.com/Sensorica/ovn-license/blob/archive/v2.0/CHANGELOG.md), [RATIONALE.md](https://github.com/Sensorica/ovn-license/blob/archive/v2.0/RATIONALE.md).
- [Issue #1 « Must be completely revamped »](https://github.com/Sensorica/ovn-license/issues/1) de Tibi (7 décembre) et sa note dans le [README de main](https://github.com/Sensorica/ovn-license/blob/main/README.md).
- [Release v1.0](https://github.com/Sensorica/ovn-license/releases/tag/legacy-v1.0), seule release publiée, marquée « Latest ».
- Côté Nondominium : [issue #217](https://github.com/Sensorica/nondominium/issues/217) (adopter la v2.0 et un `pie-chart.json`), [issue #218](https://github.com/Sensorica/nondominium/issues/218) (valider le `pie-chart.json` en CI), branche [ovn-license-integration](https://github.com/Sensorica/nondominium/tree/ovn-license-integration) de Tibi, sans PR, qui porte les `REQ-OVN-*` cités par la 0.1.

## État des lieux {wide}

Trois lignes partent du même commit `87f496a` (« Add contribution guidelines ») et aucune n'a rejoint les autres.

```mermaid
%% caption: Les trois lignes du dépôt au 8 décembre
flowchart LR
  B["87f496a<br/>texte v1.0, spec, compat, exemples"]
  B --> V2["branche v2.0<br/>826f614 : texte v2.0<br/>jamais tagué"]
  B --> M["main<br/>a0e74a3 : README « obsolète »"]
  M --> W["writing/ovn-license-0.1<br/>fc8f0c5 : texte 0.1 + writing/"]
  T["tag v1.0, release Latest"] -.-> B0["f0db0b9<br/>même contenu, hors de main"]
```

```board-stickies
- title: main dit déjà qu'il est obsolète
  body: "Le 7 décembre, Tibi a ajouté en tête du README de main : « Do not take this as the canonical version », puis « The following is an old version ». main sert toujours la v1.0 (taux fixes de 0,5 % et 2 %)."
  kind: works
- title: La v2.0 n'a jamais été publiée
  body: "La branche v2.0 tient un seul commit, sans tag ni release. Le seul tag poussé est v1.0, et la release v1.0 est « Latest » sur GitHub. Un tag local spec-pie-chart-v0.1 existe sur ta machine, jamais poussé."
  kind: model
- title: La branche de Tibi est un dossier d'écriture
  body: "Elle ajoute 20 fichiers sous writing/ sans toucher à LICENSE.md : le texte 0.1 (616 lignes), un article d'analyse en trois lentilles (publish.md), les journaux de recherche et d'apport humain, les sources, un diagramme PNG de 927 Ko."
  so: "La fusionner telle quelle ne change pas la licence de main : il faut aussi remplacer LICENSE.md."
  kind: gotcha
- title: Les numéros ne disent rien, selon Tibi
  body: "Dans human_input_log.md, entrée 4 : les numéros 1.0 et 0.1 « do not mean anything as competing standards », et la source de référence est le Google Doc About Licensing. L'issue #1 dit pourtant que ce dépôt « should be the reference, but it is now behind »."
  so: "Avant de taguer, il faut décider qui fait foi : le dépôt ou le Google Doc."
  kind: risk
- title: La 0.1 cite un fichier absent de dev
  body: "La partie III renvoie à documentation/requirements/post-mvp/ovn-license-integration.md et aux REQ-OVN-*. Ce fichier n'existe que sur la branche ovn-license-integration de Nondominium (commit fd782f5 de Tibi, 5 décembre), sans PR."
  kind: gotcha
- title: Nondominium attend encore la v2.0
  body: "Les issues #217 et #218 visent la v2.0 et un pie-chart.json à la racine. Si la 0.1 devient la licence, ces deux issues sont à réécrire."
  kind: risk
```

## Deux licences, deux natures {wide}

```board-compare
left:
  title: v2.0 (branche v2.0, février 2026)
  who: "une licence logicielle autonome, de style copyleft"
  items:
    - déclencheur unique, l'Activité Transactionnelle
    - un Mécanisme de Distribution dans le code, protégé par l'anti-contournement (§5)
    - le pie-chart.json comme registre des parts
    - exclusions larges, dont l'usage interne non transactionnel
    - socle juridique complet, garantie, responsabilité, terminaison, survie
    - SPDX LicenseRef-OVN-Digital-2.0
right:
  title: 0.1 (branche de Tibi, décembre 2026)
  who: "un cadre commun plus des modules par type d'artefact"
  items:
    - deux voies, réseau P2P reconnu ou usage externe sous contrat
    - deux couches, pool monétaire automatique et engagements stigmergiques
    - comptabilité des contributions, lignée, kit minimal de fork
    - l'usage interne d'une organisation devient usage externe payant
    - intendant juridique et Commons Stewardship Grant pour agir en justice
    - SPDX LicenseRef-OVN-0.1, pas de clause de garantie ni de terminaison
between: "même but, autre architecture"
```

```mermaid
%% caption: La cascade de la 0.1 dans Nondominium, chaque flèche nommée
flowchart TB
  G["Revenu du Group<br/>wallet Unyt ou Custodian"] -- "1. prélève X % d'abord" --> P1["Couche 1 : pool amont"]
  G -- "2. le reste suit la BRA du Group" --> GB["BRA du Group<br/>affiliés, loyer, matériel"]
  P1 -- "rang 1 : la plus grande part" --> A["NDO A<br/>dépendance citée"]
  P1 -- "rang 2 : part plus petite" --> B["NDO B<br/>autre dépendance citée"]
  P1 -- "rang 3 : classé comme les autres" --> PR["NDO du protocole<br/>dépendance universelle"]
  A -- "sa part entre dans" --> AB["BRA du NDO A"]
  AB -- "rémunère" --> AC["contributeurs de A<br/>personnes ou Groups"]
  AB -- "retient" --> AF["fonds du NDO A"]
  AB -- "prélève X % pour" --> C["NDO C<br/>dépendance de A"]
  C -- "recommence la cascade" --> CB["BRA du NDO C"]
  B -- "sa part entre dans" --> BB["BRA du NDO B<br/>contributeurs, fonds, cascade"]
  PR -- "sa part entre dans" --> PB["BRA du protocole"]
  A -. "couche 2 : publie un besoin" .-> I["Intent sur A"]
  G -. "couche 2 : le Group s'engage sur sa dépendance directe et réalise" .-> I
  I -. "la réalisation émet des PPR" .-> PP["PPR aux agents individuels<br/>membres du Group, jamais au NDO"]
  G -. "plus rare : engagement sur C, dépendance de dépendance" .-> C
```

```board-stickies
- title: Comment le pool se partage entre dépendances
  body: "La gouvernance du Group classe ses dépendances de premier niveau, puis une forme de distribution répartit le pool selon le rang : par défaut une courbe de type Zipf, où chaque rang reçoit moins que le précédent (PARAM-02 et PARAM-03). Le NDO du protocole est classé et pondéré comme les autres, sans part fixe. Les rangs de la figure sont un exemple."
  kind: model
```

```mermaid
%% caption: Le modèle de la 0.1 en entités, avec leur nom dans Nondominium (partie III)
erDiagram
  GROUP ||--o{ CONTRIBUTION : "enregistre, signée par l'auteur"
  GROUP ||--|| SETTLEMENT_RAIL : "reçoit l'argent par"
  GROUP }o--o{ NDO : "travaille sur, cite (dépendance)"
  NDO ||--o{ CONTRIBUTION : "accepte, transférées du Group"
  NDO ||--|| BRA : "redistribue selon"
  GROUP ||--|| BRA : "redistribue selon"
  NDO }o--o{ NDO : "dépend de (NdoHardLink)"
  NDO ||--|| SETTLEMENT_RAIL : "reçoit l'argent par"
  NDO ||--o| LEGAL_STEWARD : "désigne"
  CONTRIBUTION ||--o| STEWARDSHIP_GRANT : "placée sous licence par"
  STEWARDSHIP_GRANT }o--|| LEGAL_STEWARD : "confère le droit d'agir à"
  NDO ||--o{ INTENT : "publie (couche 2)"
  INTENT ||--o{ COMMITMENT : "reçoit"
  GROUP ||--o{ COMMITMENT : "s'engage (couche 2)"
  COMMITMENT ||--o{ PPR : "réalisé, produit"
  GROUP ||--o{ AGENT : "réunit"
  AGENT ||--o{ PPR : "reçoit, par son Group"
  EXTERNAL_USER ||--o{ EXTERNAL_USE_AGREEMENT : "signe"
  EXTERNAL_USE_AGREEMENT }o--|| NDO : "autorise l'usage de"
```

```board-stickies
- title: Lire le modèle en entités
  body: "NDO = artefact couvert, Group = contexte économique, BRA = règle de redistribution (Agreement, GovernanceRule ou Smart Agreement Unyt), SETTLEMENT_RAIL = wallet Unyt ou compte fiat du Custodian, LEGAL_STEWARD = Custodian ou représentant nommé par la gouvernance. Correspondances tirées de la partie III, §1 de la 0.1."
  kind: model
```

```board-stickies
- title: Selon Tibi, tout est pris en compte
  body: "D'après Tibi, chaque point de la v2.0 a été pris en compte dans la 0.1, sauf les exclusions larges, en particulier l'usage interne non transactionnel, qu'il a discuté et requalifié en usage externe."
  so: "Côté texte, la 0.1 ne contient ni garantie, ni terminaison, ni « version ultérieure », ni anti-contournement (recherche faite dans OVN-license-0.1.md) : ce sont ces clauses que LICENSE.md doit ajouter."
  kind: model
```

```board-stickies
- title: En couche 2, c'est le Group qui s'engage
  body: "Correction de Soushi (8 décembre, 23 h 10 et 23 h 12) : l'engagement sur un besoin publié est pris par un Group, pas par un NDO, et surtout envers ses dépendances directes ; un engagement plus loin dans la cascade reste possible mais marginal. Les PPR vont aux agents individuels, par leur Group, jamais aux NDO (23 h 17). Le texte 0.1 dit autre chose en partie III, §2 (« NDO A's governance browses dep Intents… Creates Commitment »)."
  so: "Une correction à porter dans le texte 0.1 avant la PR."
  kind: gotcha
```

## Idées de la v2.0 absentes de la 0.1 {wide}

Chaque sticky nomme la clause de la v2.0, ce que la 0.1 en garde, et ce qui manque. Les cartes plus bas tranchent lesquelles reviennent.

```board-stickies
- title: Garantie et responsabilité (v2.0 §9)
  body: "La 0.1 n'a aucune clause « as is », aucune limitation de responsabilité, rien sur un mécanisme de distribution qui se trompe. Toute licence logicielle publiée en porte une."
  so: "Le manque le plus net : sans elle, un contributeur reste exposé."
  kind: risk
- title: Terminaison, réintégration, survie (v2.0 §8)
  body: "La 0.1 a un délai de remède de 30 jours mais ne dit jamais ce qui arrive aux droits d'un contrevenant : ni terminaison, ni réintégration, ni survie des obligations après la fin."
  so: "Sans terminaison, l'intendant juridique n'a rien à faire valoir sinon un contrat."
  kind: risk
- title: Anti-contournement du mécanisme (v2.0 §5)
  body: "La v2.0 interdit de retirer, désactiver ou contourner le mécanisme de distribution, y compris par contrat. La 0.1 interdit d'effacer la lignée (§11) mais rien n'interdit un fork qui garde la lignée et retire le pool de couche 1 du code."
  kind: idea
- title: Un plancher non nul (v2.0 §5e)
  body: "La v2.0 interdit un taux « functionally equivalent to zero ». Dans la 0.1, PARAM-01 est entièrement gouverné : une gouvernance capturée peut le mettre à zéro sans enfreindre le texte."
  kind: idea
- title: Le réseau qui valide (v2.0 §4b)
  body: "La v2.0 écrit qu'un nœud qui retire le mécanisme produit des données incompatibles et finit sur un fork séparé. C'est exactement ce que tu as posé avec Tibi le 17 novembre (le fork d'un NDO valide l'héritage du pie chart). La 0.1 ne s'appuie que sur la preuve et l'intendant (§16)."
  so: "Le levier que vous avez choisi en séance manque au texte."
  kind: idea
- title: Bonne foi et panne technique (v2.0 §7a, §7d)
  body: "La 0.1 garde le délai de remède et le seuil de minimis, mais pas la présomption de bonne foi ni l'exonération quand le pool tombe en panne (bogue, réseau)."
  kind: idea
```

```board-stickies
- title: Contributeur injoignable (v2.0 §3d)
  body: "La v2.0 règle le cas : 90 jours d'effort documenté, puis ajustement des parts, l'ancienne part restant dans l'historique. La 0.1 traite le placeholder d'un projet externe, pas le contributeur interne qui disparaît."
  so: "Soushi (9 décembre, 0 h 07) : par défaut, sa part pourrait aller au fonds du NDO, mais c'est économiquement complexe, donc un paramètre configurable (un PARAM de plus), pas une règle fixe."
  kind: works
- title: « Ou toute version ultérieure » (v2.0 §10)
  body: "La 0.1 ne dit pas comment une œuvre passe à la 0.2. Pour un brouillon qui va bouger vite, c'est la clause qui évite de re-licencier chaque dépôt à chaque version."
  kind: idea
- title: Qui paie pour améliorer ou tester l'œuvre ? (v2.0 §6a, §6e)
  body: "Exemple : une coop hors du réseau P2P installe Nondominium chez elle pour corriger un bogue et proposer le correctif, ou pour vérifier qu'il parle à son propre logiciel. Dans la 0.1, c'est un usage interne d'organisation, donc un usage externe soumis au contrat et aux frais. La v2.0 exemptait ces deux cas : le travail qui améliore l'œuvre et les tests d'interopérabilité."
  so: "La question : faut-il exempter ces deux cas dans la 0.1, alors que l'usage interne ordinaire reste payant ?"
  kind: idea
- title: Le pie-chart.json et sa spec
  body: "La spec v0.1, son schéma JSON et six exemples vivent dans spec/ et examples/. La 0.1 ne nomme plus aucun fichier : le kit minimal de fork demande « un registre de contribution et de lignée » généré par l'outil."
  so: "Hors réseau P2P (un dépôt GitHub ordinaire), le pie-chart.json peut devenir ce registre portable."
  kind: model
- title: Compatibilité et double licence CAL-1.0
  body: "La v2.0 a cinq analyses (CAL-1.0, GPLv3, AGPLv3, MIT et Apache) et propose la double licence avec CAL-1.0 pour les hApps Holochain. La 0.1 dit seulement de vérifier ses droits (§13)."
  so: "Soushi : la licence OVN ne vise pas que Holochain. La question devient : pour un NDO qui est une application Holochain, que faire de la CAL-1.0 ? (carte plus bas)"
  kind: model
- title: Le dossier de raisons et le journal des limites
  body: "RATIONALE.md et les « Known Issues » du CHANGELOG disaient pourquoi chaque choix, et ce qui restait fragile. La 0.1 marque ses inconnues UNVERIFIED dans le texte, mais n'a pas de fichier qui les rassemble."
  so: "Soushi (0 h 07) : on peut le ranger, avec la v2.0, dans l'archive."
  kind: works
```

## Ce que la 0.1 a dépassé exprès {wide}

À ne pas ramener : ce sont des choix contraires, pas des oublis.

```board-stickies
- title: L'usage interne exempté
  body: "La v2.0 exempte l'usage interne non transactionnel (§6b). La 0.1 le requalifie en usage externe, « not fundamentally differentiated by sector », pour fermer la porte au passager clandestin organisationnel."
  kind: works
- title: Un seul déclencheur transactionnel
  body: "La v2.0 n'oblige qu'à l'Activité Transactionnelle. La 0.1 oblige à la réciprocité dès l'usage dans un réseau P2P, sous des formes non monétaires possibles."
  kind: works
- title: Les taux fixes de la v1.0
  body: "0,5 % et 2 % ont disparu dès la v2.0 ; la 0.1 en fait des paramètres gouvernés (PARAM-01). Les deux versions sont d'accord, rien à ramener."
  kind: works
- title: Le pie chart comme unique registre
  body: "La 0.1 confie les parts à la comptabilité des contributions et aux PPR. Le fichier peut revenir comme format d'export, pas comme source."
  kind: works
```

## Le passage à main {wide}

Décidé par Soushi le 8 décembre à 22 h 26 :

```board-stickies
- title: Le dépôt fait foi
  body: "À partir de maintenant, le dépôt et ses releases sont la source de vérité de la licence OVN. Le Google Doc About Licensing et le wiki ovn.world deviennent des ateliers ou des miroirs."
  kind: works
- title: Les REQ-OVN deviennent une annexe du dépôt
  body: "ovn-license-integration.md (REQ-OVN-*, PARAM-*), aujourd'hui sur la branche ovn-license-integration de Nondominium, entre dans ce dépôt comme annexe, pour que la partie III de la 0.1 cite un fichier qui existe."
  kind: works
- title: "Réécrire #217 et #218 pour la 0.1"
  body: "Les issues Nondominium #217 (adopter la licence) et #218 (valider le fichier en CI) sont à réécrire pour viser la v0.1 au lieu de la v2.0."
  kind: works
- title: Deux textes, deux rôles
  body: "LICENSE.md sera la version juridique finale : la 0.1 plus le jargon juridique de la v2.0 retenu. Le texte 0.1 actuel reste comme référence, parce qu'il présente mieux les intentions sans être trop chargé."
  kind: works
- title: writing/ reste, versionné
  body: "Le dossier writing/ est gardé comme archive et surface de travail, un sous-dossier par version. Une fois tranché ce qu'on reprend de la v2.0, writing/ est mis à jour avec ces ajouts, pour versionner ce qu'on garde."
  kind: works
```

Proposition de forme, à confirmer par les cartes : une PR de `writing/ovn-license-0.1` vers `main` qui fait de la 0.1 la licence du dépôt, range l'ancien, et reprend les clauses retenues.

```mermaid
%% caption: Une forme possible de la PR vers main
flowchart TB
  W["writing/ovn-license-0.1"] --> PR["PR vers main"]
  PR --> L["LICENSE.md juridique<br/>0.1 + jargon v2.0 retenu"]
  PR --> H["history/ : v1.0 et v2.0<br/>texte, changelog, rationale"]
  PR --> S["spec/ et compatibility/<br/>mis à jour ou archivés"]
  PR --> A["writing/v0.1/ : texte lisible,<br/>article, sources, ajouts v2.0"]
  PR --> R["README et CHANGELOG réécrits"]
  L --> T["tag v0.1.0, release « draft »"]
```

## Les releases et les tags {wide}

```board-stickies
- title: Ce qui existe
  body: "Sur GitHub : le tag v1.0 et sa release « Latest ». Le tag pointe sur f0db0b9, un jumeau de 87f496a qui n'est pas dans l'historique de main. Localement seulement : le tag spec-pie-chart-v0.1. Aucun tag v2.0."
  kind: model
- title: Repartir de 0.1 sous un v1.0 existant
  body: "Un tag v0.1.0 publié après v1.0 se trie plus bas : GitHub et les outils semver montreront v1.0 comme la plus récente tant qu'elle reste « Latest »."
  so: "Il faut au moins retirer « Latest » de v1.0, ou renommer ou supprimer le tag."
  kind: gotcha
- title: Renommer les anciens tags
  body: "Soushi (0 h 11) : les anciens tags sont renommés pour ne pas entrer en conflit avec la vraie 1.0 à venir. v1.0 prend un nom d'archive (par exemple legacy-v1.0), et sa release perd « Latest »."
  kind: works
- title: Dire le redémarrage du versionnage
  body: "Soushi (0 h 11) : le redémarrage du versionnage sémantique à partir de la 0.1 est écrit noir sur blanc (README, CHANGELOG, notes de release), pour qu'aucun lecteur ne confonde ce nouveau point de départ avec l'ancienne v1.0 ou la v2.0."
  kind: works
- title: Supprimer un tag publié
  body: "Le dépôt est public : un lien vers releases/tag/v1.0 cassera. Un renommage en legacy-v1.0 garde l'historique et libère la numérotation."
  kind: risk
```

## Décidé {wide}

Les onze cartes tranchées par Soushi le 9 décembre à 0 h 21, chacune sur l'option proposée.

```board-stickies
- title: Nom et numéros
  body: "« OVN License », SPDX LicenseRef-OVN-0.1, tags v0.1.0, v0.2.0… ; la 1.0 viendra après revue juridique. Les anciens tags sont renommés et le redémarrage du versionnage est écrit partout."
  kind: works
- title: La branche v2.0
  body: "Tag d'archive archive/v2.0, puis suppression de la branche."
  kind: works
- title: Le texte lisible
  body: "writing/v0.1/OVN-license-0.1.md, lié depuis le README ; LICENSE.md porte la version juridique."
  kind: works
- title: Clauses de la v2.0 reprises dans LICENSE.md
  body: "Garantie et responsabilité adaptées au cadre commun ; terminaison, réintégration et survie branchées sur le §16 et l'intendant ; anti-contournement du pool de couche 1 et plancher non nul ; validation par le réseau comme premier levier du §16 ; bonne foi, panne technique et « version ultérieure »."
  kind: works
- title: Deux exclusions de l'usage externe
  body: "Améliorer l'œuvre (y compris par subvention) et tester l'interopérabilité ne déclenchent ni contrat ni frais ; l'usage interne ordinaire reste externe."
  kind: works
- title: Le pie-chart.json
  body: "Refait comme format d'export du kit minimal de fork (R12), portable hors réseau P2P ; #217 et #218 réécrites en conséquence."
  kind: works
- title: Profil Holochain
  body: "Un profil Holochain recommande la double licence OVN + CAL-1.0 ; la licence OVN reste générale."
  kind: works
```

## Le plan de la PR {wide}

Exécuté : la PR [Sensorica/ovn-license#2](https://github.com/Sensorica/ovn-license/pull/2), ouverte en brouillon le 9 décembre à 2 h 09, fusionnée par squash à 20 h 20 (commit [8c335df](https://github.com/Sensorica/ovn-license/commit/8c335df), co-signé par Tibi). La branche release/v0.1 et son worktree sont supprimés.

```board-stickies
- title: Les fichiers sur main
  body: "writing/v0.1/ ; LICENSE.md = la 0.1, les clauses retenues de la v2.0 et la correction de la partie III §2 (le Group s'engage, les PPR vont aux agents) ; history/v1.0 et history/v2.0 ; annexes/ avec le fichier REQ-OVN de Nondominium ; spec/ refaite pour le kit de fork ; compatibility/CAL-1.0.md en profil Holochain ; README et CHANGELOG réécrits."
  kind: works
- title: Quatre clauses vont plus loin que la v2.0
  body: "Le préavis de terminaison donné par l'intendant, le registre de réintégration, une survie plus large et la portée de la validation par le réseau. Elles sont listées dans la PR pour Tibi ; rien ne montre qu'il les a relues."
  kind: risk
- title: Fait le 15 décembre à 18 h 30
  body: "Le tag v1.0 est renommé legacy-v1.0 (même commit f0db0b9) et sa release suit le nouveau tag. Le tag archive/v2.0 pointe sur 826f614 et la branche v2.0 est supprimée. La branche writing/ovn-license-0.1 reste, le tag v0.1.0 attend Tibi, et les issues 217 et 218 attendent leurs brouillons ici."
  kind: works
- title: « Latest » ne part pas
  body: "GitHub a accepté le retrait de « Latest », mais la release legacy-v1.0 reste « Latest » : c'est la seule release complète du dépôt. Elle le restera tant qu'aucune autre release complète n'existe ; une pre-release v0.1.0 ne la remplacera pas."
  kind: gotcha
```

## Après la fusion {wide}

Chaque étape est publique ou destructive : SoushAI ne la lance que sur la réponse de Soushi.

```board-decisions
- q: "Poser le tag v0.1.0 et sa release ?"
  context: "Tag v0.1.0 sur 8c335df, release marquée pre-release, avec une note qui dit que le versionnage sémantique repart de la 0.1 et que la 1.0 viendra après revue juridique."
  options:
    - pick: "Oui, maintenant"
      effect: "SoushAI pousse le tag et publie la release pre-release."
    - pick: "Attendre la relecture de Tibi"
      effect: "Rien n'est publié tant que Tibi n'a pas relu les quatre clauses."
  lean: 0
  lean_why: "Le texte est déjà sur main et marqué UNVERIFIED ; une pre-release le dit, et Tibi peut relire pour une 0.1.1."
  picked: 1
  answer: "Soushi, 15 décembre à 18 h 25 : attendre la relecture de Tibi."
- q: "Renommer le tag v1.0 en legacy-v1.0 ?"
  context: "La release v1.0 perd « Latest » et suit le tag renommé. Le dépôt est public : le lien releases/tag/v1.0 cassera."
  options:
    - pick: "Renommer et retirer « Latest »"
      effect: "La numérotation est libre pour la vraie 1.0 ; l'ancien lien casse."
    - pick: "Garder v1.0, retirer seulement « Latest »"
      effect: "Aucun lien ne casse, mais v1.0 restera en conflit avec la future 1.0."
  lean: 0
  lean_why: "Soushi a déjà tranché le 9 décembre à 0 h 11 que les anciens tags sont renommés."
  picked: 0
  answer: "Soushi, 15 décembre à 18 h 25 : renommer et retirer « Latest »."
- q: "Archiver puis supprimer la branche v2.0 ?"
  context: "Tag archive/v2.0 sur 826f614, puis suppression de la branche v2.0, en local et sur GitHub. Son contenu est aussi copié dans history/v2.0 sur main."
  options:
    - pick: "Oui"
      effect: "SoushAI pousse archive/v2.0, puis supprime la branche."
    - pick: "Garder la branche"
      effect: "Rien ne change."
  lean: 0
  lean_why: "Décidé le 9 décembre ; le tag garde le commit atteignable."
  picked: 0
  answer: "Soushi, 15 décembre à 18 h 25 : oui."
- q: "Supprimer la branche writing/ovn-license-0.1 ?"
  context: "Le plan ne la prévoyait pas. La PR l'a absorbée par squash ; le commit fc8f0c5 de Tibi ne reste atteignable que par cette branche."
  options:
    - pick: "Tag archive/writing-0.1, puis supprimer"
      effect: "Le commit de Tibi reste atteignable par le tag."
    - pick: "Garder la branche"
      effect: "Rien ne change."
    - pick: "Demander à Tibi"
      effect: "SoushAI ne touche à rien avant sa réponse."
  lean: 2
  lean_why: "C'est la branche de Tibi, pas celle de Soushi."
  picked: 1
  answer: "Soushi, 15 décembre à 18 h 25 : garder la branche."
- q: "Que faire de « Latest » sur la release legacy-v1.0 ?"
  context: "Seule release complète du dépôt, elle reste « Latest » malgré le retrait demandé. Le tag v0.1.0 attend la relecture de Tibi."
  options:
    - pick: "Publier v0.1.0 en release complète, pas en pre-release"
      effect: "v0.1.0 devient « Latest » le jour où elle sort ; le texte reste marqué UNVERIFIED dans la release."
    - pick: "Marquer legacy-v1.0 comme pre-release"
      effect: "« Latest » disparaît dès maintenant ; l'ancienne licence porte une étiquette qui ne la décrit pas."
    - pick: "Laisser ainsi jusqu'à la 1.0"
      effect: "Rien ne change ; la page des releases montre la v1.0 comme la plus récente."
  lean: 0
  lean_why: "La 0.1 est la licence de main ; c'est elle que la page des releases doit montrer, et la mention UNVERIFIED dit ce qu'il faut."
- q: "Réécrire les issues 217 et 218 de Nondominium ?"
  context: "Elles visent la v2.0 et un pie-chart.json à la racine. Décidé le 9 décembre : le pie-chart.json devient le format d'export du kit minimal de fork (R12). SoushAI rédige les nouveaux corps avec l'en-tête de divulgation."
  options:
    - pick: "Rédiger et poster"
      effect: "SoushAI réécrit titres et corps sur GitHub."
    - pick: "Rédiger ici d'abord"
      effect: "Les brouillons arrivent sur ce board ; Soushi relit avant la publication."
  lean: 1
  lean_why: "Ce sont des corps publics sur un dépôt partagé avec Tibi."
  picked: 1
  answer: "Soushi, 15 décembre à 18 h 25 : rédiger ici d'abord."
```

---

## Provenance {wide}

**Question.** Comment faire passer la version 0.1 de Tibi sur `main` et repartir de là pour les releases et les tags, sans perdre aucune bonne idée de la branche v2.0 ?

**Apport humain.** Soushi a lancé le travail le 8 décembre à 22 h : comparer la branche de Tibi à la v2.0, amener la 0.1 sur `main`, remettre les releases et les tags à zéro, ne perdre aucune bonne idée de la v2.0, et trier ces idées dans un brainstorm.
Sur ce board, entre 22 h 26 et 0 h 21, il a épinglé quatorze commentaires, écrit deux commentaires généraux et un message, puis tranché les onze cartes ; le 15 décembre à 18 h 25, il a tranché les cinq cartes « Après la fusion ».
Ses commentaires portent les décisions de structure : le dépôt et ses releases font foi ; `LICENSE.md` devient la version juridique finale avec le jargon de la v2.0, et le texte de Tibi reste la référence lisible des intentions ; `writing/` garde un dossier par version ; le fichier REQ-OVN de Nondominium entre comme annexe ; les anciens tags sont renommés et le redémarrage du versionnage est écrit noir sur blanc.
Il a transmis la position de Tibi : toute la v2.0 a été prise en compte, sauf l'exclusion large de l'usage interne non transactionnel.
Il a corrigé le modèle : c'est le Group qui s'engage en couche 2, surtout envers ses dépendances directes, et les PPR vont aux agents individuels par leurs Groups, jamais aux NDO.

**Comment cela a façonné le texte.** La correction sur la couche 2 a fait redessiner les figures 2 et 3, et a fait voir que la partie III §2 du texte 0.1 disait l'inverse ; la correction est passée dans `LICENSE.md` avec la PR #2.
Ses demandes sur les diagrammes (mieux voir la cascade, nommer chaque flèche, essayer un diagramme entités-relations, ajouter un NDO B) ont donné la cascade sur trois niveaux de la figure 2, le partage du pool par rang et le diagramme entités-relations de la figure 3.
Son « Ce n'est pas clair » sur les exclusions de développement et d'interopérabilité a fait réécrire la carte autour d'un exemple concret.
Sa remarque sur le contributeur injoignable (le fonds du NDO par défaut, mais configurable vu la complexité économique) est devenue PARAM-09 ; sa question sur la CAL-1.0 pour les NDO qui sont des applications Holochain est devenue la carte du profil Holochain ; « On peut le ranger » a envoyé `RATIONALE.md` dans l'archive.
Les onze réponses du 9 décembre suivent toutes l'option que l'assistant recommandait ; le 15 décembre, il s'en est écarté deux fois : attendre la relecture de Tibi avant le tag v0.1.0, et garder la branche `writing/ovn-license-0.1`.

**Apport de l'assistant.** SoushAI, l'assistant IA de Soushi (Claude, dans Claude Code), a lu les branches `main`, `v2.0` et `writing/ovn-license-0.1` avec git, l'issue #1 avec gh, le journal de la séance au Lab avec Tibi et la branche `ovn-license-integration` de Nondominium.
Il a écrit tout le texte du board : l'état des lieux, la comparaison, les stickies, les diagrammes, les cartes de décision avec leurs options et ses recommandations, puis le plan de la PR.
Il a replié chaque commentaire et chaque réponse dans le board au fil de la soirée, sous la supervision de Soushi, et a délégué une tâche à un sous-agent.

**État de vérification.** Les faits sur le dépôt (commits, branches, tags, fichiers, issues) ont été lus avec git et gh pendant les sessions ; ceux de « Après la fusion » ont été revérifiés le 15 décembre.
Aucune page web n'a été consultée.
La lecture juridique (ce que la v2.0 apporte, ce qui manque à la 0.1) est l'analyse de l'assistant, tranchée par Soushi mais relue par aucun juriste : les clauses restent UNVERIFIED.
Les positions prêtées à Tibi viennent de Soushi et de `human_input_log.md`, pas de Tibi directement.
Les mêmes apports sont consignés dans [`human_input_log.md`](human_input_log.md) (entrées 24 à 26), [`methodology_and_human_contribution.md`](methodology_and_human_contribution.md) et [`research_log.md`](research_log.md) (sources 29 et 30).

Sacha Pignot, Montréal, 15 décembre 2026.
