---
description: "Способы автоматизации Topolograph: Python SDK и CLI topo, MCP-сервер для LLM-агентов, AI-агент с естественным языком и REST API."
---

# Автоматизация и API

Всё, что можно сделать в интерфейсе Topolograph, можно сделать и программно.
Интерфейс выбирается под свой сценарий работы:

<div class="grid cards" markdown>

-   :material-language-python:{ .lg .middle } __Python SDK__

    ---

    Клиент REST API на Python, SSH-коллектор LSDB (на базе Nornir) и CLI `topo`.

    [:octicons-arrow-right-24: Python SDK](python-sdk.md)

-   :material-server-network:{ .lg .middle } __MCP Server__

    ---

    Предоставляет API Topolograph для LLM-агентов через Model Context Protocol.

    [:octicons-arrow-right-24: MCP Server](mcp-server.md)

-   :material-robot-happy-outline:{ .lg .middle } __AI Agent__

    ---

    Ассистент на естественном языке, который отвечает на вопросы о вашей сети
    в реальном времени.

    [:octicons-arrow-right-24: AI Agent](ai-agent.md)

</div>

## REST API в основе

Всё перечисленное построено на REST API Topolograph. Полная интерактивная
схема доступна по адресу **`/api/ui/`** на своём экземпляре (для облачного
сервиса - [topolograph.com/api/ui](https://topolograph.com/api/ui/)).

### API-токен

В разделе **Настройки** на вкладке **API-токены** нужно нажать **Создать токен**.
Значение показывается один раз. Оно передаётся с каждым запросом:

```python
headers = {'Authorization': 'Bearer <token>'}
```
Вход в API с email и паролем считается устаревшим и будет убран в следующем
релизе.

### Загрузка графа

```python
import requests
from pprint import pprint as pp

headers = {'Authorization': 'Bearer <token>'}
with open('lsdb_output.txt') as f:
    lsdb_output = f.read()
r = requests.post('https://topolograph.com/api/graph', headers=headers,
                  json={'lsdb_output': lsdb_output, 'vendor_device': 'Quagga', 'igp_protocol': 'ospf'})
pp(r.json())
```
`igp_protocol` - это `ospf` или `isis`. Ответ содержит:

* diff с ранее загруженным графом
* число узлов и сетей, с резервированием и без него
* результат проверок (например, есть ли асимметричные линки)

Здесь на одном линке изменилась стоимость, а одна сеть заменилась другой:

```python
{'areas': ['0.0.0.1'],
 'diff': {'compared_with_graph_time': '28Dec2026_17h39m45s_7_hosts',
          'graphs_diff': {'links': [{'type': 'link',
                                     'edge_key': '10.1.1.2|10.1.1.4|ip:10.1.24.2',
                                     'src': {'type': 'node', 'node_id': '10.1.1.2', 'display_name': '10.1.1.2',
                                             'router_id': '10.1.1.2', 'systemid': None},
                                     'dst': {'type': 'node', 'node_id': '10.1.1.4', ...},
                                     'cost': 25,
                                     'old_cost': 10,
                                     'link_status': 'changed',
                                     ...}],
                          'new_nodes': [],
                          'old_nodes': []},
          'networks_diff': {'new_subnets': [{'type': 'network', 'prefix': '192.1.214.0/24',
                                             'advertised_by': [{'type': 'node', 'node_id': '10.1.1.2', ...}]}],
                            'old_subnets': [{'type': 'network', 'prefix': '192.1.213.0/24',
                                             'advertised_by': [{'type': 'node', 'node_id': '10.1.1.2', ...}]}]}},
 'graph_time': '28Dec2026_17h39m57s_7_hosts',
 'hosts': {'count': 7},
 'networks': {'backuped': 4, 'count': 20, 'notbackuped': 16},
 'reports': {'asym_edges_pass_status': False},
 'timestamp': '2026-12-28T17:39:57.663Z',
 ...}
```
### Кратчайший путь

`GET /api/graph/{graph_time}/path/{node_a}/{node_b}` возвращает стоимость пути,
равноценные пути и линки без резерва (если такой линк падает, связность между
двумя узлами теряется). Узлы задаются по router ID, имени хоста или IS-IS System
ID.

```python
graph = 'https://topolograph.com/api/graph/<graph_time>'
r = requests.get(f'{graph}/path/192.168.100.100/10.1.123.23', headers=headers)
```
Ответ:

```python
r.json()
{'from': {'type': 'node', 'node_id': '192.168.100.100', 'display_name': '192.168.100.100',
          'router_id': '192.168.100.100', 'systemid': None},
 'to': {'type': 'node', 'node_id': '10.1.123.23', ...},
 'cost': 30,
 'paths_count': 1,
 'paths': [{'cost': 30,
            'nodes': [{'node_id': '192.168.100.100', ...}, {'node_id': '10.1.1.4', ...},
                      {'node_id': '10.1.1.2', ...}, {'node_id': '10.1.123.23', ...}],
            'links': [{'type': 'link',
                       'edge_key': '192.168.100.100|10.1.1.4|ip:172.17.0.100',
                       'src': {...}, 'dst': {...},
                       'local_ip_address': '172.17.0.100',
                       'remote_ip_address': '172.17.0.1',
                       'cost': 10},
                      ...]}],
 'links_without_backup': [{'edge_key': '192.168.100.100|10.1.1.4|ip:172.17.0.100', ...}]}
```
`paths` содержит не более 100 равноценных путей; `paths_count` - их полное число.
Его нет у пути, проходящего через туннель, где вычисляется только один путь.

![Кратчайший путь на графе](../static/ui/seven-routers-paths.png)

### Резервный путь

`POST /api/graph/{graph_time}/analyse/what-if` показывает, как реагирует сеть,
когда линки или маршрутизаторы выключены. С `from` и `to` он также перечисляет
пути между этими двумя точками до и после изменения. Линк задаётся своим
`edge_key`; его можно получить из списка линков:

```python
r = requests.get(f'{graph}/edges', headers=headers,
                 params={'src_node': '10.1.1.4', 'dst_node': '10.1.1.2', 'include': 'edge_key'})
edge_key = r.json()['items'][0]['edge_key']   # '10.1.1.4|10.1.1.2|ip:10.1.24.4'

r = requests.post(f'{graph}/analyse/what-if', headers=headers,
                  json={'from': '192.168.100.100', 'to': '10.1.123.23', 'failed_edges': [edge_key]})
```
Отказавший линк не работает в обе стороны; параллельные линки между теми же
маршрутизаторами остаются в работе. `failed_nodes` выключает маршрутизаторы,
`changed_costs` задаёт новую стоимость на одном направлении линка.

Ответ:

```python
r.json()
{'result': {'connected': True,
            'subgraphs': [],
            'from': {'node_id': '192.168.100.100', ...},
            'to': {'node_id': '10.1.123.23', ...},
            'paths_before': [{'cost': 30, 'nodes': [...], 'links': [...]}],
            'paths_before_count': 1,
            'paths_after': [{'cost': 40,
                             'nodes': [{'node_id': '192.168.100.100', ...}, {'node_id': '10.1.1.4', ...},
                                       {'node_id': '10.1.1.3', ...}, {'node_id': '10.1.1.2', ...},
                                       {'node_id': '10.1.123.23', ...}],
                             'links': [...]}],
            'paths_after_count': 1,
            'links_total': {'increase': 6, 'decrease': 2},
            'links': [{'edge_key': '10.1.1.2|10.1.1.3|ip:10.1.23.2',
                       'paths_before': 4.5,
                       'paths_after': 12.0,
                       ...},
                      ...]},
 'pagination': {'page': 1, 'per_page': 50, 'total': 6, 'total_pages': 1}}
```
`result.links` перечисляет линки, по которым проходит больше кратчайших путей,
чем раньше, начиная с самых изменившихся. С `?change=decrease` выводятся те, по
которым их проходит меньше.

![Резервный путь на графе](../static/ui/seven-routers-backup.png)

### Кратчайший путь между сетями

`GET /api/graph/{graph_time}/path/network` принимает IP-адреса и IP-сети. Пример:
путь между `192.1.113.99` и `192.1.213.0/24`.

```python
r = requests.get(f'{graph}/path/network', headers=headers,
                 params={'src_ip_or_network': '192.1.113.99', 'dst_ip_or_network': '192.1.213.0/24'})
```
Ответ:

```python
r.json()
{'from': {'type': 'network', 'prefix': '192.1.113.99/32'},
 'to': {'type': 'network', 'prefix': '192.1.213.0/24'},
 'cost': 20,
 'paths_count': 2,
 'paths': [{'cost': 20,
            'matched': {'type': 'network', 'prefix': '192.1.213.0/24'},
            'nodes': [{'node_id': '10.1.1.1', ...}, {'node_id': '10.1.1.4', ...}, {'node_id': '10.1.1.2', ...}],
            'links': [...]},
           {'cost': 20,
            'matched': {'type': 'network', 'prefix': '192.1.213.0/24'},
            'nodes': [{'node_id': '10.1.1.1', ...}, {'node_id': '10.1.1.3', ...}, {'node_id': '10.1.1.2', ...}],
            'links': [...]}],
 'links_without_backup': []}
```
`matched` - это анонсированный префикс, по которому прошёл маршрут.

![Кратчайший путь между сетями](../static/ui/seven-routers-networks.png)

Для чего-то большего, чем разовый вызов, [Python SDK](python-sdk.md) даёт
гораздо более удобный интерфейс к тем же эндпоинтам.

!!! tip "Изначально удобен для LLM"
    Модель данных Topolograph естественно ложится на вопросы на естественном
    языке - именно поэтому существуют [MCP-сервер](mcp-server.md) и
    [AI-агент](ai-agent.md): можно спросить «какой путь между этими двумя IP?»
    вместо того, чтобы формировать вызов API.
