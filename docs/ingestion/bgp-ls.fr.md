---
description: "Mode BGP-LS des Watchers OSPF et IS-IS (RFC 9552) : le routeur exporte sa base d'états de liens vers le watcher, sans tunnel GRE ni adjacence IGP."
---

# Session BGP-LS

**BGP-LS** (BGP Link-State, [RFC 9552](https://datatracker.ietf.org/doc/html/rfc9552))
permet à un routeur d'exporter sa base de données d'état de liens OSPF ou IS-IS
dans BGP. En **mode BGP-LS**, le Watcher la reçoit et alimente Topolograph **sans
tunnel GRE ni adjacence IGP**.

## Fonctionnement

```mermaid
flowchart LR
    R[Routeur<br/>OSPF / IS-IS] <-->|session BGP-LS<br/>TCP 179| W[Watcher<br/>OSPF / IS-IS]
    W -->|instantané + événements| T[Topolograph]
```

Le Watcher lui-même établit le peering avec le routeur. Il reçoit ce que le
routeur exporte, envoie la topologie à Topolograph, puis envoie chaque changement
sous forme d'événement.

## 1. Ajouter le watcher

Sur **Supervision**, appuyez sur **+ Ajouter un watcher**, choisissez **OSPF
Watcher** ou **IS-IS Watcher**, puis **BGP-LS**. Saisissez l'adresse du routeur,
les numéros d'AS du routeur et du watcher et le router-id du watcher, puis
exécutez la commande affichée par la page. Voir
[installation d'un watcher](../monitoring/index.md#deployment-sizes).

Par défaut, le watcher se connecte au port TCP 179 du routeur. Avec **Passive
mode** (sous **Avancé**), c'est le routeur qui se connecte au port TCP 179 de
l'hôte du watcher : autorisez-le depuis l'adresse du routeur uniquement ; un seul
watcher passif par hôte.

## 2. Configurer BGP-LS sur le routeur

Activez la famille d'adresses BGP link-state vers l'hôte du watcher et exportez-y
la base IGP. La page **+ Ajouter un watcher** montre un exemple (Cisco IOS-XR
pour OSPF, Juniper Junos pour IS-IS). Sur IOS-XR :

```text
router ospf 1
 distribute link-state
!
router bgp <router-as>
 address-family link-state link-state
 !
 neighbor <watcher-host-ip>
  remote-as <watcher-as>
  ! for eBGP: ebgp-multihop 255
  address-family link-state link-state
```

## 3. Vérifier la session BGP-LS { #3-verify-the-bgp-ls-session }

Le watcher affiche

```text
BGP-LS session with <router> established
```

La topologie suit une fois l'export du routeur collecté, et sur **Supervision**
le watcher passe à **connecté**. Si la ligne n'apparaît pas, vérifiez sur le
routeur que le voisin est actif dans la famille d'adresses link-state, et que le
port TCP 179 est ouvert.

## Ingénierie de trafic via BGP-LS

BGP-LS transporte les attributs de lien TE : groupe/couleur administratif, bande
passante maximale et réservable, bande passante non réservée et métrique TE par
défaut
([RFC 9552, section 5.3.2](https://datatracker.ietf.org/doc/html/rfc9552#section-5.3.2)).
Voir [Ingénierie de trafic](../analysis/traffic-engineering.md).

## BGP-LS vs GRE

| | GRE | BGP-LS |
| --- | --- | --- |
| Tunnel requis | ✅ GRE | ❌ |
| Adjacence IGP | ✅ | ❌ |
| Fonctionnalité du routeur | GRE + OSPF/IS-IS | export BGP-LS |
| Ce que voit le watcher | la zone ou le niveau de son adjacence | ce que le routeur exporte |

[:octicons-arrow-right-24: Comparer avec GRE](gre.md)

Pour Topolograph 2.x (watcher 3.x), suivez le README de
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) ou
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Suivant :** voir ce que le Watcher fait du flux →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
