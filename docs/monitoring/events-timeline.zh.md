---
description: "Topolograph 监控 API 参考：链路和网络事件、变化内容及次数的摘要、图状态和 object_status。"
---

# 监控 API：事件、摘要与状态

本页是受监控图的监控数据参考文档：事件列表、变化摘要、图的 `status` 以及事件的
`object_status`。

事件只存在于 Watcher 图（以及内置演示图）中。在自托管服务器上，收集事件需要
[激活码](../getting-started/activation.md)；激活码到期后，已存储的事件仍可读取。

## 事件列表

```
GET /api/events/{graph_time}/adjacency    link events, SRv6 and SR changes
GET /api/events/{graph_time}/networks     network up/down and cost changes
    ?last_minutes=<int>       (optional, overrides start_time and end_time)
    ?start_time=<ISO 8601>    (optional, e.g. 2025-06-30T20:00:00Z)
    ?end_time=<ISO 8601>      (optional, default now)
    ?page=<int>               (optional, default 1)
    ?per_page=<int>           (optional, default 50)
```

两者都返回 `items`（最早的在前）和 `pagination`。`adjacency` 还接受 `node`
（一台路由器，或重复该参数以获取两台之间的链路）；`networks` 接受 `node` 和
`prefix`。在事件中，`event_detected_by` 是上报该事件的路由器，`event_object`
是发生变化的对象：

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

## 摘要：发生了什么变化以及次数

```
GET /api/events/{graph_time}/summary
```

在时间窗口内发生变化的每条链路或前缀对应一项，因此一条抖动的链路是带计数器的
一行，而不是数百个事件。既发生了 up/down 又改变了开销的对象有两项，通过
`event_status` 区分。它接受 `last_minutes`、`start_time`、`end_time`、`page` 和
`per_page`。它读取链路 up/down、链路的 IGP 开销变化、前缀 up/down 以及前缀开销
变化；TE 属性、SR、SRv6 和路由器标志位于事件列表中。当前处于 down 状态的对象
排在最前，其次是变化最多的。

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

| 字段 | 含义 |
|-------|---------|
| `event_object` | 链路或网络。 |
| `event_status` | 时间窗口结束时的状态，`up` 或 `down`；开销为 `changed`。 |
| `count` | 下线的次数，或者在只有上线时为上线次数；对于开销，为变化次数。 |
| `start_time` / `end_time` | 时间窗口内它的第一次和最后一次变化。 |
| `longest_calm_sec` | 从一次恢复到下一次下线的整秒数（对于开销，为两次变化之间）；当 `count` 小于 2 时为 `null`。 |

要读取某一项背后的事件，请将其 `start_time` 和 `end_time` 连同链路两端的两台
路由器（放入 `node`）传给 `/adjacency`，或连同 `prefix` 传给 `/networks`。

## 图状态

`GET /api/graph/{graph_time}/status` 返回该图的整体 `status`，根据其连通性和
事件计算得出：

| `status` | 何时出现 |
|----------|------|
| `critical` | 图**已断开**，或某个节点下线后**未**恢复。 |
| `warning` | 图是连通的，但有节点**下线后又上线**（一次抖动），或者存在网络下线事件或链路开销变化。 |
| `ok` | 存在事件，但**只有 up**，或者根本没有任何事件且图是连通的。 |
| `no_monitoring_data` | 没有 Watcher 监控该图，因此没有事件。 |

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

| `status.details` | 含义 |
|------------------|---------|
| `is_connected` | 如果拓扑图是完全连通的，则为 `true`。 |
| `up_node_events` / `down_node_events` | 节点 up / down 事件的计数。 |
| `all_host_up_down_events` | 所有主机 up/down 事件的计数（包括已恢复的）。 |
| `network_up_down_events` | 网络（子网）up/down 事件的计数。 |
| `adjacency_cost_change_events` | 链路开销变化的计数（度量发生变化，而非下线）。 |
| `top_unstable_devices` | 事件最多的路由器，每个带有 `event_count`，最严重的在前。 |

## 事件的 `object_status`

链路和网络事件带有 `object_status`：

| `object_status` | 含义 |
|-----------------|---------|
| `down` | 链路或网络下线；`new_cost` 为 `null`。 |
| `up` | 已恢复或新出现；对于上线的对象，`old_cost` 为 `null`。 |
| `changed` | 开销在两个值之间变化（不是下线或上线）。 |
