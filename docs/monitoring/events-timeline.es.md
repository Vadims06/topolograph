---
description: "Referencia de la API de monitoreo de Topolograph: eventos de enlaces y redes, el resumen de qué cambió y con qué frecuencia, el estado del grafo y object_status."
---

# API de Monitoreo: eventos, resumen y estado

Esta página es la referencia de los datos de monitoreo de los grafos vigilados: las
listas de eventos, el resumen de qué cambió, el `status` del grafo y el
`object_status` del evento.

Los eventos solo existen para grafos de watcher (y para el grafo de demostración
integrado). En un servidor autoalojado, recogerlos necesita un
[código de activación](../getting-started/activation.md); los eventos almacenados
siguen siendo legibles cuando el código caduca.

## Listas de eventos

```
GET /api/events/{graph_time}/adjacency    link events, SRv6 and SR changes
GET /api/events/{graph_time}/networks     network up/down and cost changes
    ?last_minutes=<int>       (optional, overrides start_time and end_time)
    ?start_time=<ISO 8601>    (optional, e.g. 2025-06-30T20:00:00Z)
    ?end_time=<ISO 8601>      (optional, default now)
    ?page=<int>               (optional, default 1)
    ?per_page=<int>           (optional, default 50)
```

Ambas devuelven `items`, los más antiguos primero, y `pagination`. `adjacency` admite
además `node` (un router, o repetido para los enlaces entre dos); `networks` admite
`node` y `prefix`. En un evento, `event_detected_by` es el router que lo informó y
`event_object` es lo que cambió:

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

## Resumen: qué cambió y con qué frecuencia

```
GET /api/events/{graph_time}/summary
```

Un elemento por cada enlace o prefijo que cambió en la ventana, así que un enlace que
oscila es una línea con un contador en lugar de cientos de eventos. Un objeto que
cayó o se levantó y además cambió su costo tiene dos elementos, que se distinguen por
`event_status`. Admite `last_minutes`, `start_time`, `end_time`, `page` y `per_page`.
Lee subidas y bajadas de enlaces, cambios de costo IGP de enlaces, subidas y bajadas
de prefijos y cambios de costo de prefijos; los atributos TE, SR, SRv6 y los flags de
router están en las listas de eventos. Primero van los objetos que ahora están
caídos, después los que más cambiaron.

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

| Campo | Significado |
|-------|-------------|
| `event_object` | El enlace o la red. |
| `event_status` | El estado al final de la ventana, `up` o `down`; `changed` para un costo. |
| `count` | Cuántas veces cayó, o se levantó si solo se levantó; para un costo, cuántas veces cambió. |
| `start_time` / `end_time` | Su primer y último cambio en la ventana. |
| `longest_calm_sec` | Segundos enteros desde una recuperación hasta la siguiente caída (para un costo, entre dos cambios); `null` cuando `count` es menor que 2. |

Para leer los eventos que hay detrás de un elemento, pase su `start_time` y `end_time`
a `/adjacency` con los dos routers del enlace en `node`, o a `/networks` con el
`prefix`.

## Estado del grafo

`GET /api/graph/{graph_time}/status` devuelve un `status` general del grafo, calculado
a partir de su conectividad y sus eventos:

| `status` | Cuándo |
|----------|--------|
| `critical` | El grafo está **desconectado**, o un nodo cayó y **no** ha vuelto. |
| `warning` | El grafo está conectado, pero un nodo **cayó y volvió a subir** (un flap), o hay eventos de red caída o cambios de costo de enlace. |
| `ok` | Existen eventos pero son **solo de subida**, o no hay ningún evento y el grafo está conectado. |
| `no_monitoring_data` | Ningún watcher monitorea el grafo, así que no tiene eventos. |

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

| `status.details` | Significado |
|------------------|-------------|
| `is_connected` | `true` si el grafo de topología está completamente conectado. |
| `up_node_events` / `down_node_events` | Cantidad de eventos de nodo arriba / abajo. |
| `all_host_up_down_events` | Cantidad de todos los eventos de host arriba/abajo (incluidos los recuperados). |
| `network_up_down_events` | Cantidad de eventos de red (subred) arriba/abajo. |
| `adjacency_cost_change_events` | Cantidad de cambios de costo de enlace (métrica cambiada, no una caída). |
| `top_unstable_devices` | Los routers con más eventos, cada uno con `event_count`, primero los peores. |

## `object_status` del evento

Los eventos de enlaces y redes llevan `object_status`:

| `object_status` | Significado |
|-----------------|-------------|
| `down` | El enlace o la red cayó; `new_cost` es `null`. |
| `up` | Se recuperó o apareció de nuevo; `old_cost` es `null` para un objeto que se levantó. |
| `changed` | El costo cambió entre dos valores (no es una caída ni una subida). |
