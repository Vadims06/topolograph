---
description: "Referência da API de monitoramento do Topolograph: eventos de enlace e de rede, o resumo do que mudou e com que frequência, status do grafo e object_status."
---

# API de monitoramento: eventos, resumo e status

Esta página é a referência para os dados de monitoramento de grafos monitorados: as
listas de eventos, o resumo do que mudou, o `status` do grafo e o
`object_status` do evento.

Eventos existem apenas para grafos de watcher (e para o grafo de demonstração
incluído). Em um servidor self-hosted, coletá-los exige um
[código de ativação](../getting-started/activation.md); os eventos armazenados
continuam legíveis depois que o código termina.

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

Ambas respondem `items`, os mais antigos primeiro, e `pagination`. `adjacency` também
aceita `node` (um roteador, ou repita-o para os enlaces entre dois); `networks`
aceita `node` e `prefix`. Em um evento, `event_detected_by` é o roteador que o
reportou e `event_object` é o que mudou:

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

## Resumo: o que mudou e com que frequência

```
GET /api/events/{graph_time}/summary
```

Um item por enlace ou prefixo que mudou na janela, assim um enlace oscilando é uma
linha com um contador em vez de centenas de eventos. Um objeto que subiu ou caiu e
também mudou de custo tem dois itens, distinguidos por `event_status`. Ele aceita
`last_minutes`, `start_time`, `end_time`, `page` e `per_page`. Ele lê up/down de
enlaces, mudanças de custo IGP de enlaces, up/down de prefixos e mudanças de custo de
prefixos; atributos de TE, SR, SRv6 e flags de roteador estão nas listas de eventos.
Os objetos que estão fora agora vêm primeiro, depois os que mais mudaram.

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
|-------|---------|
| `event_object` | O enlace ou a rede. |
| `event_status` | O estado no fim da janela, `up` ou `down`; `changed` para um custo. |
| `count` | Quantas vezes caiu, ou subiu, se apenas subiu; para um custo, quantas vezes mudou. |
| `start_time` / `end_time` | Sua primeira e sua última mudança na janela. |
| `longest_calm_sec` | Segundos inteiros de uma recuperação até a próxima queda (para um custo, entre duas mudanças); `null` quando `count` é menor que 2. |

Para ler os eventos por trás de um item, passe o `start_time` e o `end_time` dele a
`/adjacency` com os dois roteadores do enlace em `node`, ou a `/networks` com o
`prefix`.

## Status do grafo

`GET /api/graph/{graph_time}/status` retorna um `status` geral para o grafo,
calculado a partir de sua conectividade e eventos:

| `status` | Quando |
|----------|------|
| `critical` | O grafo está **desconectado**, ou um nó caiu e **não** voltou. |
| `warning` | O grafo está conectado, mas um nó **caiu e voltou** (um flap), ou há eventos de rede down ou mudanças de custo de enlace. |
| `ok` | Existem eventos, mas são **apenas de up**, ou não há nenhum evento e o grafo está conectado. |
| `no_monitoring_data` | Nenhum watcher monitora o grafo, então ele não tem eventos. |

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
|------------------|---------|
| `is_connected` | `true` se o grafo de topologia está totalmente conectado. |
| `up_node_events` / `down_node_events` | Contagens de eventos de nó up / down. |
| `all_host_up_down_events` | Contagem de todos os eventos de host up/down (incluindo os recuperados). |
| `network_up_down_events` | Contagem de eventos de rede (sub-rede) up/down. |
| `adjacency_cost_change_events` | Contagem de mudanças de custo de enlace (métrica alterada, não um down). |
| `top_unstable_devices` | Roteadores com mais eventos, cada um com `event_count`, o pior primeiro. |

## `object_status` do evento

Eventos de enlace e de rede carregam `object_status`:

| `object_status` | Significado |
|-----------------|---------|
| `down` | O enlace ou a rede caiu; `new_cost` é `null`. |
| `up` | Recuperou-se ou apareceu agora; `old_cost` é `null` para um objeto que subiu. |
| `changed` | O custo mudou entre dois valores (não um down ou up). |
