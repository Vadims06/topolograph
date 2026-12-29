---
description: "Segment Routing IS-IS lu dans la LSDB : localisateurs SRv6, SID End.X et End.DT4/DT6/DT46 (RFC 9352), SR-MPLS (RFC 8667) et liste de SID SRv6 d'un chemin."
---

# Segment Routing (SR)

Topolograph lit le Segment Routing d'IS-IS à partir d'une LSDB téléversée :
**SRv6** (RFC 9352) et **SR-MPLS** (RFC 8667). Il montre quels SID chaque
routeur et chaque lien annoncent et construit la liste de SID SRv6 d'un chemin.
Nécessite Topolograph 3.0.23 ou ultérieur.

!!! tip "Runbook pratique"
    [Runbook sur SRv6](https://topolograph.com/fr/docs/rb-srv6) : un changement à la fois sur un lab containerlab, vérifié dans Topolograph.

!!! tip "Essayer sur la démo"
    La démo ouverte à la première visite inclut un graphe IS-IS avec SRv6 :
    locators, SID End.X et SID de service End.DT4/DT6/DT46.

## Ce que Topolograph lit { #what-topolograph-reads }

| Élément | Appartient à | Nom dans l'API | Défini dans |
| --- | --- | --- | --- |
| Capacités SR : SRGB, SRLB, algorithmes, Node MSD | nœud, par niveau | `router_capabilities` | RFC 8667 §3, RFC 8491 |
| Capacités SRv6 (flag O) | nœud, par niveau | `router_capabilities` | RFC 9352 §2 |
| Locator SRv6 avec ses SID End (End, End.DT4, End.DT6, End.DT46) | nœud, par niveau et topologie | `srv6_locators` | RFC 9352 §7, RFC 8986 |
| SID SRv6 End.X et LAN End.X | lien, par niveau | `srv6_end_x` | RFC 9352 §8 |
| Adj-SID et LAN Adj-SID | lien, par niveau | `adj_sids` | RFC 8667 §2.2 |
| Prefix-SID | réseau | `prefix_sids` | RFC 8667 §2.1 |

Chaque SID porte la topologie dans laquelle il a été annoncé (`mt_id`, RFC 5120).

## Par fournisseur { #sr-by-vendor }

La commande IS-IS habituelle de chaque fournisseur suffit, voir
[Fournisseurs pris en charge](../reference/supported-vendors.md#is-is).

| Fournisseur | SRv6 | SR-MPLS |
| --- | --- | --- |
| Cisco IOS XR | Locators (les SID End ne sont pas affichés) | |
| Nokia SR OS | | SRGB, algorithmes, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| FRRouting | Capacités, locators, SID End, End.X, LAN End.X ; NEXT-CSID uN, uA, uDT4/DT6/DT46 (3.0.24) | SRGB, SRLB, algorithmes, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| Huawei | Capacités, locators, SID End, End.X; End.X REPLACE-CSID (flavor COC) | Adj-SID |
| ZTE | Capacités, locators, SID End, End.X; SID End NEXT-CSID | |

Une cellule vide signifie que le parseur ne lit pas encore cela dans cette
sortie. Partagez un échantillon de LSDB pour l'ajouter.

## Dans le graphe

- **Carte du routeur** : les lignes **SRv6** et **Locators** listent les
  locators et les SID End ; les SID de service sont regroupés par comportement
  (End.DT4, End.DT6, End.DT46).
- **Carte du lien** : la ligne **End.X**.
- **Tableaux** : la colonne **Locator** du tableau des routeurs et la colonne
  **End.X SID** du tableau des liens.
- La **recherche** par **SID** trouve le routeur dont le locator contient le
  SID et le lien dont il est le End.X.
- La **couche MT** montre les topologies de chaque lien. Un lien présent
  uniquement dans la topologie IPv6 est exclu des chemins de la topologie
  standard.

Les valeurs SR-MPLS (SRGB, Prefix-SID, Adj-SID) sont dans l'API.

## Liste de SID SRv6 d'un chemin { #srv6-sid-list }

Lorsque le graphe porte du SRv6, chaque plus court chemin reçoit une **Liste de
SID SRv6** sous deux formes :

- **Minimale** : SID de nœud là où le plus court chemin IGP suit le chemin, SID
  End.X là où il s'en écarterait.
- **Stricte** : le SID End.X de chaque saut, puis le SID de nœud de la
  destination.

Les listes sont lues uniquement dans la topologie IS-IS où le chemin a été
calculé (`mt_id`, [RFC 5120](https://www.rfc-editor.org/rfc/rfc5120)) ; les
locators et leurs SID appartiennent à une topologie
([RFC 9352 §5](https://www.rfc-editor.org/rfc/rfc9352#section-5)). Lorsque le SRv6
d'un réseau est annoncé dans MT 2, la topologie IPv6
([RFC 5120 §7.5](https://www.rfc-editor.org/rfc/rfc5120#section-7.5)), un chemin
demandé sans `mt_id` est calculé dans la topologie 0 et ses listes valent `null` :
il faut indiquer `mt_id=2`. Une liste vaut aussi `null` lorsqu'un SID nécessaire
n'est pas annoncé ; la liste stricte vaut aussi `null` lorsqu'un saut a plusieurs
liens parallèles de même coût. Avant la 3.2.2, les listes venaient de la
topologie la plus basse où chaque routeur du chemin avait un locator.

L'API publique les renvoie sous `sid_list` sur chaque élément de `paths`. Chaque
SID porte aussi son comportement et les routeurs auxquels il appartient, omis
ci-dessous :

```bash
curl -H "Authorization: Bearer <token>" \
  "https://topolograph.com/api/graph/<graph_time>/path/router1/router6?mt_id=2"
```

```json
{
  "cost": 20,
  "paths_count": 1,
  "paths": [{
    "cost": 20,
    "nodes": ["..."],
    "links": ["..."],
    "sid_list": {
      "mt_id": 2,
      "minimal": [{"sid": "fc00:0:6::"}],
      "strict": [
        {"sid": "fc00:0:1:1::"},
        {"sid": "fc00:0:3:4::"},
        {"sid": "fc00:0:6::"}
      ],
      "compressed": {"...": "see below"}
    }
  }],
  "...": "..."
}
```

Avec le [Python SDK](../automation/python-sdk.md) (1.0.0 ou plus récent, qui
accepte `mt_id`) :

```python
path = graph.paths.shortest("router1", "router6", mt_id=2)
for p in path.paths:
    sid_list = p.get("sid_list") or {}
    print([sid["sid"] for sid in sid_list.get("minimal") or []])
```

## Type de chemin SR { #sr-path-type }

Nécessite Topolograph 3.0.24 ou plus récent. Sur un graphe avec SRv6,
**Chemins** propose le type de chemin **SR**. **De** est le routeur de tête,
celui qui ajoute l'en-tête.

- **De + Vers** : le plus court chemin IGP avec ses listes de SID. La carte du
  chemin indique le routeur source et l'adresse de destination de l'en-tête ; le
  tableau **En-tête SRv6** a une ligne par SID : l'adresse de l'en-tête qui le
  porte, son comportement, la compression, les flavors et le segment qu'il
  dirige. Le tableau bascule entre la liste minimale et la liste stricte,
  compressée ou non.
- **De + Liste de SID** : Topolograph parcourt la liste comme les routeurs la
  transmettent et dessine où va le paquet. Avec **Vers** renseigné, il vérifie
  aussi que la liste se termine là.

![Type de chemin SR de router1 à router6 avec l'en-tête SRv6 dans le tableau](../static/ui/sr-path-type.png)

### Sélecteur de compression { #compression-selector }

Nécessite Topolograph 3.2.2 ou plus récent. Le formulaire SR a le choix
**Compression** pour les listes de SID du chemin :

- **Auto** : parmi les formats qu'offre au moins un SID du chemin, celui qui a le
  moins d'entrées ; NEXT-CSID l'emporte en cas d'égalité, et sans aucun format
  offert il n'y a pas de compression. C'est le choix initial.
- **Sans compression**, **NEXT-CSID**, **REPLACE-CSID** : ce format.

Le choix est désactivé tant que le champ de la liste de SID est rempli, car cette
liste est parcourue telle que saisie. Le choix **Topologie IS-IS** à côté apparaît
sur un graphe à plusieurs topologies et, dans le type SR, commence à la topologie
la plus basse où tous les routeurs ayant un locator l'annoncent (MT 2 sur la
démo). Dans le tableau **En-tête SRv6**, un format qu'aucun SID du chemin n'offre
reste visible, avec une info-bulle qui le nomme. Dans l'API, le même choix est
`compression` (`auto`, `none`, `next`, `replace`) ; le format utilisé est dans
`compressed.compression`.

### Compositeur de listes de SID { #sid-list-composer }

Nécessite Topolograph 3.2.2 ou plus récent. Le bouton **Composer** à la fin du
champ **IPv6 Destination ou liste de SID** assemble une liste de SID à partir de
routeurs et de liens au lieu de la saisir :

- Un **Routeur ou lien** se choisit par son nom, ou par un clic sur un routeur ou
  un lien du graphe : un routeur ajoute son SID End, un lien son SID End.X.
- Une **CSID sequence** n'a qu'un format : **Sans compression**, **NEXT-CSID** ou
  **REPLACE-CSID**, fixé par son premier SID. Un autre format va dans une nouvelle
  séquence (**+ CSID sequence**) ou après avoir vidé celle-ci.
- Le serveur empaquette les séquences en adresses de 128 bits. Le panneau dessine
  chaque adresse en groupes de 16 bits, colore la part de chaque SID et affiche
  **Source Address**, **Destination Address**, **Segments Left** et **Last Entry**
  de l'en-tête ; la croix d'un SID le retire.
- Le routeur de tête limite la liste : le nombre de SID qu'il peut ajouter au SRH
  (Maximum H.Encaps,
  [RFC 9352 §4.3](https://www.rfc-editor.org/rfc/rfc9352#section-4.3)) et les
  Segments Left qu'il accepte (Maximum Segments Left,
  [RFC 9352 §4.1](https://www.rfc-editor.org/rfc/rfc9352#section-4.1)). Un
  dépassement est signalé dans le panneau. Un élément qui n'annonce aucun SID, ou
  un SID REPLACE-CSID qui ne peut pas précéder l'entrée suivante, bloque
  **Construire le chemin**.

La liste composée va dans le champ, et **Construire le chemin** la parcourt comme
décrit plus bas.

![Compositeur de listes de SID : trois séquences CSID depuis r2](../static/ui/sr-composer.png)

### Listes de SID compressées (NEXT-CSID et REPLACE-CSID) { #compressed-sid-lists }

Deux flavors de la [RFC 9800](https://www.rfc-editor.org/rfc/rfc9800) empaquettent
plusieurs SID d'un bloc de locator dans moins d'adresses de 128 bits.

**NEXT-CSID** ([RFC 9800 §4.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.1),
uSID : `uN`, `uA`) : plusieurs SID qui partagent un bloc de locator tiennent dans
une adresse : chaque SID n'occupe que ses bits de nœud et de fonction après le
bloc. Une liste stricte de 8 SID sur 7 sauts tient en 4 adresses :

| | Adresses | SRH |
| --- | --- | --- |
| Sans compression | 8 | 136 o |
| Compressée | 4 | 72 o |

Les tailles supposent un SRH complet sans TLV : 8 o d'en-tête fixe et 16 o par
adresse ([RFC 8754 §2](https://www.rfc-editor.org/rfc/rfc8754#section-2)) ; une
adresse seule n'a pas besoin de SRH
([RFC 8754 §4.1](https://www.rfc-editor.org/rfc/rfc8754#section-4.1)). Un SID
d'un autre bloc, avec des bits d'argument ou sans comportement NEXT-CSID garde sa
propre adresse.

**REPLACE-CSID** (3.2.2 ou plus récent,
[RFC 9800 §4.2](https://www.rfc-editor.org/rfc/rfc9800#section-4.2)) : la première
adresse est un SID complet du premier CSID, dont l'argument porte l'indice du CSID
courant. Les adresses suivantes sont des conteneurs découpés en positions de la
longueur d'un CSID : le deuxième CSID de la séquence se trouve à la dernière
position du premier conteneur, le troisième avant lui, et ainsi de suite. Tous les
SID d'une séquence sauf le dernier ont le flavor REPLACE-CSID, et tous partagent
un bloc de locator et un schéma de compression
([RFC 9800 §6.4](https://www.rfc-editor.org/rfc/rfc9800#section-6.4)). Topolograph
empaquette, compose et parcourt aussi les séquences REPLACE-CSID.

Dans l'API, chaque `sid_list` a `compressed` : le format utilisé
(`compression`), les formats dans lesquels ce chemin peut s'écrire
(`offered_formats`) et, pour chaque liste, un élément par adresse avec les SID
qu'elle porte. Une liste vaut `null` lorsque le format ne peut pas l'exprimer :

```json
"compressed": {
  "compression": "next",
  "offered_formats": ["none", "next"],
  "minimal": [
    {"sid": "fc00:0:6::", "sids": [{"sid": "fc00:0:6::", "...": "..."}]}
  ],
  "strict": [
    {"sid": "fc00:0:1:1:3:4:6:0",
     "sids": [{"sid": "fc00:0:1:1::"}, {"sid": "fc00:0:3:4::"}, {"sid": "fc00:0:6::"}]}
  ]
}
```

### Parcourir une liste de SID { #walk-a-sid-list }

Collez des SID et des adresses compressées séparés par des espaces, des virgules
ou des retours à la ligne (jusqu'à 64). Chaque adresse est associée au SID End
ou End.X dont les bits de locator, de nœud et de fonction concordent le plus
longuement ; un SID NEXT-CSID avance le suivant. Entre les SID, le paquet suit
les plus courts chemins IGP de la topologie du SID, et un SID End.X traverse
ensuite son lien. Un SID de décapsulation (End.DT4/DT6/DT46) termine le parcours
sur son routeur.

Un SID REPLACE-CSID prend le CSID suivant dans le conteneur suivant
([RFC 9800 §4.2.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.2.1)).
Un CSID de 0 dans un conteneur termine là la séquence de CSID. Un nouveau
conteneur est lu sans cette vérification (ligne R20 de la même section) : une
première position vide donne donc une adresse de destination qu'aucun routeur ne
possède, et le parcours s'arrête avec `unknown_sid` (3.2.2 ou plus récent).


Une liste qui s'arrête plus tôt indique où et pourquoi :

| Raison | Quand |
| --- | --- |
| `unknown_sid` | Aucun routeur n'annonce le SID suivant |
| `unreachable` | Le routeur du SID suivant n'est pas joignable depuis l'endroit où se trouve le paquet |
| `not_an_address` | Une entrée n'est pas une adresse IPv6 |
| `ends_before_to` | La liste se termine sur un autre routeur que **Vers** |

![Une liste de SID qui s'arrête sur r3 sur un SID qu'aucun routeur n'annonce](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  https://topolograph.com/api/graph/<graph_time>/srv6-path \
  -d '{"head": "r1", "to": "r8", "sid_list": "fc00:0:1:e000:2:e001:3:e001 fc00:0:7::"}'
```

Avec le [SDK Python](../automation/python-sdk.md) :

```python
walk = graph.paths.srv6("r1", ["fc00:0:1:e000:2:e001:3:e001", "fc00:0:7::"], to="r8")
print(walk.cost, walk.failure)
```

L'outil de plus court chemin du MCP accepte la même liste dans `sid_list`.

### Vérification de la compression { #compression-check }

Sur un graphe avec SRv6, le score du réseau ajoute la vérification **Compression
SRv6**. Elle échoue quand un routeur n'annonce aucun SID End compressé, quand
des routeurs d'un même bloc de locator annoncent des structures de SID
différentes ou quand des routeurs NEXT-CSID et REPLACE-CSID sont mélangés.

![La vérification Compression SRv6 dans le score du réseau](../static/ui/sr-score.png)

## SRv6 sur les cartes { #srv6-cards }

Nécessite Topolograph 3.2.2 ou plus récent.

- **Carte de routeur** : chaque ligne **SRv6** (une par niveau IS-IS) déplie les
  locators avec leur algorithme, puis la liste **End SID**.
- **Carte de lien** : la ligne **SRv6 End.X SID** a un groupe par sens
  (`router1 → router3`) sur tous les liens parallèles, chacun avec ses SID End.X.
- Chaque SID a un bouton de copie et affiche son comportement, **Flavors**,
  **Compression** (NEXT-CSID ou REPLACE-CSID) et **SID structure** : la longueur
  en bits du bloc, du nœud, de la fonction et de l'argument
  ([RFC 9352 §9](https://www.rfc-editor.org/rfc/rfc9352#section-9)). Un SID End.X
  ajoute ce que seul un lien a : son niveau quand le sens en a plusieurs,
  l'adresse de l'interface quand les liens sont parallèles, le voisin du LAN et
  une topologie autre que 0.
- Une liste plus longue que ce que la carte peut contenir se termine par **↓ N de
  plus**, qui ouvre le tableau avec le reste.

![Carte du routeur : localisateurs SRv6 et End SID](../static/ui/sr-router-card.png)

![Carte du lien : End.X SID des deux sens](../static/ui/sr-link-card.png)

## Événements SR { #sr-events }

Nécessite Topolograph 3.2.2 ou plus récent. Les événements de Segment Routing
signalés par un watcher IS-IS forment la catégorie **SR**, à côté d'Adjacence,
Métrique, Réseaux et Routeurs. Son sélecteur n'apparaît que lorsque la période
choisie contient de tels événements. Les changements SR-MPLS (capacités SR,
Prefix-SID, Adj-SID) y figurent aussi ; ceux de SRv6 ont les sous-filtres
**Locator Up**, **Locator Down** et **End.X**.

La carte d'un événement SR liste l'**Heure**, le **Routeur** et le **Locator**
d'un événement de locator, ou le **Lien** (`router1 → router3`) et le **End.X SID**
d'un événement End.X, les valeurs ancienne et nouvelle (**Avant**,
**Maintenant**) d'un changement et le **Niveau IS-IS**. Un locator qui apparaît
est affiché comme bon, un locator qui tombe comme mauvais et tout autre
changement comme un avertissement.

## Groupe de surlignage SRv6 { #srv6-highlight }

Nécessite Topolograph 3.2.2 ou plus récent. **Surligner** a la section **SRv6
Compression**. Elle colore **Routeurs · End SID** selon les formats de leurs SID
End et **Liens orientés · End.X SID** selon les formats des SID End.X de chaque
sens. Un groupe est proposé lorsqu'un routeur ou un lien en fait partie :

| Groupe | Signification |
| --- | --- |
| **Les deux formats** | SID NEXT-CSID et SID REPLACE-CSID |
| **NEXT-CSID seulement** | Uniquement des SID NEXT-CSID |
| **REPLACE-CSID seulement** | Uniquement des SID REPLACE-CSID |
| **Sans compression** | SID sans flavor CSID |

**Aucun format commun aux deux côtés** marque les liens dont les deux sens ne
peuvent pas s'écrire dans un même format. La légende nomme le groupe de chaque
routeur et de chaque lien, et l'info-bulle d'un routeur liste les formats et les
flavors de ses SID End.

![Surlignage : routeurs et liens par compression SRv6](../static/ui/sr-highlight.png)
