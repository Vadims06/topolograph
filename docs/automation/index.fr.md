---
description: "Façons d'automatiser Topolograph : SDK Python et CLI topo, serveur MCP pour agents LLM, agent IA en langage naturel et API REST."
---

# Automatisation et API

Tout ce que vous pouvez faire dans l'interface de Topolograph, vous pouvez le
faire par programmation. Choisissez l'interface qui correspond à votre flux de
travail :

<div class="grid cards" markdown>

-   :material-language-python:{ .lg .middle } __SDK Python__

    ---

    Un client Python de l'API REST, un collecteur LSDB par SSH (Nornir) et la
    CLI `topo`.

    [:octicons-arrow-right-24: SDK Python](python-sdk.md)

-   :material-server-network:{ .lg .middle } __Serveur MCP__

    ---

    Exposez l'API Topolograph aux agents LLM via le Model Context Protocol.

    [:octicons-arrow-right-24: Serveur MCP](mcp-server.md)

-   :material-robot-happy-outline:{ .lg .middle } __Agent IA__

    ---

    Un assistant en langage naturel qui répond aux questions sur votre réseau
    en direct.

    [:octicons-arrow-right-24: Agent IA](ai-agent.md)

</div>

## L'API REST sous-jacente

Tous ces outils reposent sur l'API REST de Topolograph. Le schéma complet et
interactif se trouve sur **`/api/ui/`** de votre instance (pour le service
hébergé, [topolograph.com/api/ui](https://topolograph.com/api/ui/)).

### Jeton d'API

Ouvrez **Paramètres**, onglet **Jetons d'API**, et appuyez sur **Créer un
jeton**. La valeur est affichée une seule fois. Envoyez-la avec chaque requête :

```python
headers = {'Authorization': 'Bearer <token>'}
```

La connexion à l'API avec un e-mail et un mot de passe est obsolète et sera
supprimée dans la prochaine version.

### Importer un graphe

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

`igp_protocol` vaut `ospf` ou `isis`. La réponse contient :

* un diff avec le graphe importé précédemment
* le nombre de nœuds et de réseaux, avec et sans secours
* le résultat des vérifications (par exemple, s'il existe des liens asymétriques)

Ici, un coût a changé sur un lien et un réseau a été remplacé par un autre :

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

### Plus court chemin

`GET /api/graph/{graph_time}/path/{node_a}/{node_b}` renvoie le coût du chemin,
les chemins à coût égal et les liens sans secours (si un tel lien tombe, la
connectivité entre les deux nœuds est perdue). Les nœuds sont désignés par leur
router ID, leur nom d'hôte ou leur System ID IS-IS.

```python
graph = 'https://topolograph.com/api/graph/<graph_time>'
r = requests.get(f'{graph}/path/192.168.100.100/10.1.123.23', headers=headers)
```

Réponse :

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

`paths` contient au plus 100 chemins à coût égal ; `paths_count` est le nombre
total. Il est absent d'un chemin qui traverse un tunnel, où un seul chemin est
calculé.

![Plus court chemin sur le graphe](../static/ui/seven-routers-paths.png)

### Chemin de secours

`POST /api/graph/{graph_time}/analyse/what-if` montre comment le réseau réagit
quand des liens ou des routeurs sont hors service. Avec `from` et `to`, il liste
aussi les chemins entre les deux avant et après le changement. Un lien est
désigné par son `edge_key` ; demandez-le à la liste des arêtes :

```python
r = requests.get(f'{graph}/edges', headers=headers,
                 params={'src_node': '10.1.1.4', 'dst_node': '10.1.1.2', 'include': 'edge_key'})
edge_key = r.json()['items'][0]['edge_key']   # '10.1.1.4|10.1.1.2|ip:10.1.24.4'

r = requests.post(f'{graph}/analyse/what-if', headers=headers,
                  json={'from': '192.168.100.100', 'to': '10.1.123.23', 'failed_edges': [edge_key]})
```

Un lien en panne est hors service dans les deux sens ; les liens parallèles entre
les mêmes routeurs restent actifs. `failed_nodes` met des routeurs hors service,
`changed_costs` définit un nouveau coût sur un sens d'un lien.

Réponse :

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

`result.links` liste les liens qui portent plus de plus courts chemins qu'avant,
les plus modifiés en premier. Ajoutez `?change=decrease` pour ceux qui en portent
moins.

![Chemin de secours sur le graphe](../static/ui/seven-routers-backup.png)

### Plus court chemin entre des réseaux

`GET /api/graph/{graph_time}/path/network` accepte des adresses IP et des réseaux
IP. Exemple : un chemin entre `192.1.113.99` et `192.1.213.0/24`.

```python
r = requests.get(f'{graph}/path/network', headers=headers,
                 params={'src_ip_or_network': '192.1.113.99', 'dst_ip_or_network': '192.1.213.0/24'})
```

Réponse :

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

`matched` est le préfixe annoncé que la route a suivi.

![Plus court chemin entre des réseaux](../static/ui/seven-routers-networks.png)

Pour tout ce qui dépasse un appel ponctuel, le [SDK Python](python-sdk.md)
offre une interface bien plus conviviale sur les mêmes endpoints.

!!! tip "Conçu pour les LLM"
    Le modèle de données de Topolograph correspond naturellement aux questions
    en langage naturel, c'est pourquoi le [serveur MCP](mcp-server.md) et
    l'[agent IA](ai-agent.md) existent : demandez « quel est le chemin entre
    ces deux IP ? » plutôt que de construire un appel API.
