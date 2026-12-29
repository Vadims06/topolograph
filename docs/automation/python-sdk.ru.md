---
description: "Python SDK Topolograph: установка из PyPI, загрузка и запросы графов, расчёт путей и реакции на отказ, чтение событий, сбор LSDB по SSH и CLI topo."
---

# Python SDK

**Python SDK Topolograph** - это клиент REST API Topolograph на Python, а
также встроенный **SSH-коллектор**, который собирает LSDB с устройств,
и **CLI** `topo`, построенный поверх него.

[:simple-pypi: topolograph-sdk на PyPI](https://pypi.org/project/topolograph-sdk/){ .md-button }
[:simple-github: vadims06/topolograph-sdk](https://github.com/Vadims06/topolograph-sdk){ .md-button }

## Установка

```bash
pip install topolograph-sdk
```
!!! info "Версии"
    Примеры приведены для SDK 1.1 и Topolograph 3 - своего сервера или
    topolograph.com.

## Подключение

```python
from topolograph import Topolograph

topo = Topolograph(
    url="http://localhost:8080",
    token="your-api-token",   # или переменная TOPOLOGRAPH_TOKEN
)

graph = topo.graphs.get(latest=True)
print(graph.graph_time, graph.protocols, graph.hosts['count'])
print(graph.status()['status'])
```
!!! info "Аутентификация (в порядке приоритета)"
    1. Параметр **token**: `Topolograph(url=..., token=...)`
    2. **Переменная окружения**: `export TOPOLOGRAPH_TOKEN=...`

    Токен создаётся в интерфейсе: **Настройки**, вкладка **API-токены**,
    **Создать токен**. `username` и `password` пока работают, но считаются
    устаревшими.

## Сбор топологии по SSH

SDK может подключаться к устройствам, выполнять нужные для каждого вендора
команды получения LSDB и отдавать сырой вывод, готовый к загрузке. Точные команды
по каждому вендору перечислены на странице
[Поддерживаемые производители](../reference/supported-vendors.md).

```python
from topolograph import TopologyCollector

collector = TopologyCollector("inventory.yaml")
result = collector.collect()

graph = topo.uploader.upload_raw(
    lsdb_text=result.raw_lsdb_text,
    vendor="FRR",
    protocol="isis",
)
```
### Формат инвентаря

```yaml
router1:
  hostname: 172.20.20.2
  username: admin
  password: admin
  vendor: frr
  protocol: isis
  port: 22

router2:
  hostname: 172.20.20.3
  username: admin
  password: admin
  vendor: cisco
  protocol: ospf
```
Для каждого хоста обязательны `hostname`, `username`, `password`, `vendor` и
`protocol` (`ospf` / `isis`). `port` необязателен (по умолчанию 22). Для OSPF
`vendor` - любой производитель с отметкой о SSH-драйвере SDK на странице
[Поддерживаемые производители](../reference/supported-vendors.md), строчными
буквами (`cisco_nxos`, `allied_telesis`, `paloalto`). Для IS-IS: `cisco`,
`juniper`, `frr`, `nokia`, `huawei`. Стартовый файл `inventory.yaml.example`
поставляется вместе с проектом.

## Работа с графами

```python
graphs = topo.graphs.list(protocol="ospf")
graph = topo.graphs.get_by_time("2024-01-15T10:30:00Z")

for node in graph.nodes.all():
    print(node['display_name'], node['node_id'])

graph.networks.find_by_ip("10.10.10.1")
graph.networks.find_by_node("1.1.1.1")
graph.networks.find_by_network("10.10.10.0/24")
```
## Вычисление путей

```python
# Кратчайший путь между узлами
path = graph.paths.shortest("1.1.1.1", "2.2.2.2")
print(path.cost)
# перечисляется не более 100 равноценных путей; здесь полное число
print(path.raw.get("paths_count"))
for p in path.paths:
    print(" -> ".join(n["display_name"] for n in p["nodes"]))

# Между IP-адресами и сетями
graph.paths.shortest_network("192.168.1.1", "192.168.2.1")

# Резервный путь: отказ линка и пересчёт
link = graph.edges_list(src_node="1.1.1.1", dst_node="3.3.3.3")["items"][0]
answer = graph.paths.what_if(failed_edges=[link["edge_key"]],
                             src_node="1.1.1.1", dst_node="2.2.2.2")
for p in answer["result"]["paths_after"]:
    print(" -> ".join(n["display_name"] for n in p["nodes"]))
```
## Реакция сети на отказ

Тестовый случай: отключаются узлы `10.1.1.2` и `10.1.1.4` в топологии из 7
маршрутизаторов.

![Тестовая топология из 7 маршрутизаторов](../static/ui/seven-routers-two-failed.png)

На что отвечает тест:

* Окажется ли какой-то линк перегруженным?
* Нарушится ли связность сети и окажутся ли какие-то узлы изолированными?

**REST API:**

```python
import requests
from pprint import pprint as pp
r = requests.post('http://<topolograph-host>/api/graph/<graph_time>/analyse/what-if',
                  headers={'Authorization': 'Bearer <token>'},
                  json={"failed_nodes": ["10.1.1.2", "10.1.1.4"]})
pp(r.json())
```
Ответ:

```python
{'pagination': {'page': 1, 'per_page': 50, 'total': 0, 'total_pages': 0},
 'result': {'connected': False,
            'links': [],
            'links_total': {'increase': 0, 'decrease': 2},
            'subgraphs': [[{'type': 'node', 'node_id': '10.1.1.1', 'display_name': '10.1.1.1', ...},
                           {'node_id': '10.1.1.3', ...}],
                          [{'node_id': '10.1.123.23', ...},
                           {'node_id': '10.1.123.24', ...}],
                          [{'node_id': '192.168.100.100', ...}]]}}
```
`result.links` перечисляет линки, которые получают больше кратчайших путей, чем
раньше. Здесь таких нет, а два линка получают меньше: их список выводится с
`?change=decrease`.

**SDK:**

```python
graph = topo.graphs.get_by_time("25Nov2021_08h20m45s_7_hosts")

reaction = graph.paths.what_if(failed_nodes=["10.1.1.2", "10.1.1.4"])

print(f"Graph still connected: {reaction['result']['connected']}")
print(f"Disjointed node groups: {reaction['result']['subgraphs']}")
print(f"Links with more and fewer paths: {reaction['result']['links_total']}")

losing = graph.paths.what_if(failed_nodes=["10.1.1.2", "10.1.1.4"], change="decrease")
for link in losing['result']['links']:
    print(link['edge_key'], link['paths_before'], link['paths_after'])
```
## Чтение событий

События есть у графов watcher-ов. На своём сервере для их сбора нужен
[активационный код](../getting-started/activation.md).

```python
for e in graph.events.networks(last_minutes=60)['items']:
    print(e.event_object, e.event_status)

adj = graph.events.adjacency(
    start_time="2024-01-15T10:00:00Z",
    end_time="2024-01-15T11:00:00Z",
)

# по каждому изменённому линку или префиксу, up/down и изменения стоимости отдельно: как часто и в какой период
for item in graph.events.summary(last_minutes=60)['items']:
    print(item['event_object'], item['event_status'], item['count'])
```
См. [События, сводка и статус](../monitoring/events-timeline.md).

## Фильтрация линков по атрибутам TE

```python
graph.edges_list(temetric__gte=100)
graph.edges_list(unreserved_bw_0__lt=1e9)
graph.edges_list(src_node="1.1.1.1", dst_node="2.2.2.2", max_link_bw__gt=1e10)
```
Список атрибутов и операторов - в разделе
[Traffic Engineering](../analysis/traffic-engineering.md).

## Туннели MPLS TE

Чтение результата размещения CSPF для туннелей, объявленных на графе:

```python
graph.lsps_list()                                    # все пути туннелей
graph.lsps_list(status="unplaced")                   # только неразмещённые
graph.lsps_list(via_node="10.10.10.2")               # пути через узел
graph.lsps_list(via_edge="10.10.10.1,10.10.10.2")    # пути через линк
graph.lsps_list(include_path=True)                   # добавить развёрнутый список узлов пути

graph.lsp("TUN_R1_R3")                               # один туннель, путь включён всегда
```
Каждый путь содержит `placed`, `cost`, а если размещение не удалось - ещё
`reason`, `reason_code` и `binding_constraints`. `reason_code` разделяет два
вида отказа, которые требуют противоположных действий: `disconnected`
означает, что пути нет даже при снятии всех ограничений (нужно чинить
топологию), а `constraints_unsatisfiable` означает, что путь существует, но
запрос слишком строгий - нужно ослабить ограничения, перечисленные в
`binding_constraints` (`bandwidth`, `affinity`, `srlg`). Несколько значений
означают, что они блокируют только в комбинации.

Конкретный параллельный/ECMP-линк указывается через `via_edge_key` вместо
`via_edge`; ключ можно получить из `graph.edges_list(include=["edge_key"])`.

Управление туннелями. На своём сервере для добавления или изменения туннеля нужен
[активационный код](../getting-started/activation.md), в любом графе, в том числе
в YAML-диаграммах; для чтения и удаления сохранённого туннеля он не нужен:

```python
graph.add_lsp({"name": "TUN_R1_R3", "src": "10.10.10.1", "dst": "10.10.10.3",
               "bandwidth": "2G"})
graph.update_lsp("TUN_R1_R3", bandwidth="5G")
graph.delete_lsp("TUN_R1_R3")
graph.delete_lsps()                                  # все туннели графа
```
Проверка, существует ли путь, удовлетворяющий ограничениям, без создания
туннеля: она учитывает пропускную способность, уже занятую размещёнными
туннелями:

```python
graph.cspf_path("10.10.10.1", "10.10.10.7",
                bandwidth="5G",
                metric_type="te",
                admin_exclude_any=["red"],
                srlg_exclude=[1001],
                setup_priority=0)
# {'cost': 42, 'paths': [...], 'reason': '', ...}
```
Обычный кратчайший путь игнорирует туннели - так же, как реальная
IP-маршрутизация без autoroute. Чтобы маршрутизировать через туннели с
`autoroute`, передаётся `with_lsps=True`:

```python
graph.paths.shortest("10.10.10.1", "10.10.10.4", with_lsps=True)
```
Сколько TE-полосы пропускания осталось у линка с учётом всех размещённых
туннелей:

```python
graph.edges_list(include=["lsp_left_bw"])
```
Справочник по ключам YAML и правилам размещения CSPF - в разделе
[MPLS TE Tunnels](../analysis/mpls-te-tunnels.md).

## CLI `topo`

SDK устанавливает команду `topo`:

```bash
# Графы
topo graphs --list
topo graphs --latest
topo graphs --list --protocol ospf --watcher production-watcher

# Сбор и загрузка
topo ingest inventory.yaml --protocol isis
topo ingest inventory.yaml --output lsdb.txt
topo ingest inventory.yaml --upload --url http://localhost:8080

# Пути
topo path --src 1.1.1.1 --dst 2.2.2.2
topo path --src 192.168.1.1 --dst 192.168.2.1 --network
topo path --src 1.1.1.1 --dst 2.2.2.2 --graph-time "2024-01-15T10:30:00Z"

# Загрузка готового файла LSDB
topo upload --file lsdb.txt --vendor FRR --protocol isis
topo upload --file lsdb.txt --vendor Cisco --protocol ospf --watcher prod-watcher
```
## Обработка ошибок

```python
from topolograph.exceptions import (
    AuthenticationError, NotFoundError, ValidationError, APIError,
)

try:
    graph = topo.graphs.get_by_time("invalid-time")
except NotFoundError:
    ...
except AuthenticationError:
    ...
except APIError as e:
    print(f"API error: {e}")
```
---

**См. также:** [Получение топологии](../ingestion/index.md) ·
[MCP Server](mcp-server.md)
