---
description: "Référence de l'API de supervision de Topolograph : événements de lien et de réseau, résumé de ce qui a changé et à quelle fréquence, statut du graphe et object_status."
---

# API de supervision : événements, résumé et statut

Cette page est la référence des données de supervision des graphes suivis : les
listes d'événements, le résumé de ce qui a changé, le `status` du graphe et
l'`object_status` d'un événement.

Les événements n'existent que pour les graphes de watchers (et le graphe de
démonstration intégré). Sur un serveur auto-hébergé, leur collecte demande un
[code d'activation](../getting-started/activation.md) ; les événements
enregistrés restent lisibles après l'expiration du code.

## Listes d'événements

```
GET /api/events/{graph_time}/adjacency    link events, SRv6 and SR changes
GET /api/events/{graph_time}/networks     network up/down and cost changes
    ?last_minutes=<int>       (optionnel, remplace start_time et end_time)
    ?start_time=<ISO 8601>    (optionnel, ex. 2025-06-30T20:00:00Z)
    ?end_time=<ISO 8601>      (optionnel, maintenant par défaut)
    ?page=<int>               (optionnel, défaut 1)
    ?per_page=<int>           (optionnel, défaut 50)
```

Les deux renvoient `items`, les plus anciens d'abord, et `pagination`.
`adjacency` accepte aussi `node` (un routeur, ou répété pour les liens entre
deux) ; `networks` accepte `node` et `prefix`. Dans un événement,
`event_detected_by` est le routeur qui l'a signalé et `event_object` ce qui a
changé :

```json
{
  "event_name": "adjacency",
  "event_status": "down",
  "object_status": "down",
  "event_detected_by": {"type": "node", "node_id": "123.15.15.15", "display_name": "pe15", "router_id": "123.15.15.15", "systemid": null},
  "event_object": {"type": "link", "edge_key": "123.123.110.110|123.15.15.15|ip:10.99.0.17",
                   "src": {"display_name": "core110", "...": "..."}, "dst": {"display_name": "pe15", "...": "..."},
                   "local_ip_address": "10.99.0.17", "remote_ip_address": "10.99.0.6", "cost": 10},
  "old_cost": 10,
  "new_cost": null,
  "protocol": "ospf",
  "area": "0.0.0.0",
  "timestamp": "2026-12-15T17:09:54.343Z",
  "...": "..."
}
```

## Résumé : ce qui a changé et à quelle fréquence

```
GET /api/events/{graph_time}/summary
```

Un élément par lien ou préfixe qui a changé dans la fenêtre : un lien qui flappe
donne une ligne avec un compteur au lieu de centaines d'événements. Un objet qui
est à la fois tombé ou remonté et a changé de coût a deux éléments, distingués
par `event_status`. La requête accepte `last_minutes`, `start_time`, `end_time`,
`page` et `per_page`. Elle lit la montée et la chute des liens, les changements
de coût IGP des liens, la montée et la chute des préfixes et les changements de
coût des préfixes ; les attributs TE, SR, SRv6 et les indicateurs de routeur sont
dans les listes d'événements. Les objets actuellement hors service viennent en
premier, puis les plus modifiés.

```bash
curl -sS -H "Authorization: Bearer <token>" \
  "https://topolograph.com/api/events/<graph_time>/summary?per_page=3"
```

```json
{
  "graph_time": "15Dec2026_17h09m50s_13_hosts_demo",
  "watcher_name": "demo-watcher",
  "items": [
    {"event_object": {"type": "link", "edge_key": "123.14.14.14|123.123.110.110|ip:10.99.0.4", "...": "..."},
     "event_status": "changed", "count": 1,
     "start_time": "2026-12-15T17:09:52.343Z", "end_time": "2026-12-15T17:09:52.343Z",
     "longest_calm_sec": null},
    {"event_object": {"type": "link", "edge_key": "123.123.110.110|123.15.15.15|ip:10.99.0.17", "...": "..."},
     "event_status": "up", "count": 1,
     "start_time": "2026-12-15T17:09:54.343Z", "end_time": "2026-12-15T17:10:14.343Z",
     "longest_calm_sec": null},
    {"event_object": {"type": "network", "prefix": "31.31.31.0/24"},
     "event_status": "up", "count": 1,
     "start_time": "2026-12-15T17:10:04.343Z", "end_time": "2026-12-15T17:10:04.343Z",
     "longest_calm_sec": null}
  ],
  "pagination": {"page": 1, "per_page": 3, "total": 3, "total_pages": 1}
}
```

| Champ | Signification |
|-------|---------|
| `event_object` | Le lien ou le réseau. |
| `event_status` | L'état à la fin de la fenêtre, `up` ou `down` ; `changed` pour un coût. |
| `count` | Nombre de chutes, ou de montées s'il n'a fait que monter ; pour un coût, nombre de changements. |
| `start_time` / `end_time` | Son premier et son dernier changement dans la fenêtre. |
| `longest_calm_sec` | Secondes entières entre un rétablissement et la chute suivante (pour un coût, entre deux changements) ; `null` quand `count` est inférieur à 2. |

Pour lire les événements derrière un élément, passez son `start_time` et son
`end_time` à `/adjacency` avec les deux routeurs du lien dans `node`, ou à
`/networks` avec le `prefix`.

## Statut du graphe

`GET /api/graph/{graph_time}/status` renvoie un `status` global pour le graphe,
calculé à partir de sa connectivité et de ses événements :

| `status` | Quand |
|----------|------|
| `critical` | Le graphe est **déconnecté**, ou un nœud est tombé et n'est **pas** revenu. |
| `warning` | Le graphe est connecté, mais un nœud est tombé **puis revenu** (un flap), ou il y a des événements de réseau down ou des changements de coût de lien. |
| `ok` | Des événements existent mais sont **uniquement up**, ou il n'y a aucun événement et le graphe est connecté. |
| `no_monitoring_data` | Aucun watcher ne supervise le graphe, il n'a donc aucun événement. |

```json
{
  "status": "warning",
  "details": {
    "is_connected": true,
    "up_node_events": 0,
    "down_node_events": 0,
    "all_host_up_down_events": 2,
    "network_up_down_events": 1,
    "adjacency_cost_change_events": 2,
    "top_unstable_devices": [
      {"type": "node", "node_id": "123.123.110.110", "display_name": "core110", "router_id": "123.123.110.110", "systemid": null, "event_count": 2}
    ]
  }
}
```

| `status.details` | Signification |
|------------------|---------|
| `is_connected` | `true` si le graphe de topologie est entièrement connecté. |
| `up_node_events` / `down_node_events` | Nombre d'événements up / down de nœud. |
| `all_host_up_down_events` | Nombre total d'événements up/down d'hôte (y compris ceux récupérés). |
| `network_up_down_events` | Nombre d'événements up/down de réseau (sous-réseau). |
| `adjacency_cost_change_events` | Nombre de changements de coût de lien (métrique modifiée, pas un down). |
| `top_unstable_devices` | Routeurs avec le plus d'événements, chacun avec `event_count`, le pire en premier. |

## `object_status` d'événement

Les événements de lien et de réseau portent `object_status` :

| `object_status` | Signification |
|-----------------|---------|
| `down` | Le lien ou le réseau est tombé ; `new_cost` vaut `null`. |
| `up` | Il s'est rétabli ou vient d'apparaître ; `old_cost` vaut `null` pour un objet monté. |
| `changed` | Le coût a changé entre deux valeurs (pas un down ni un up). |
