---
description: "Reference for the Topolograph monitoring API: link and network events, the summary of what changed and how often, graph status and object_status."
---

# Monitoring API: events, summary & status

This page is the reference for the monitoring data of watched graphs: the event
lists, the summary of what changed, the graph `status` and the event
`object_status`.

Events exist only for watcher graphs (and the built-in demo graph). On a
self-hosted server, collecting them needs an
[activation code](../getting-started/activation.md); stored events stay readable
after the code ends.

## Event lists

```
GET /api/events/{graph_time}/adjacency    link events, SRv6 and SR changes
GET /api/events/{graph_time}/networks     network up/down and cost changes
    ?last_minutes=<int>       (optional, overrides start_time and end_time)
    ?start_time=<ISO 8601>    (optional, e.g. 2025-06-30T20:00:00Z)
    ?end_time=<ISO 8601>      (optional, default now)
    ?page=<int>               (optional, default 1)
    ?per_page=<int>           (optional, default 50)
```

Both answer `items`, oldest first, and `pagination`. `adjacency` also takes
`node` (one router, or repeat it for the links between two); `networks` takes
`node` and `prefix`. In an event, `event_detected_by` is the router that
reported it and `event_object` is what changed:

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

## Summary: what changed and how often

```
GET /api/events/{graph_time}/summary
```

One item per link or prefix that changed in the window, so a flapping link is
one line with a counter instead of hundreds of events. An object that both went
up or down and changed its cost has two items, told apart by `event_status`. It takes `last_minutes`,
`start_time`, `end_time`, `page` and `per_page`. It reads link up/down, IGP cost
changes of links, prefix up/down and prefix cost changes; TE attributes, SR,
SRv6 and router flags are in the event lists. Objects that are down now come
first, then the most changed.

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

| Field | Meaning |
|-------|---------|
| `event_object` | The link or the network. |
| `event_status` | The state at the end of the window, `up` or `down`; `changed` for a cost. |
| `count` | How often it went down, or came up if it only came up; for a cost, how often it changed. |
| `start_time` / `end_time` | Its first and last change in the window. |
| `longest_calm_sec` | Whole seconds from a recovery to the next down (for a cost, between two changes); `null` when `count` is below 2. |

To read the events behind an item, pass its `start_time` and `end_time` to
`/adjacency` with the two routers of the link in `node`, or to `/networks` with
the `prefix`.

## Graph status

`GET /api/graph/{graph_time}/status` returns an overall `status` for the graph,
computed from its connectivity and events:

| `status` | When |
|----------|------|
| `critical` | The graph is **disconnected**, or a node went down and has **not** come back. |
| `warning` | The graph is connected, but a node went **down and back up** (a flap), or there are network-down events or link cost changes. |
| `ok` | Events exist but are **up-only**, or there are no events at all and the graph is connected. |
| `no_monitoring_data` | No watcher monitors the graph, so it has no events. |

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

| `status.details` | Meaning |
|------------------|---------|
| `is_connected` | `true` if the topology graph is fully connected. |
| `up_node_events` / `down_node_events` | Counts of node up / down events. |
| `all_host_up_down_events` | Count of all host up/down events (including recovered ones). |
| `network_up_down_events` | Count of network (subnet) up/down events. |
| `adjacency_cost_change_events` | Count of link cost changes (metric changed, not a down). |
| `top_unstable_devices` | Routers with the most events, each with `event_count`, the worst first. |

## Event `object_status`

Link and network events carry `object_status`:

| `object_status` | Meaning |
|-----------------|---------|
| `down` | The link or network went down; `new_cost` is `null`. |
| `up` | It recovered or newly appeared; `old_cost` is `null` for an object that came up. |
| `changed` | The cost changed between two values (not a down or up). |
