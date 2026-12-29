---
description: Describe a network as YAML nodes and edges, export an uploaded LSDB to YAML, edit links and costs via the REST API and check how the network reacts.
---

# YAML-based Topologies

Topolograph usually builds a graph from an OSPF/IS-IS LSDB — but since **v2.32**
it can also build one from a **YAML definition**. That means you can design an
arbitrary topology from scratch (it doesn't even have to be an IGP domain), keep
it updated over the REST API, and run all the same analysis on it.

!!! abstract "Network Diagram as a Service"
    LSDB ⇄ YAML is interchangeable **both ways**. You can design an IGP domain
    from scratch *or* export an uploaded LSDB to YAML, then add links, change
    costs, and re-check the network's reaction to your edits.

## A basic diagram

A YAML diagram is just `nodes` and `edges`:

```yaml
nodes:
  10.10.10.1:
    label: Router1
  10.10.10.2:
    label: Router2
edges:
  - src: 10.10.10.1
    dst: 10.10.10.2
    cost: 10
```

Upload it via the REST API:

```python
import requests

yaml_diagram = """
nodes:
  10.10.10.1:
    label: Router1
  10.10.10.2:
    label: Router2
edges:
  - src: 10.10.10.1
    dst: 10.10.10.2
    cost: 10
"""

requests.post(
    'http://<topolograph-host>/api/diagram',
    headers={'Authorization': 'Bearer <token>'},
    json={'yaml_diagram_str': yaml_diagram},
)
```

…or with the [Python SDK](../automation/python-sdk.md):

```python
from topolograph import Topolograph

topo = Topolograph(url="topolograph-url", token="your-token")
graph = topo.graphs.upload_diagram(yaml_diagram)
print(f"Diagram uploaded: {graph.graph_time}")
```

## Node attributes & tags

- A **node name is mandatory** and must be in IP-address format. To display
  something friendlier, set a `label`.
- **Tags are optional.** Attach any `key: value` pairs (values can be strings,
  numbers, dicts, or lists) — for example `location`, `ha_role`, or anything
  meaningful to you.

Tags make nodes **queryable**. You can select, say, all primary nodes in DC1:

```python
query_params = {'location': 'dc1', 'ha_role': 'primary'}
r = requests.get(
    f'http://<topolograph-host>/api/diagram/{graph_time}/nodes',
    headers={'Authorization': 'Bearer <token>'},
    params=query_params,
)
print(r.json())
# {'items': [{'type': 'node', 'node_id': '10.10.10.1', 'display_name': 'Router1',
#             'router_id': '10.10.10.1', 'systemid': None, 'hostname': None,
#             'location': 'dc1', 'ha_role': 'primary'}],
#  'pagination': {'page': 1, 'per_page': 50, 'total': 1, 'total_pages': 1}}
```

## Edge attributes

Each edge has at minimum a `src`, `dst` and `cost`. Edges can also carry
[Traffic Engineering attributes](traffic-engineering.md) (bandwidth, TE metric,
admin group), which you can then filter on through the diagram edges API.

## Network reaction on adding a new link

Add a link with `cost` 1 between R3 (10.10.10.3) and R4 (10.10.10.4) and see how the network reacts: traffic increases on the direct R3-R4 link and decreases towards R2 (10.10.10.2) and R5 (10.10.10.5).

In the screenshot the R3-R4 link is already in the diagram at cost 100; its cost is changed to 1 in the **Failure** mode (**Change the cost…**).

![Network reaction on adding the R3-R4 link](../static/ui/six-routers-cost.png)

## Network attributes

Subnets terminated on a node live in a top-level `stub_networks:` section. They
are termination metadata, exactly as when a subnet is parsed from a real LSDB —
no graph node is created for them, so they count towards backup coverage and
network score instead of towards the node count. A subnet advertised by two or
more nodes is treated as backuped.

```yaml
stub_networks:
  192.168.1.0/24:
    - node: 10.10.10.1
      cost: 10
      area: 0
    - node: 10.10.10.2
      cost: 20
      area: 0
```

| key | values / format | meaning |
|---|---|---|
| subnet | CIDR, e.g. `192.168.1.0/24` | the key of each entry; its value is the list of advertising nodes |
| `node` | node name, must exist in `nodes` | node advertising the subnet |
| `cost` | int | cost from that node to the subnet |
| `area` | int | area the subnet is advertised in |
| `metric_type` | int | IS-IS metric style |
| `isnarrow`, `isextended` | bool | IS-IS metric encoding |

Exporting a topology back to YAML keeps this section, so an LSDB → YAML → LSDB
round trip does not lose the subnets.

## MPLS TE tunnels

A diagram can also declare RSVP-TE/SR-TE tunnels in a top-level `lsps:`
section, next to `nodes`/`edges`. Topolograph runs CSPF placement over them
(bandwidth, affinity, SRLG) and lets you query the result, or check whether a
hypothetical new tunnel would fit, without touching the graph.

```yaml
lsps:
  TUN_R1_R3:
    src: 10.10.10.1
    dst: 10.10.10.3
    bandwidth: 2G
```

On a self-hosted server, adding or changing a tunnel needs an
[activation code](../getting-started/activation.md), in a YAML diagram as in any
other graph. Reading, keeping and deleting a stored tunnel does not.

[:octicons-arrow-right-24: MPLS TE Tunnels](mpls-te-tunnels.md)

## Why use it

- **Test a hypothesis before you build** — plan a new link or LSP, model it in
  the YAML diagram, and check how the network re-converges.
- **Serve a network diagram** — build the graph from nodes and edges, including
  metadata such as provider, provider role, or node role. This is a Network
  Diagram as a Service.

---

**Next:** [Traffic Engineering attributes →](traffic-engineering.md)
