---
description: IS-IS Watcher écoute le plan de contrôle IS-IS via GRE, Pure L2 ou BGP-LS et envoie à Topolograph les changements d'adjacence, de coût, de réseau et de TE.
---

# IS-IS Watcher

**IS-IS Watcher** est l'équivalent IS-IS de l'[OSPF Watcher](ospf-watcher.md). Il
écoute passivement le plan de contrôle IS-IS via une
[adjacence GRE](../ingestion/gre.md), une
[adjacence Pure L2](../ingestion/index.md#pure-l2-macvlan) ou
[BGP-LS](../ingestion/bgp-ls.md), et envoie lui-même chaque changement à
Topolograph.

Topolograph 3 fonctionne avec les watchers 4.x. Pour Topolograph 2.x, utilisez un
watcher 3.x ([README](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).
Voir [où fonctionnent les watchers](index.md#where-watchers-work).

!!! tip "Runbook pratique"
    [Runbook sur IS-IS Watcher](https://topolograph.com/fr/docs/rb-isis) : un changement à la fois sur un lab containerlab, vérifié dans Topolograph.

[:simple-github: vadims06/isiswatcher](https://github.com/Vadims06/isiswatcher){ .md-button }

## Événements détectés

- Adjacence de voisin IS-IS **en service/hors service**
- **Changements de coût** de lien IS-IS
- Réseaux IS-IS **apparaissant/disparaissant**
- **Attributs TE** IS-IS : groupe administratif, bande passante maximale du
  lien, bande passante réservable maximale, bande passante non réservée,
  métrique TE par défaut, et groupe de liens à risque partagé (SRLG)
- **Indicateurs de nœud** IS-IS : transitions **overload (OL)** et
  **attached (ATT)**

Tout est regroupé par **niveau IS-IS (L1/L2)** sur la chronologie :

![La page Supervision avec les événements du watcher](../static/ui/monitoring-histogram.png)

!!! example "À quoi ressemblent les niveaux"
    Une capture typique pourrait montrer : un changement de métrique sur un
    lien apparaissant comme **des logs dupliqués pour L1 et L2** ; un
    routeur passant **hors service pour L2 uniquement** après application
    de `isis circuit-type level-1` ; un changement de métrique ultérieur
    visible **uniquement en L1** ; et un nouveau réseau stub apparaissant
    **en L2**.

## Le connecter

Ajoutez le watcher sur **Supervision**
([installer un watcher](index.md#deployment-sizes)) et choisissez le mode de
connexion :

- [**GRE**](../ingestion/gre.md) : une adjacence IS-IS via un tunnel GRE.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan) : une adjacence
  IS-IS sur un segment de l'hôte du watcher. Configurez
  `isis network point-to-point` sur le routeur
  ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)) : sur un segment
  broadcast, l'un des deux côtés devient DIS, et la priorité 0 ne l'empêche pas.
- [**BGP-LS**](../ingestion/bgp-ls.md) : le routeur exporte sa base IS-IS vers le
  watcher.

En mode GRE et Pure L2, un filtre d'annonces ne laisse sortir que le LSP minimal
du watcher lui-même. Il est toujours actif en mode Pure L2 et activé par défaut
en mode GRE.

!!! warning "Une adjacence par portée d'inondation"
    IS-IS inonde le niveau 1 à l'intérieur d'une aire et le niveau 2 à travers le
    backbone. En mode GRE ou Pure L2, un watcher ne voit que ce qui est inondé sur
    son adjacence : ajoutez donc un watcher pour chaque aire L1 à surveiller. En
    mode BGP-LS, il voit ce que le routeur exporte.

## Support des TLV et des métriques

IS-IS Watcher analyse les métriques à l'ancien style (narrow) et au nouveau
style (wide) et prend en charge l'accessibilité IPv6. Les TLV qu'il
comprend, avec la matrice de support par fournisseur, sont résumés sur la
page [Fournisseurs pris en charge](../reference/supported-vendors.md#is-is-tlv-support).

TLV clés : IS Reachability (2), Extended IS Reachability (22), IPv4
Internal/Extended Reachability (128/135), et IPv6 Reachability (236).

## Laboratoire rapide (containerlab)

Un laboratoire sous `containerlab/isis01` dans le
[dépôt du watcher](https://github.com/Vadims06/isiswatcher) permet d'essayer la
surveillance IS-IS de bout en bout. Le
[runbook IS-IS Watcher](https://topolograph.com/fr/docs/rb-isis) le parcourt, y
compris l'ajout de son watcher sur **Supervision**.

## Format du journal d'événements

Les watchers 3.x, et les watchers 4.x installés en bundle docker compose,
écrivent aussi un journal d'événements local avec les mêmes enregistrements
séparés par des virgules que l'OSPF Watcher, plus le **niveau** IS-IS. Voir le
[format de journal de l'OSPF Watcher](ospf-watcher.md#event-log-format) pour des
exemples, et [exporter les événements](index.md#exporting-events). Le watcher en
une commande n'écrit pas de journal local.

---

**Voir aussi :** [OSPF Watcher](ospf-watcher.md) ·
[Ingénierie de trafic](../analysis/traffic-engineering.md) ·
[ELK / Kibana](elk-kibana.md)
