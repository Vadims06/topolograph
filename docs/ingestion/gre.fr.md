---
description: "Mode GRE des Watchers OSPF et IS-IS : une adjacence sur tunnel GRE transmet en direct les changements d'état de liens à Topolograph, avec un filtre d'annonces."
---

# Session GRE

En **mode GRE**, un Watcher établit une véritable adjacence OSPF/IS-IS avec l'un
de vos routeurs via un **tunnel GRE**
([RFC 2784](https://datatracker.ietf.org/doc/html/rfc2784)) et envoie chaque
changement d'état de liens à Topolograph. Contrairement à un fichier texte, il
s'agit d'un flux *en direct* : le graphe et la chronologie des événements se
mettent à jour à mesure que le réseau change.

```mermaid
flowchart LR
    R[Routeur] <-->|tunnel GRE<br/>adjacence OSPF / IS-IS| W[Watcher<br/>FRR + filtre d'annonces]
    W -->|instantané + événements| T[Topolograph]
```

## Fonctionnement

- Le Watcher exécute FRR dans son propre espace de noms réseau, il ne modifie
  donc ni le routage de l'hôte ni les autres watchers.
- FRR établit une adjacence OSPF ou IS-IS avec votre routeur à travers le tunnel,
  et le routeur inonde sa base d'états de liens vers lui comme vers n'importe
  quel voisin.
- Le Watcher transforme chaque changement en événement pour Topolograph.

!!! warning "Le Watcher est passif"
    Un filtre d'annonces sur le tunnel du watcher rejette tout ce que FRR
    annoncerait au-delà du réseau du tunnel du watcher lui-même. Voir
    [Mode écoute seule](../monitoring/ospf-watcher.md#listen-only-mode-xdp).

## 1. Ajouter le watcher

Sur **Supervision**, appuyez sur **+ Ajouter un watcher**, choisissez **OSPF
Watcher** ou **IS-IS Watcher**, puis **GRE**, et renseignez les adresses.
Exécutez sur l'hôte du watcher la commande affichée par la page. Voir
[installation d'un watcher](../monitoring/index.md#deployment-sizes).

L'hôte a besoin du module noyau `ip_gre`, et son pare-feu doit autoriser GRE
(protocole IP 47) depuis le routeur. Le bundle Docker compose demande aussi
`iptables` et `conntrack`.

## 2. Configurer le tunnel sur le routeur

La page affiche la configuration avec vos adresses renseignées. Exemple Cisco IOS
pour OSPF :

```text
interface Tunnel0
 ip address <tunnel-ip-on-router> 255.255.255.252
 tunnel mode gre ip
 tunnel source <router-ip>
 tunnel destination <watcher-host-ip>
 ip ospf <process-id> area <area>
 ip ospf network point-to-point
```

Pour IS-IS, utilisez `ip router isis <name>` et `isis network point-to-point` sur
le tunnel.

## 3. Vérifier l'adjacence

Sur le routeur :

```text
show ip ospf neighbor      # OSPF
show isis neighbor         # IS-IS
```

Le watcher apparaît comme voisin, et sur **Supervision** son statut passe à
**connecté**. Sinon, voir la section dépannage de la page
[OSPF Watcher](../monitoring/ospf-watcher.md#troubleshooting).

## GRE vs BGP-LS

Le mode GRE nécessite un tunnel et une adjacence IGP par aire OSPF ou aire L1
IS-IS. Si vos routeurs peuvent exporter la topologie via **BGP-LS**, ce mode ne
demande ni l'un ni l'autre. Si l'hôte du watcher a une interface dans le segment
L2 du routeur, [Pure L2 (macvlan)](index.md#pure-l2-macvlan) n'a pas besoin de
tunnel.

[:octicons-arrow-right-24: Comparer avec BGP-LS](bgp-ls.md)

Pour Topolograph 2.x (watcher 3.x), suivez le README de
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) ou
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Suivant :** voir ce que le Watcher fait du flux →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
