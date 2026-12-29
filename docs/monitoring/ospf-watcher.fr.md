---
description: OSPF Watcher écoute le plan de contrôle OSPF via GRE, Pure L2 ou BGP-LS et envoie à Topolograph les changements d'adjacence, de coût et de réseau.
---

# OSPF Watcher

**OSPF Watcher** est un outil de surveillance des changements de topologie OSPF.
Il écoute passivement le plan de contrôle OSPF via une
[adjacence GRE](../ingestion/gre.md), une
[adjacence Pure L2](../ingestion/index.md#pure-l2-macvlan) ou
[BGP-LS](../ingestion/bgp-ls.md), et envoie lui-même chaque changement à
Topolograph.

Topolograph 3 fonctionne avec les watchers 4.x. Pour Topolograph 2.x, utilisez un
watcher 3.x ([README](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md)).
Voir [où fonctionnent les watchers](index.md#where-watchers-work).

!!! tip "Runbook pratique"
    [Runbook sur OSPF Watcher](https://topolograph.com/fr/docs/rb-ospf) : un changement à la fois sur un lab containerlab, vérifié dans Topolograph.

[:simple-github: vadims06/ospfwatcher](https://github.com/Vadims06/ospfwatcher){ .md-button }

## Événements détectés

- Adjacence de voisin OSPF **en service/hors service**
- **Changements de coût** de lien OSPF
- Réseaux OSPF **apparaissant/disparaissant**
- **Attributs TE** OSPF (via LSA opaque ou BGP-LS) : groupe administratif,
  bande passante maximale du lien, bande passante réservable maximale,
  bande passante non réservée, métrique TE par défaut, et groupe de liens
  à risque partagé (SRLG)
- **Changements de rôle de nœud** OSPF : un routeur devenant (ou cessant
  d'être) un **ABR** (Area Border Router), un **ASBR** (AS Boundary
  Router), ou entrant/sortant du **max-metric**
  (routeur stub [RFC 6987](https://datatracker.ietf.org/doc/html/rfc6987) : tous les liens de transit sont annoncés à la
  métrique maximale pour détourner le trafic de transit ; l'équivalent OSPF du
  bit overload d'IS-IS)

![Événements sur le graphe et sur la chronologie](../static/ui/events-timeline.png)

![Un changement de coût de lien mis en évidence sur le graphe](../static/ui/cost-change-on-graph.png)

![Événements regroupés par routeur sur la chronologie](../static/ui/events-by-router.png)

## Le connecter

Ajoutez le watcher sur **Supervision**
([installer un watcher](index.md#deployment-sizes)) et choisissez le mode de
connexion :

- [**GRE**](../ingestion/gre.md) : une adjacence OSPF via un tunnel GRE.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan) : une adjacence
  OSPF sur un segment de l'hôte du watcher.
- [**BGP-LS**](../ingestion/bgp-ls.md) : le routeur exporte sa base OSPF vers le
  watcher.

## Laboratoire rapide (containerlab) { #quick-lab-containerlab }

Un laboratoire de routeurs FRR sous `containerlab/ospf01` dans le
[dépôt du watcher](https://github.com/Vadims06/ospfwatcher) permet d'observer les
changements OSPF sans aucun matériel réel. Le
[runbook OSPF Watcher](https://topolograph.com/fr/docs/rb-ospf) le parcourt, y
compris l'ajout de son watcher sur **Supervision**.

## Format du journal d'événements { #event-log-format }

Les watchers 3.x, et les watchers 4.x installés en bundle docker compose,
écrivent aussi chaque événement dans un journal local, sous forme de ligne
séparée par des virgules. Le watcher en une commande n'écrit pas de journal
local. Un événement d'hôte (adjacence) :

```text
2023-01-01T00:00:00Z,demo-watcher,host,10.10.10.4,down,10.10.10.5,01Jan2023_00h00m00s_7_hosts,0,1234,192.168.145.5
```

> `10.10.10.5` a détecté que l'hôte `10.10.10.4`, sur l'interface avec
> `192.168.145.5`, dans la zone `0` / AS `1234`, est passé **hors
> service** à l'horodatage indiqué.

Un événement de changement de métrique :

```text
2023-01-01T00:00:00Z,demo-watcher,network,192.168.13.0/24,changed,old_cost:10,new_cost:12,10.10.10.1,01Jan2023_00h00m00s_7_hosts,0.0.0.0,1234,internal,0
```

> `10.10.10.1` a détecté que la métrique du réseau stub interne
> `192.168.13.0/24` est passée de `10` à `12`.

Un événement de changement d'indicateur de nœud :

```text
2023-01-01T00:00:00Z,demo-watcher,node,10.1.1.3,changed,attr:abr,old:0,new:1,10.1.1.3,01Jan2023_00h00m00s_7_hosts,0,1234
```

> `10.1.1.3` s'est annoncé comme **ABR** (`abr` `0` → `1`). Un événement
> est émis par indicateur modifié (`abr`, `asbr`, `maxmetric` pour OSPF ;
> `overload`, `attached` pour IS-IS). Entrer en max-metric émet aussi un
> événement `metric` par lien, puisque le coût de chaque lien de transit
> saute à son maximum.

Ce sont ces lignes que vous [exportez](index.md#exporting-events) vers
[ELK](elk-kibana.md), [Zabbix](zabbix.md) et [Webhooks](webhooks.md).

## Mode écoute seule (filtre d'annonces) { #listen-only-mode-xdp }

En mode GRE et Pure L2, le Watcher exécute une véritable instance FRR, il ne doit
donc jamais injecter de préfixes dans votre domaine OSPF. Un filtre eBPF sur
l'interface du watcher ne laisse sortir que le Router LSA minimal du watcher
lui-même : un LS Update qui annonce davantage, par exemple un `8.8.8.8/32`
redistribué en LSA 5 ou un réseau stub supplémentaire dans le LSA 1, est rejeté
avant de partir. Les messages Hello, Database Description, LS Request et LS Ack
passent sans changement.

Le filtre est toujours actif en mode Pure L2. En mode GRE, il est activé par
défaut, sous **Avancé** lors de l'ajout du watcher. Au démarrage, le watcher
affiche l'un de ces messages :

```text
Announcement filter is attached to <interface>: only the watcher's own minimal Router LSA can leave
Announcement filter is off for this watcher
```

Le mode BGP-LS n'a ni FRR ni filtre.

## Dépannage { #troubleshooting }

Le watcher affiche ce qu'il attend.

- `FRR does not have any neighbors, please set up the GRE tunnel or the L2 segment and build OSPF adjacency first.`
  Vérifiez le tunnel ou le segment et `show ip ospf neighbor` sur le routeur. En
  mode GRE, vérifiez que le pare-feu de l'hôte autorise GRE (protocole IP 47).
- `FRR does not report an OSPF area yet, please enable OSPF on the GRE or L2 interface.`
  Activez OSPF du côté routeur du tunnel ou du segment.
- BGP-LS : pas de ligne `BGP-LS session with <router> established`. Voir
  [vérifier la session](../ingestion/bgp-ls.md#3-verify-the-bgp-ls-session).

---

**Voir aussi :** [IS-IS Watcher](isis-watcher.md) ·
[ELK / Kibana](elk-kibana.md) · [Zabbix](zabbix.md) · [Webhooks](webhooks.md)
