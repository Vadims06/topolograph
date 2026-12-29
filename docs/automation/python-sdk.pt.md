---
description: "SDK Python do Topolograph: instalação via PyPI, envio e consulta de grafos, cálculo de caminhos e reação a falhas, leitura de eventos, coleta de LSDB por SSH e CLI topo."
---

# SDK em Python

O **SDK em Python do Topolograph** é um cliente da API REST do Topolograph escrito
em Python, além de um **coletor SSH** integrado que reúne LSDBs dos seus
dispositivos e de uma **CLI** `topo` construída sobre ele.

[:simple-pypi: topolograph-sdk no PyPI](https://pypi.org/project/topolograph-sdk/){ .md-button }
[:simple-github: vadims06/topolograph-sdk](https://github.com/Vadims06/topolograph-sdk){ .md-button }

## Instalação

```bash
pip install topolograph-sdk
```

!!! info "Versões"
    Os exemplos são para o SDK 1.1 e o Topolograph 3, self-hosted ou
    topolograph.com.

## Conexão

```python
from topolograph import Topolograph

topo = Topolograph(
    url="http://localhost:8080",
    token="your-api-token",   # or set TOPOLOGRAPH_TOKEN
)

graph = topo.graphs.get(latest=True)
print(graph.graph_time, graph.protocols, graph.hosts['count'])
print(graph.status()['status'])
```

!!! info "Autenticação (em ordem de prioridade)"
    1. **Token** como parâmetro: `Topolograph(url=..., token=...)`
    2. **Variável de ambiente**: `export TOPOLOGRAPH_TOKEN=...`

    Crie o token na interface: **Configurações**, aba **Tokens de API**,
    **Criar token**. `username` e `password` ainda funcionam, mas estão obsoletos.

## Coletar a topologia via SSH

O SDK pode fazer login nos seus dispositivos, executar os comandos de LSDB
corretos por fabricante, e entregar a você a saída bruta — pronta para envio.
Os comandos exatos por fabricante estão listados na página
[Fornecedores suportados](../reference/supported-vendors.md).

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

### Formato do inventário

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

Obrigatório por host: `hostname`, `username`, `password`, `vendor` e `protocol`
(`ospf` / `isis`). `port` é opcional (o padrão é 22). Para OSPF, `vendor` é
qualquer fornecedor marcado com driver SSH do SDK em
[Fornecedores suportados](../reference/supported-vendors.md), em minúsculas
(`cisco_nxos`, `allied_telesis`, `paloalto`). Para IS-IS: `cisco`, `juniper`,
`frr`, `nokia`, `huawei`. Um arquivo inicial, `inventory.yaml.example`,
acompanha o projeto.

## Trabalhando com grafos

```python
graphs = topo.graphs.list(protocol="ospf")
graph = topo.graphs.get_by_time("2024-01-15T10:30:00Z")

for node in graph.nodes.all():
    print(node['display_name'], node['node_id'])

graph.networks.find_by_ip("10.10.10.1")
graph.networks.find_by_node("1.1.1.1")
graph.networks.find_by_network("10.10.10.0/24")
```

## Calculando caminhos

```python
# Shortest path between nodes
path = graph.paths.shortest("1.1.1.1", "2.2.2.2")
print(path.cost)
# at most 100 equal-cost paths are listed; this is the full number
print(path.raw.get("paths_count"))
for p in path.paths:
    print(" -> ".join(n["display_name"] for n in p["nodes"]))

# Between IPs/networks
graph.paths.shortest_network("192.168.1.1", "192.168.2.1")

# Backup path: fail a link and recompute
link = graph.edges_list(src_node="1.1.1.1", dst_node="3.3.3.3")["items"][0]
answer = graph.paths.what_if(failed_edges=[link["edge_key"]],
                             src_node="1.1.1.1", dst_node="2.2.2.2")
for p in answer["result"]["paths_after"]:
    print(" -> ".join(n["display_name"] for n in p["nodes"]))
```

## Reação da rede a uma falha

Caso de teste: desligar os nós `10.1.1.2` e `10.1.1.4` em uma topologia de 7 roteadores.

![Topologia de teste com 7 roteadores](../static/ui/seven-routers-two-failed.png)

O que o teste responde:

* Algum enlace ficará sobrecarregado?
* A alcançabilidade da rede será quebrada, e alguns nós ficarão isolados?

**API REST:**

```python
import requests
from pprint import pprint as pp
r = requests.post('http://<topolograph-host>/api/graph/<graph_time>/analyse/what-if',
                  headers={'Authorization': 'Bearer <token>'},
                  json={"failed_nodes": ["10.1.1.2", "10.1.1.4"]})
pp(r.json())
```

Resposta:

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

`result.links` lista os enlaces que passam a ter mais caminhos mais curtos do que
antes. Aqui nenhum passa, e dois passam a ter menos: acrescente `?change=decrease`
para listá-los.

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

## Lendo eventos

Eventos existem para grafos de watcher. Em um servidor self-hosted, coletá-los exige um
[código de ativação](../getting-started/activation.md).

```python
for e in graph.events.networks(last_minutes=60)['items']:
    print(e.event_object, e.event_status)

adj = graph.events.adjacency(
    start_time="2024-01-15T10:00:00Z",
    end_time="2024-01-15T11:00:00Z",
)

# per changed link or prefix, up/down and cost changes apart: how often and between which times
for item in graph.events.summary(last_minutes=60)['items']:
    print(item['event_object'], item['event_status'], item['count'])
```

Veja [Eventos, resumo e status](../monitoring/events-timeline.md).

## Filtrando enlaces por atributos de TE

```python
graph.edges_list(temetric__gte=100)
graph.edges_list(unreserved_bw_0__lt=1e9)
graph.edges_list(src_node="1.1.1.1", dst_node="2.2.2.2", max_link_bw__gt=1e10)
```

Veja [Traffic Engineering](../analysis/traffic-engineering.md) para a lista de
atributos e operadores.

## Túneis MPLS TE

Leia o resultado do posicionamento CSPF dos túneis declarados em um grafo:

```python
graph.lsps_list()                                    # every tunnel path
graph.lsps_list(status="unplaced")                   # only what failed to place
graph.lsps_list(via_node="10.10.10.2")               # paths crossing a node
graph.lsps_list(via_edge="10.10.10.1,10.10.10.2")    # paths crossing a link
graph.lsps_list(include_path=True)                   # add the expanded node path

graph.lsp("TUN_R1_R3")                               # one tunnel, path always included
```

Cada caminho carrega `placed`, `cost`, e — quando falhou — `reason`,
`reason_code` e `binding_constraints`. `reason_code` separa as duas falhas que
exigem correções opostas: `disconnected` significa que não existe caminho nem
mesmo removendo todas as restrições (é preciso corrigir a topologia), enquanto
`constraints_unsatisfiable` significa que existe um caminho, mas a solicitação
é restritiva demais — relaxe as restrições indicadas em `binding_constraints`
(`bandwidth`, `affinity`, `srlg`). Várias entradas indicam que elas só bloqueiam
em combinação.

Use `via_edge_key` em vez de `via_edge` para fixar um enlace paralelo/ECMP
exato; obtenha a chave em `graph.edges_list(include=["edge_key"])`.

Gerenciando túneis. Em um servidor self-hosted, adicionar ou alterar um túnel exige um
[código de ativação](../getting-started/activation.md), em qualquer grafo, também em
diagramas YAML; ler e excluir um túnel armazenado não exige:

```python
graph.add_lsp({"name": "TUN_R1_R3", "src": "10.10.10.1", "dst": "10.10.10.3",
               "bandwidth": "2G"})
graph.update_lsp("TUN_R1_R3", bandwidth="5G")
graph.delete_lsp("TUN_R1_R3")
graph.delete_lsps()                                  # all tunnels on the graph
```

Verifique se existe um caminho que satisfaça as restrições, sem criar um
túnel — a verificação leva em conta a largura de banda já reservada pelos
túneis já posicionados:

```python
graph.cspf_path("10.10.10.1", "10.10.10.7",
                bandwidth="5G",
                metric_type="te",
                admin_exclude_any=["red"],
                srlg_exclude=[1001],
                setup_priority=0)
# {'cost': 42, 'paths': [...], 'reason': '', ...}
```

Um caminho mais curto simples ignora os túneis, assim como o encaminhamento IP
real faz sem autoroute. Passe `with_lsps=True` para rotear sobre túneis com
`autoroute`:

```python
graph.paths.shortest("10.10.10.1", "10.10.10.4", with_lsps=True)
```

Quanto de largura de banda de TE ainda resta em um enlace depois de contabilizar
todos os túneis posicionados:

```python
graph.edges_list(include=["lsp_left_bw"])
```

Veja [Túneis MPLS TE](../analysis/mpls-te-tunnels.md) para a referência das
chaves YAML e as regras de posicionamento CSPF.

## A CLI `topo`

O SDK instala um comando `topo`:

```bash
# Graphs
topo graphs --list
topo graphs --latest
topo graphs --list --protocol ospf --watcher production-watcher

# Collect & upload
topo ingest inventory.yaml --protocol isis
topo ingest inventory.yaml --output lsdb.txt
topo ingest inventory.yaml --upload --url http://localhost:8080

# Paths
topo path --src 1.1.1.1 --dst 2.2.2.2
topo path --src 192.168.1.1 --dst 192.168.2.1 --network
topo path --src 1.1.1.1 --dst 2.2.2.2 --graph-time "2024-01-15T10:30:00Z"

# Upload an existing LSDB file
topo upload --file lsdb.txt --vendor FRR --protocol isis
topo upload --file lsdb.txt --vendor Cisco --protocol ospf --watcher prod-watcher
```

## Tratamento de erros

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

**Relacionado:** [Obtendo a topologia](../ingestion/index.md) ·
[Servidor MCP](mcp-server.md)
