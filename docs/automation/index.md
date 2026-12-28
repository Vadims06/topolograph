---
description: "Ways to automate Topolograph: the Python SDK and topo CLI, the MCP server for LLM agents, the natural-language AI agent and the REST API."
---

# Automation & APIs

Everything you can do in the Topolograph UI, you can do programmatically. Pick
the surface that fits your workflow:

<div class="grid cards" markdown>

-   :material-language-python:{ .lg .middle } __Python SDK__

    ---

    A Python REST API client, an SSH-based LSDB collector (Nornir), and the
    `topo` CLI.

    [:octicons-arrow-right-24: Python SDK](python-sdk.md)

-   :material-server-network:{ .lg .middle } __MCP Server__

    ---

    Expose the Topolograph API to LLM agents over the Model Context Protocol.

    [:octicons-arrow-right-24: MCP Server](mcp-server.md)

-   :material-robot-happy-outline:{ .lg .middle } __AI Agent__

    ---

    A natural-language assistant that answers questions about your live network.

    [:octicons-arrow-right-24: AI Agent](ai-agent.md)

</div>

## The REST API underneath

All of these are built on Topolograph's REST API. The full, interactive schema
lives at **`/api/ui/`** on your instance (for the hosted service,
[topolograph.com/api/ui](https://topolograph.com/api/ui/)).

### API token

Open **Settings**, tab **API tokens**, and press **Create token**. The value is
shown once. Send it with every request:

```python
headers = {'Authorization': 'Bearer <token>'}
```

Signing in to the API with an email and a password is deprecated and is removed
in the next release.

### Upload a graph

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

`igp_protocol` is `ospf` or `isis`. The response holds:

* a diff with the previously uploaded graph
* the number of nodes and networks, with and without backup
* the result of the checks (for example, whether there are asymmetric links)

Here a cost changed on one link and one network was replaced by another:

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

### Shortest path

`GET /api/graph/{graph_time}/path/{node_a}/{node_b}` returns the path cost, the
equal-cost paths and the links without backup (if such a link goes down,
connectivity between the two nodes is lost). Nodes are given by router ID,
hostname or IS-IS System ID.

```python
graph = 'https://topolograph.com/api/graph/<graph_time>'
r = requests.get(f'{graph}/path/192.168.100.100/10.1.123.23', headers=headers)
```

Reply:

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

`paths` holds at most 100 equal-cost paths; `paths_count` is the full number. It
is absent on a path that crosses a tunnel, where only one path is calculated.

![Shortest path on the graph](../static/ui/seven-routers-paths.png)

### Backup path

`POST /api/graph/{graph_time}/analyse/what-if` shows how the network reacts when
links or routers are down. With `from` and `to` it also lists the paths between
the two before and after the change. A link is named by its `edge_key`; ask the
edges list for it:

```python
r = requests.get(f'{graph}/edges', headers=headers,
                 params={'src_node': '10.1.1.4', 'dst_node': '10.1.1.2', 'include': 'edge_key'})
edge_key = r.json()['items'][0]['edge_key']   # '10.1.1.4|10.1.1.2|ip:10.1.24.4'

r = requests.post(f'{graph}/analyse/what-if', headers=headers,
                  json={'from': '192.168.100.100', 'to': '10.1.123.23', 'failed_edges': [edge_key]})
```

A failed link is down in both directions; parallel links between the same
routers stay up. `failed_nodes` takes routers down, `changed_costs` sets a new
cost on one direction of a link.

Reply:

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

`result.links` lists the links that carry more shortest paths than before, most
changed first. Add `?change=decrease` for those that carry fewer.

![Backup path on the graph](../static/ui/seven-routers-backup.png)

### Shortest path between networks

`GET /api/graph/{graph_time}/path/network` accepts IP addresses and IP networks.
Example: a path between `192.1.113.99` and `192.1.213.0/24`.

```python
r = requests.get(f'{graph}/path/network', headers=headers,
                 params={'src_ip_or_network': '192.1.113.99', 'dst_ip_or_network': '192.1.213.0/24'})
```

Reply:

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

`matched` is the advertised prefix the route followed.

![Shortest path between networks](../static/ui/seven-routers-networks.png)

For anything beyond a one-off call, the [Python SDK](python-sdk.md) gives you a
much friendlier interface over the same endpoints.

!!! tip "LLM-friendly by design"
    Topolograph's data model maps cleanly onto natural-language questions, which
    is why the [MCP server](mcp-server.md) and [AI agent](ai-agent.md) exist:
    ask "what's the path between these two IPs?" instead of crafting an API call.
