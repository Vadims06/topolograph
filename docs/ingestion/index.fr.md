---
description: "Les quatre façons d'alimenter Topolograph en base d'états de liens OSPF ou IS-IS : fichier texte, ou watcher via GRE, Pure L2 (macvlan) ou BGP-LS, comparées."
---

# Importer la topologie

Tout ce que fait Topolograph part de votre base de données d'état de liens. Il
existe quatre façons de l'importer — choisissez celle qui correspond au niveau
d'implication que vous souhaitez.

```mermaid
flowchart LR
    subgraph Network
      R[Routeur<br/>OSPF / IS-IS]
    end
    R -->|copier/coller<br/>show ... database| F[Fichier texte]
    R -->|adjacence OSPF/IS-IS<br/>via GRE| W1[Watcher]
    R -->|adjacence OSPF/IS-IS<br/>dans le segment L2| W3[Watcher]
    R -->|session BGP-LS| W2[Watcher]
    F --> T[Topolograph]
    W1 --> T
    W3 --> T
    W2 --> T
```

## Choisir une méthode

<div class="grid cards" markdown>

-   :material-file-document-outline:{ .lg .middle } __Import de fichier texte__

    ---

    Copiez la sortie `show ... database` d'**un seul** routeur et importez-la.
    Rien à déployer ; rien ne touche au réseau.

    **Idéal pour :** audits, analyses ponctuelles, planification hors ligne de
    scénarios hypothétiques.

    [:octicons-arrow-right-24: Import de fichier texte](text-file.md)

-   :material-tunnel:{ .lg .middle } __Session GRE__

    ---

    Un Watcher établit une adjacence OSPF/IS-IS via un **tunnel GRE** et
    transmet les changements d'état de liens en direct. Fonctionne avec tout
    routeur capable de construire un tunnel GRE.

    **Idéal pour :** surveillance continue d'un réseau existant.

    [:octicons-arrow-right-24: Session GRE](gre.md)

-   :material-ethernet:{ .lg .middle } __Session Pure L2 (macvlan)__

    ---

    Un Watcher rejoint une interface existante de l'hôte avec une seconde adresse
    MAC et établit une adjacence OSPF/IS-IS sur ce segment. **Aucun tunnel.**

    [:octicons-arrow-right-24: Pure L2 (macvlan)](#pure-l2-macvlan)

-   :material-transit-connection-variant:{ .lg .middle } __Session BGP-LS__

    ---

    Le routeur exporte sa topologie OSPF/IS-IS via **BGP-LS** vers le Watcher.
    **Aucun tunnel, aucune adjacence IGP.**

    **Idéal pour :** les routeurs qui prennent déjà en charge BGP-LS.

    [:octicons-arrow-right-24: Session BGP-LS](bgp-ls.md)

</div>

## En un coup d'œil

| | Fichier texte | Session GRE | Session Pure L2 | Session BGP-LS |
| --- | --- | --- | --- | --- |
| Mises à jour en direct | ❌ instantané uniquement | ✅ | ✅ | ✅ |
| Déployer un Watcher | ❌ | ✅ | ✅ | ✅ |
| Tunnel requis | — | ✅ GRE | ❌ | ❌ |
| Config du routeur | aucune | tunnel GRE + OSPF/IS-IS | OSPF/IS-IS point à point sur l'interface | export BGP-LS |
| Transporte les attributs TE | ✅ (LSA opaque) | ✅ | ✅ | ✅ |
| Adapté à la surveillance/alerte | ❌ | ✅ | ✅ | ✅ |

!!! tip "Import programmatique"
    Toutes les méthodes placent un instantané de topologie au même endroit.
    Vous pouvez aussi transmettre le texte de la LSDB via l'
    [API REST et le SDK Python](../automation/python-sdk.md) — y compris en
    la collectant automatiquement depuis vos équipements via SSH.

## Pure L2 (macvlan) { #pure-l2-macvlan }

- **Hôte du watcher :** une interface dans le segment L2 du routeur, par exemple
  `ens192` ou l'interface VLAN `ens192.100`, et le module noyau `macvlan`. Un
  seul watcher par interface parente.
- **Commutateur ou hyperviseur :** le port doit accepter la seconde adresse MAC
  du watcher (sur VMware : promiscuous mode ou forged transmits).
- **Routeur :** type de réseau point à point sur l'interface de ce segment
  ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)) :
  `ip ospf network point-to-point` ou `isis network point-to-point`, et la même
  MTU que du côté du watcher.

Ajoutez un watcher sur **Supervision**, choisissez **Pure L2 (macvlan)** et
utilisez l'exemple de configuration du routeur affiché par la page. Le filtre
d'annonces est toujours actif dans ce mode.

## Qu'en est-il de la surveillance ?

Les sessions GRE, Pure L2 et BGP-LS sont assurées par **OSPF Watcher** et
**IS-IS Watcher**. Un Watcher alimente le graphe et enregistre chaque changement
comme un événement, consultable par recherche et source d'alertes, voir
[Surveillance en temps réel](../monitoring/index.md).
