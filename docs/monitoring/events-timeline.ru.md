---
description: "Справочник по API мониторинга Topolograph: события линков и сетей, сводка о том, что и как часто менялось, статус графа и object_status."
---

# API мониторинга: события, сводка и статус

Эта страница - справочник по данным мониторинга отслеживаемых графов: спискам
событий, сводке изменений, `status` графа и `object_status` события.

События существуют только для графов watcher-ов (и встроенного демо-графа). На
своём сервере для их сбора нужен
[активационный код](../getting-started/activation.md); сохранённые события
доступны для чтения и после окончания его срока.

## Списки событий

```
GET /api/events/{graph_time}/adjacency    события линков, изменения SRv6 и SR
GET /api/events/{graph_time}/networks     появление и пропадание сетей, изменения стоимости
    ?last_minutes=<int>       (optional, overrides start_time and end_time)
    ?start_time=<ISO 8601>    (optional, e.g. 2025-06-30T20:00:00Z)
    ?end_time=<ISO 8601>      (optional, default now)
    ?page=<int>               (optional, default 1)
    ?per_page=<int>           (optional, default 50)
```

Оба возвращают `items`, начиная с самых старых, и `pagination`. `adjacency`
также принимает `node` (один роутер; если повторить параметр, то линки между
двумя), а `networks` принимает `node` и `prefix`. В событии `event_detected_by` -
это роутер, который о нём сообщил, а `event_object` - то, что изменилось:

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

## Сводка: что и как часто менялось

```
GET /api/events/{graph_time}/summary
```

По одному элементу на каждый линк или префикс, изменившийся за период, поэтому
флапающий линк - это одна строка со счётчиком вместо сотен событий. Объект,
который и пропадал или появлялся, и менял стоимость, имеет два элемента; они
различаются по `event_status`. Принимаются `last_minutes`, `start_time`,
`end_time`, `page` и `per_page`. Сводка учитывает подъём и разрыв линков,
изменения IGP-стоимости линков, появление и пропадание префиксов и изменения
стоимости префиксов; TE-атрибуты, SR, SRv6 и флаги роутеров есть в списках
событий. Сначала идут объекты, которые сейчас в состоянии down, затем самые часто
меняющиеся.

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

| Поле | Значение |
|-------|---------|
| `event_object` | Линк или сеть. |
| `event_status` | Состояние на конец периода, `up` или `down`; `changed` для стоимости. |
| `count` | Сколько раз объект пропадал, или появлялся, если только появлялся; для стоимости - сколько раз она менялась. |
| `start_time` / `end_time` | Первое и последнее изменение за период. |
| `longest_calm_sec` | Целые секунды от восстановления до следующего down (для стоимости - между двумя изменениями); `null`, если `count` меньше 2. |

Чтобы прочитать события одного элемента, его `start_time` и `end_time` передаются
в `/adjacency` вместе с двумя роутерами линка в `node` или в `/networks` вместе с
`prefix`.

## Статус графа

`GET /api/graph/{graph_time}/status` возвращает общий `status` графа,
вычисляемый по его связности и событиям:

| `status` | Когда |
|----------|------|
| `critical` | Граф **разорван (disconnected)**, или узел ушёл в down и **не** вернулся. |
| `warning` | Граф связен, но узел ушёл в **down и вернулся в up** (флап), либо есть события пропадания сети или изменения стоимости линка. |
| `ok` | События есть, но они **только up**, либо событий нет и граф связен. |
| `no_monitoring_data` | Ни один watcher не отслеживает граф, поэтому событий у него нет. |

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

| `status.details` | Значение |
|------------------|---------|
| `is_connected` | `true`, если граф топологии полностью связен. |
| `up_node_events` / `down_node_events` | Число событий up / down узлов. |
| `all_host_up_down_events` | Число всех событий up/down хостов (включая восстановившиеся). |
| `network_up_down_events` | Число событий up/down сетей (подсетей). |
| `adjacency_cost_change_events` | Число изменений стоимости линков (изменилась метрика, а не down). |
| `top_unstable_devices` | Роутеры с наибольшим числом событий, у каждого `event_count`, самые проблемные первыми. |

## `object_status` события

События линков и сетей несут `object_status`:

| `object_status` | Значение |
|-----------------|---------|
| `down` | Линк или сеть ушли в down; `new_cost` равен `null`. |
| `up` | Объект восстановился или появился впервые; у появившегося объекта `old_cost` равен `null`. |
| `changed` | Стоимость изменилась с одного значения на другое (не down и не up). |
