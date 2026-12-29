---
description: "Formas de automatizar Topolograph: el SDK de Python y la CLI topo, el servidor MCP para agentes LLM, el agente de IA en lenguaje natural y la API REST."
---

# Automatización y APIs

Todo lo que puede hacer en la interfaz de Topolograph, puede hacerlo de forma
programática. Elija la vía que encaje con su flujo de trabajo:

<div class="grid cards" markdown>

-   :material-language-python:{ .lg .middle } __Python SDK__

    ---

    Un cliente Python de la API REST, un recolector de LSDB por SSH (Nornir) y la
    CLI `topo`.

    [:octicons-arrow-right-24: Python SDK](python-sdk.md)

-   :material-server-network:{ .lg .middle } __MCP Server__

    ---

    Exponga la API de Topolograph a agentes LLM mediante Model Context Protocol.

    [:octicons-arrow-right-24: MCP Server](mcp-server.md)

-   :material-robot-happy-outline:{ .lg .middle } __AI Agent__

    ---

    Un asistente en lenguaje natural que responde preguntas sobre su red en vivo.

    [:octicons-arrow-right-24: AI Agent](ai-agent.md)

</div>

## La API REST que hay debajo

Todo esto se construye sobre la API REST de Topolograph. El esquema completo e
interactivo está en **`/api/ui/`** de su instancia (para el servicio alojado,
[topolograph.com/api/ui](https://topolograph.com/api/ui/)).

### Token de API

Abra **Ajustes**, pestaña **Tokens de API**, y pulse **Crear token**. El valor se
muestra una sola vez. Envíelo con cada solicitud:

```python
headers = {'Authorization': 'Bearer <token>'}
```

El inicio de sesión en la API con correo y contraseña está obsoleto y se eliminará
en la próxima versión.

### Subir un grafo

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

`igp_protocol` es `ospf` o `isis`. La respuesta contiene:

* las diferencias con el grafo subido anteriormente
* el número de nodos y redes, con y sin respaldo
* el resultado de las comprobaciones (por ejemplo, si hay enlaces asimétricos)

Aquí cambió el costo de un enlace y una red fue reemplazada por otra:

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

### Ruta más corta

`GET /api/graph/{graph_time}/path/{node_a}/{node_b}` devuelve el costo de la ruta,
las rutas de igual costo y los enlaces sin respaldo (si un enlace así cae, se pierde
la conectividad entre los dos nodos). Los nodos se indican por router ID, hostname o
System ID de IS-IS.

```python
graph = 'https://topolograph.com/api/graph/<graph_time>'
r = requests.get(f'{graph}/path/192.168.100.100/10.1.123.23', headers=headers)
```

Respuesta:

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

`paths` contiene como máximo 100 rutas de igual costo; `paths_count` es el número
total. No está en una ruta que cruza un túnel, donde solo se calcula una ruta.

![Ruta más corta en el grafo](../static/ui/seven-routers-paths.png)

### Ruta de respaldo

`POST /api/graph/{graph_time}/analyse/what-if` muestra cómo reacciona la red cuando
caen enlaces o routers. Con `from` y `to` también lista las rutas entre ambos antes y
después del cambio. Un enlace se nombra por su `edge_key`; pídala a la lista de
enlaces:

```python
r = requests.get(f'{graph}/edges', headers=headers,
                 params={'src_node': '10.1.1.4', 'dst_node': '10.1.1.2', 'include': 'edge_key'})
edge_key = r.json()['items'][0]['edge_key']   # '10.1.1.4|10.1.1.2|ip:10.1.24.4'

r = requests.post(f'{graph}/analyse/what-if', headers=headers,
                  json={'from': '192.168.100.100', 'to': '10.1.123.23', 'failed_edges': [edge_key]})
```

Un enlace fallado está caído en ambos sentidos; los enlaces paralelos entre los
mismos routers siguen arriba. `failed_nodes` apaga routers, `changed_costs` fija un
costo nuevo en un sentido de un enlace.

Respuesta:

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

`result.links` lista los enlaces que llevan más rutas más cortas que antes, primero
los que más cambiaron. Añada `?change=decrease` para los que llevan menos.

![Ruta de respaldo en el grafo](../static/ui/seven-routers-backup.png)

### Ruta más corta entre redes

`GET /api/graph/{graph_time}/path/network` acepta direcciones IP y redes IP.
Ejemplo: una ruta entre `192.1.113.99` y `192.1.213.0/24`.

```python
r = requests.get(f'{graph}/path/network', headers=headers,
                 params={'src_ip_or_network': '192.1.113.99', 'dst_ip_or_network': '192.1.213.0/24'})
```

Respuesta:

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

`matched` es el prefijo anunciado que siguió la ruta.

![Ruta más corta entre redes](../static/ui/seven-routers-networks.png)

Para algo más que una llamada puntual, el [SDK de Python](python-sdk.md) ofrece una
interfaz mucho más cómoda sobre los mismos endpoints.

!!! tip "Pensado para los LLM"
    El modelo de datos de Topolograph se corresponde bien con preguntas en lenguaje
    natural, por eso existen el [servidor MCP](mcp-server.md) y el
    [agente de IA](ai-agent.md): pregunte "¿cuál es la ruta entre estas dos IP?" en
    lugar de construir una llamada a la API.
