---
description: "Formas de automatizar o Topolograph: SDK Python e CLI topo, servidor MCP para agentes LLM, agente de IA em linguagem natural e API REST."
---

# Automação e APIs

Tudo o que se faz na interface do Topolograph também pode ser feito de forma
programática. Escolha a opção que se encaixa no seu fluxo de trabalho:

<div class="grid cards" markdown>

-   :material-language-python:{ .lg .middle } __SDK em Python__

    ---

    Um cliente Python da API REST, um coletor de LSDB via SSH (Nornir) e a
    CLI `topo`.

    [:octicons-arrow-right-24: SDK em Python](python-sdk.md)

-   :material-server-network:{ .lg .middle } __Servidor MCP__

    ---

    Expõe a API do Topolograph a agentes de LLM via Model Context Protocol.

    [:octicons-arrow-right-24: Servidor MCP](mcp-server.md)

-   :material-robot-happy-outline:{ .lg .middle } __Agente de IA__

    ---

    Um assistente em linguagem natural que responde perguntas sobre a sua rede
    ao vivo.

    [:octicons-arrow-right-24: Agente de IA](ai-agent.md)

</div>

## A API REST por trás de tudo

Todas essas opções são construídas sobre a API REST do Topolograph. O schema
completo e interativo fica disponível em **`/api/ui/`** na sua instância (no
serviço hospedado, [topolograph.com/api/ui](https://topolograph.com/api/ui/)).

### Token de API

Abra **Configurações**, aba **Tokens de API**, e pressione **Criar token**. O valor
é mostrado uma única vez. Envie-o em cada requisição:

```python
headers = {'Authorization': 'Bearer <token>'}
```

Entrar na API com e-mail e senha está obsoleto e será removido na próxima versão.

### Enviar um grafo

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

`igp_protocol` é `ospf` ou `isis`. A resposta contém:

* uma diferença em relação ao grafo enviado anteriormente
* o número de nós e redes, com e sem backup
* o resultado das verificações (por exemplo, se há enlaces assimétricos)

Aqui um custo mudou em um enlace e uma rede foi substituída por outra:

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

### Caminho mais curto

`GET /api/graph/{graph_time}/path/{node_a}/{node_b}` retorna o custo do caminho, os
caminhos de custo igual e os enlaces sem backup (se um desses enlaces cair, a
conectividade entre os dois nós é perdida). Os nós são informados por router ID,
hostname ou System ID do IS-IS.

```python
graph = 'https://topolograph.com/api/graph/<graph_time>'
r = requests.get(f'{graph}/path/192.168.100.100/10.1.123.23', headers=headers)
```

Resposta:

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

`paths` contém no máximo 100 caminhos de custo igual; `paths_count` é o número
total. Ele está ausente em um caminho que atravessa um túnel, no qual apenas um
caminho é calculado.

![Caminho mais curto no grafo](../static/ui/seven-routers-paths.png)

### Caminho de backup

`POST /api/graph/{graph_time}/analyse/what-if` mostra como a rede reage quando
enlaces ou roteadores estão fora. Com `from` e `to`, também lista os caminhos entre
os dois antes e depois da mudança. Um enlace é identificado pelo seu `edge_key`;
obtenha-o na lista de enlaces:

```python
r = requests.get(f'{graph}/edges', headers=headers,
                 params={'src_node': '10.1.1.4', 'dst_node': '10.1.1.2', 'include': 'edge_key'})
edge_key = r.json()['items'][0]['edge_key']   # '10.1.1.4|10.1.1.2|ip:10.1.24.4'

r = requests.post(f'{graph}/analyse/what-if', headers=headers,
                  json={'from': '192.168.100.100', 'to': '10.1.123.23', 'failed_edges': [edge_key]})
```

Um enlace com falha fica fora nos dois sentidos; enlaces paralelos entre os mesmos
roteadores continuam ativos. `failed_nodes` derruba roteadores, `changed_costs`
define um novo custo em um sentido de um enlace.

Resposta:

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

`result.links` lista os enlaces que carregam mais caminhos mais curtos do que antes,
os mais alterados primeiro. Acrescente `?change=decrease` para os que carregam menos.

![Caminho de backup no grafo](../static/ui/seven-routers-backup.png)

### Caminho mais curto entre redes

`GET /api/graph/{graph_time}/path/network` aceita endereços IP e redes IP.
Exemplo: um caminho entre `192.1.113.99` e `192.1.213.0/24`.

```python
r = requests.get(f'{graph}/path/network', headers=headers,
                 params={'src_ip_or_network': '192.1.113.99', 'dst_ip_or_network': '192.1.213.0/24'})
```

Resposta:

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

`matched` é o prefixo anunciado que a rota seguiu.

![Caminho mais curto entre redes](../static/ui/seven-routers-networks.png)

Para qualquer coisa além de uma chamada pontual, o [SDK em Python](python-sdk.md)
oferece uma interface muito mais amigável sobre os mesmos endpoints.

!!! tip "Projetado para ser amigável a LLMs"
    O modelo de dados do Topolograph corresponde de forma natural a perguntas em
    linguagem natural, e é por isso que o [servidor MCP](mcp-server.md) e o
    [agente de IA](ai-agent.md) existem: pergunte "qual é o caminho entre
    esses dois IPs?" em vez de montar uma chamada de API.
