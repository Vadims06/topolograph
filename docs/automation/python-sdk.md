---
description: "Topolograph Python SDK: install from PyPI, upload and query graphs, compute paths and failure reactions, read events, collect LSDBs over SSH, use the topo CLI."
---

# Python SDK

The **Topolograph Python SDK** is a REST API client for Topolograph, written in
Python — plus a built-in **SSH collector** that gathers LSDBs from your devices,
and a `topo` **CLI** built on top of it.

[:simple-pypi: topolograph-sdk on PyPI](https://pypi.org/project/topolograph-sdk/){ .md-button }
[:simple-github: vadims06/topolograph-sdk](https://github.com/Vadims06/topolograph-sdk){ .md-button }

## Install

```bash
pip install topolograph-sdk
```

!!! info "Versions"
    The samples are for SDK 1.1 and Topolograph 3, self-hosted or
    topolograph.com.

## Connect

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

!!! info "Authentication (in priority order)"
    1. **Token** parameter: `Topolograph(url=..., token=...)`
    2. **Environment**: `export TOPOLOGRAPH_TOKEN=...`

    Create the token in the UI: **Settings**, tab **API tokens**,
    **Create token**. `username` and `password` still work, but are deprecated.

## Collect topology over SSH

The SDK can log in to your devices, run the right per-vendor LSDB commands, and
hand you the raw output — ready to upload. The exact commands per vendor are
listed on the [Supported Vendors](../reference/supported-vendors.md) page.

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

### Inventory format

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

Required per host: `hostname`, `username`, `password`, `vendor`, and `protocol`
(`ospf` / `isis`). `port` is optional (defaults to 22). For OSPF, `vendor` is any
vendor marked SDK SSH driver on [Supported Vendors](../reference/supported-vendors.md),
in lower case (`cisco_nxos`, `allied_telesis`, `paloalto`). For IS-IS: `cisco`,
`juniper`, `frr`, `nokia`, `huawei`. A starter file,
`inventory.yaml.example`, ships with the project.

## Work with graphs

```python
graphs = topo.graphs.list(protocol="ospf")
graph = topo.graphs.get_by_time("2024-01-15T10:30:00Z")

for node in graph.nodes.all():
    print(node['display_name'], node['node_id'])

graph.networks.find_by_ip("10.10.10.1")
graph.networks.find_by_node("1.1.1.1")
graph.networks.find_by_network("10.10.10.0/24")
```

## Compute paths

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

## Network reaction on a failure

Test case: power off nodes `10.1.1.2` and `10.1.1.4` on a 7-router topology.

![Test topology of 7 routers](../static/ui/seven-routers-two-failed.png)

What the test answers:

* Will a link become over-utilised?
* Will network reachability break, and will some nodes be isolated?

**REST API:**

```python
import requests
from pprint import pprint as pp
r = requests.post('http://<topolograph-host>/api/graph/<graph_time>/analyse/what-if',
                  headers={'Authorization': 'Bearer <token>'},
                  json={"failed_nodes": ["10.1.1.2", "10.1.1.4"]})
pp(r.json())
```

Reply:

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

`result.links` lists the links that get more shortest paths than before. Here
none does, and two get fewer: add `?change=decrease` to list them.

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

## Read events

Events exist for watcher graphs. On a self-hosted server, collecting them needs an
[activation code](../getting-started/activation.md).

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

See [Events, Summary & Status](../monitoring/events-timeline.md).

## Filter links by TE attributes

```python
graph.edges_list(temetric__gte=100)
graph.edges_list(unreserved_bw_0__lt=1e9)
graph.edges_list(src_node="1.1.1.1", dst_node="2.2.2.2", max_link_bw__gt=1e10)
```

See [Traffic Engineering](../analysis/traffic-engineering.md) for the attribute
list and operators.

## MPLS TE tunnels

Read the CSPF placement result of the tunnels declared on a graph:

```python
graph.lsps_list()                                    # every tunnel path
graph.lsps_list(status="unplaced")                   # only what failed to place
graph.lsps_list(via_node="10.10.10.2")               # paths crossing a node
graph.lsps_list(via_edge="10.10.10.1,10.10.10.2")    # paths crossing a link
graph.lsps_list(include_path=True)                   # add the expanded node path

graph.lsp("TUN_R1_R3")                               # one tunnel, path always included
```

Each path carries `placed`, `cost`, and — when it failed — `reason`,
`reason_code` and `binding_constraints`. `reason_code` separates the two
failures that need opposite fixes: `disconnected` means no path exists even
with every constraint lifted (repair the topology), while
`constraints_unsatisfiable` means a path exists but the request is too strict
— relax the constraints named in `binding_constraints` (`bandwidth`,
`affinity`, `srlg`). Several entries mean they only block in combination.

Use `via_edge_key` instead of `via_edge` to pin an exact parallel/ECMP link;
get the key from `graph.edges_list(include=["edge_key"])`.

Managing tunnels. On a self-hosted server, adding or changing a tunnel needs an
[activation code](../getting-started/activation.md), in every graph, YAML
diagrams too; reading and deleting a stored tunnel does not:

```python
graph.add_lsp({"name": "TUN_R1_R3", "src": "10.10.10.1", "dst": "10.10.10.3",
               "bandwidth": "2G"})
graph.update_lsp("TUN_R1_R3", bandwidth="5G")
graph.delete_lsp("TUN_R1_R3")
graph.delete_lsps()                                  # all tunnels on the graph
```

Check whether a path satisfying the constraints exists, without creating a
tunnel — the check accounts for bandwidth already held by placed tunnels:

```python
graph.cspf_path("10.10.10.1", "10.10.10.7",
                bandwidth="5G",
                metric_type="te",
                admin_exclude_any=["red"],
                srlg_exclude=[1001],
                setup_priority=0)
# {'cost': 42, 'paths': [...], 'reason': '', ...}
```

A plain shortest path ignores tunnels, as real IP forwarding does without
autoroute. Pass `with_lsps=True` to route over `autoroute` tunnels:

```python
graph.paths.shortest("10.10.10.1", "10.10.10.4", with_lsps=True)
```

How much TE bandwidth a link has left once every placed tunnel is accounted for:

```python
graph.edges_list(include=["lsp_left_bw"])
```

See [MPLS TE Tunnels](../analysis/mpls-te-tunnels.md) for the YAML key
reference and the CSPF placement rules.

## The `topo` CLI

The SDK installs a `topo` command:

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

## Error handling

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

**Related:** [Getting topology in](../ingestion/index.md) ·
[MCP Server](mcp-server.md)
