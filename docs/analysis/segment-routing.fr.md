# Segment Routing (SR)

Topolograph lit le Segment Routing d'IS-IS à partir d'une LSDB téléversée :
**SRv6** (RFC 9352) et **SR-MPLS** (RFC 8667). Il montre quels SID chaque
routeur et chaque lien annoncent et construit la liste de SID SRv6 d'un chemin.
Nécessite Topolograph 3.0.23 ou ultérieur.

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
| FRRouting | Capacités, locators, SID End, End.X, LAN End.X | SRGB, SRLB, algorithmes, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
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
