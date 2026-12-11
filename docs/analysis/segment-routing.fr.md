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
| Huawei | Capacités, locators, SID End, End.X | Adj-SID |
| ZTE | Capacités, locators, SID End, End.X | |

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

Les listes sont construites dans la topologie la plus basse où chaque routeur
du chemin a un locator. Une liste est vide (`null`) lorsqu'un SID nécessaire
n'est pas annoncé ; la liste stricte est aussi vide lorsqu'un saut a plusieurs
liens parallèles de coût égal.

L'API publique les renvoie sous `sid_lists`, une entrée par chemin. Chaque SID
porte aussi son comportement et les routeurs auxquels il appartient, omis
ci-dessous :

```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://topolograph.com/api/graph/<graph_time>/path/router1/router6
```

```json
{
  "spt_path_nodes_name_as_ll_in_ll": [["router1", "router3", "router6"]],
  "cost": 20,
  "sid_lists": [{
    "mt_id": 2,
    "minimal": [{"sid": "fc00:0:6::"}],
    "strict": [
      {"sid": "fc00:0:1:1::"},
      {"sid": "fc00:0:3:4::"},
      {"sid": "fc00:0:6::"}
    ]
  }]
}
```

Avec le [Python SDK](../automation/python-sdk.md) (0.6.0 ou ultérieur) :

```python
path = graph.paths.shortest("router1", "router6")
for sid_list in path.sid_lists or []:
    print([sid["sid"] for sid in sid_list["minimal"] or []])
```

## Type de chemin SR { #sr-path-type }

Nécessite Topolograph 3.0.24 ou plus récent. Sur un graphe avec SRv6,
**Chemins** propose le type de chemin **SR**. **De** est le routeur de tête,
celui qui ajoute l'en-tête.

- **De + Vers** : le plus court chemin IGP avec ses listes de SID. La carte du
  chemin indique la taille de l'en-tête ; le tableau **En-tête SRv6** a une
  ligne par SID : l'adresse de l'en-tête qui le porte, son comportement et le
  segment qu'il dirige. Le tableau bascule entre la liste minimale et la liste
  stricte, compressée ou non.
- **De + Liste de SID** : Topolograph parcourt la liste comme les routeurs la
  transmettent et dessine où va le paquet. Avec **Vers** renseigné, il vérifie
  aussi que la liste se termine là.

![Type de chemin SR de r1 à r8 avec l'en-tête SRv6 compressé dans le tableau](../static/ui/sr-path-type.png)

### Listes de SID compressées (NEXT-CSID) { #compressed-sid-lists }

Avec NEXT-CSID (RFC 9800, uSID : `uN`, `uA`), plusieurs SID d'un même bloc de
locator tiennent dans une adresse de 128 bits : chaque SID n'occupe que ses bits
de nœud et de fonction après le bloc. Une liste stricte de 8 SID sur 7 sauts
tient dans 4 adresses :

| | Adresses | SRH |
| --- | --- | --- |
| Non compressée | 8 | 136 o |
| Compressée | 4 | 72 o |

Le SRH coûte 8 + 16 o par adresse ; une seule adresse n'a pas besoin de SRH. Un
SID d'un autre bloc, avec des bits d'argument ou sans comportement NEXT-CSID
garde sa propre adresse.

Dans l'API chaque entrée de `sid_lists` a `compressed`, un élément par adresse
avec les SID qu'elle porte :

```json
"compressed": {
  "strict": [
    {"sid": "fc00:0:1:e000:2:e001:3:e001",
     "sids": ["fc00:0:1:e000::", "fc00:0:2:e001::", "fc00:0:3:e001::"]}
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

Une liste qui s'arrête plus tôt indique où et pourquoi :

| Raison | Quand |
| --- | --- |
| `unknown_sid` | Aucun routeur n'annonce le SID suivant |
| `unreachable` | Le routeur du SID suivant n'est pas joignable depuis l'endroit où se trouve le paquet |
| `not_an_address` | Une entrée n'est pas une adresse IPv6 |
| `ends_before_to` | La liste se termine sur un autre routeur que **Vers** |

![Une liste de SID qui s'arrête sur r3 sur un SID qu'aucun routeur n'annonce](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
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
