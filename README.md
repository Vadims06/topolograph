# Topolograph

*Topolograph · routing analysis for network operations*

## Your network, as its protocols see it

Topolograph is a routing analysis tool for OSPF, OSPFv3, IS-IS and BGP/EVPN networks. It builds a model of the network from what its routing protocols report: the LSDB of one router per area or level is enough, because OSPF and IS-IS flood the same topology to every router in it. BGP sessions and IPv4/IPv6, VPNv4/VPNv6 and EVPN routes arrive over BMP and sit on top of the IGP graph, so a BGP next hop resolves down to the IGP or MPLS path that carries it. On that model Topolograph computes primary and backup paths, finds links and nodes with no backup, searches network elements (prefixes, MAC addresses and more), simulates link or node failures and cost changes before maintenance starts, and compares snapshots to show what changed.

[Interactive demo](https://topolograph.com/graphs?demo=1) · [Self-host with Docker](https://github.com/Vadims06/topolograph-docker) · [Docs](https://docs.topolograph.com)

![Topolograph graph of the 13-router demo network](docs/static/ui/graph-overview.png)

## Get the LSDB

Run the commands for your vendor on one router per area or level, save the output to one text file and upload it.

| Vendor | OSPFv2 | OSPFv3 | IS-IS |
|---|---|---|---|
| Allied Telesis | `show ip ospf database {router\|network\|external}` |  |  |
| Arista | `show ip ospf database detail` | `show ospfv3 database detail` | `show isis database traffic-engineering` |
| Bird | `show ospf state all` |  |  |
| Cisco | `show ip ospf database {router\|network\|external}` |  | `show isis database detail` |
| Cisco NX-OS | `show ip ospf database {router\|network\|external} detail` |  |  |
| Ericsson | `show ospf database {router\|network\|external} detail` |  |  |
| Extreme | `show ospf lsdb detail lstype {router\|network\|as-external}` |  |  |
| Fortinet | `get router info ospf database {router\|network\|external} lsa` | `get router info6 ospf database router`, `network`, `external`, `intra-prefix` | `get router info isis database detail` |
| FRRouting | `show ip ospf database {router\|network\|external}` |  | `show isis database detail` |
| Huawei | `display ospf lsdb {router\|network\|ase}` |  | `display isis lsdb verbose` |
| IP Infusion OcNOS | `show ip ospf database {router\|network\|external}` | `show ipv6 ospf database router`, `network`, `external`, `intra-prefix` | `show isis database verbose` |
| Juniper | `show ospf database {router\|network\|external} extensive \| no-more` |  | `show isis database extensive` |
| MikroTik | `/routing ospf lsa print detail file=lsa.txt` | `/routing/ospf/lsa/print detail without-paging where instance=v3` | `/routing/isis/lsp/print detail without-paging` |
| Nokia | `show router ospf database type {router\|network\|external} detail` |  | `show router isis database detail` |
| Palo Alto | `show routing protocol ospf dumplsdb` |  |  |
| Quagga | `show ip ospf database {router\|network\|external}` |  |  |
| Ruckus | `show ip ospf database link-state router`, `show ip ospf database link-state network`, `show ip ospf database external-link-state` |  |  |
| Ubiquiti | `show ip ospf database {router\|network\|external}` |  |  |
| ZTE |  |  | `show isis database verbose` |

For TE attributes (bandwidth, TE metric, admin groups), append `show ip ospf database opaque-area` (OSPF) or use the detail/verbose IS-IS output. Notes per vendor, TE attributes and supported RFCs: [supported vendors](https://docs.topolograph.com/reference/supported-vendors/). What each vendor's output gives for SR-MPLS and SRv6: [Segment Routing by vendor](https://docs.topolograph.com/analysis/segment-routing/#sr-by-vendor).

## Snapshot and analysis

Upload the file in the UI (Add, LSDB), pick the vendor and the protocol, or send it through the API. The snapshot is analysed offline, without access to the routers.

<img src="docs/static/ui/upload-lsdb.png" alt="Add graph: LSDB upload" width="48%"> <img src="docs/static/ui/upload-file-step.png" alt="LSDB upload: vendor, protocol and file" width="48%">

In the demo network (13 routers, 26 links) the pe15 to pe30 path has cost 41 and four equal-cost paths.

![Four equal-cost paths from pe15 to pe30](docs/static/ui/paths.png)

Switching off the core10 to core30 link on the model recalculates SPF: traffic moves to core11 to core31, the cost goes from 41 to 50, and there are still four paths. The real network is not touched.

![SPF recalculated after the core10 to core30 failure: the path moves to core11 and core31, cost 50](docs/static/ui/path-failure.png)

*Paths mode: Fail on a link of the path recalculates SPF without it. The failed link is red dashed.*

![Consequences of the core10 to core30 failure: changed paths and where the traffic went](docs/static/ui/failure.png)

*Failure mode on the same link: how many paths changed, which pairs moved to a backup and how the load on each link changed.*

## Continuous monitoring

The collector (watcher) receives routing protocol updates and passes on events about topology changes. It joins the network through an IGP adjacency over GRE or Pure L2 (macvlan), or through BGP-LS (OSPF and IS-IS), or through BMP (BGP). Each event arrives in Topolograph with a timestamp, and the timeline replays the state of the network at any moment: the T0 snapshot and any later state can be compared.

| Watcher | Protocols | Modes | Available in |
|---|---|---|---|
| [ospfwatcher](https://github.com/Vadims06/ospfwatcher) | OSPF | GRE adjacency, Pure L2 (macvlan), BGP-LS | Self-hosted*, Online |
| [isiswatcher](https://github.com/Vadims06/isiswatcher) | IS-IS | GRE adjacency, Pure L2 (macvlan), BGP-LS | Self-hosted*, Online |
| [bmpwatcher](https://github.com/Vadims06/bmpwatcher) | BGP, EVPN | BMP, Topology only | Self-hosted, Online |
| [bmpwatcher](https://github.com/Vadims06/bmpwatcher) | BGP, EVPN | BMP, Topology + events | Self-hosted*, Online |

\* With an [activation code](https://docs.topolograph.com/getting-started/activation/).

![Collector events on the graph and on the timeline](docs/static/ui/events.png)

![BGP sessions over the OSPF graph](docs/static/ui/bgp-sessions.png)

*The 13-router demo network with the BGP sessions layer on (Highlight, BGP sessions): dashed green lines are iBGP sessions learned over BMP, the ringed rr1 and rr2 are route reflectors, grey lines are OSPF links.*

A watcher is added in Topolograph (**Monitoring → + Add watcher**): pick the type and the mode, and the wizard issues a watcher token and one install command. The command downloads `install.sh` pinned to a release, checks its SHA-256 and installs.

<img src="docs/static/ui/watcher-mode.png" alt="Watcher wizard: choice of GRE or BGP-LS mode" width="48%"> <img src="docs/static/ui/watcher-install.png" alt="Watcher wizard: one-command install with a token" width="48%">

## Investigation with an AI agent

The engineer asks a question in natural language. Agent 1.0 calls the Topolograph MCP server tools for events and failure calculation and answers with a reference to the data. Agent 2.0 runs incident diagnostics by a runbook agreed in advance, with read-only device commands, started manually or automatically from a ticket. See the [AI agent docs](https://docs.topolograph.com/automation/ai-agent/).

## Questions Topolograph answers

| Question | How it is answered | Available in |
|---|---|---|
| Why did a prefix disappear? | Comparing the graph at different moments shows when the prefix left the network. | Self-hosted, Online |
| Can a link or a device be taken out of service? | Simulating the failure on the graph shows where the traffic goes and which segments are left without a backup, before the work starts. | Self-hosted, Online |
| Where will a new MPLS TE LSP with the required bandwidth go? | CSPF over the TE attributes from the LSDB shows the LSP path for the requested bandwidth and how it behaves when a link fails. | Self-hosted, Online |
| What changed before the incident? | The collector event history and the graph at the time of the incident show what changed and in which order. | Self-hosted*, Online |
| Where is the virtual machine with this MAC address now? | An EVPN MAC lookup shows which VTEP or PE advertises it and which path the traffic takes to it. | Self-hosted, Online (BMP collector) |
| The interface is up, so why is the adjacency not Full? | The protocol shows that there is no adjacency, and Agent 2.0 checks the cause, for example MTU, with read-only commands from an approved runbook. | Agent |

## Quick start

* **Try it:** open the [interactive demo](https://topolograph.com/graphs?demo=1), or paste an LSDB on [topolograph.com](https://topolograph.com).
* **Self-hosted:** run [topolograph-docker](https://github.com/Vadims06/topolograph-docker) in your infrastructure; the routing data stays under your control.
* **Online:** watchers and event history on [topolograph.com](https://topolograph.com): sign in and add a watcher from the UI. Events are kept while the watcher exists. Watcher access lasts 1 year and is renewed with a button; 30 days after it ends the watcher data is deleted.

### Self-hosted and Online

| | Self-hosted (topolograph-docker) | Online (topolograph.com) |
|---|---|---|
| LSDB upload, graph, path calculation, failure scenarios | Yes | Yes |
| API, SDK, MCP server | Yes | Yes |
| BGP and EVPN over BMP: peers, sessions, routes | Yes, in Topology only mode; change events with an activation code | Yes, with change events |
| Watchers (OSPF / IS-IS) | With an activation code, up to 3 watchers; added from the UI | Yes, added from the UI and installed with one command |
| Network event history | With an activation code | Yes, while the watcher exists |

### Signed images

The Docker images of Topolograph from 3.4.0 on, of the OSPF watcher from 4.2.0 on and of the IS-IS watcher from 4.3.0 on are signed with one key:

| | |
|---|---|
| Public key | [topolograph.com/static/topolograph-images.pub](https://topolograph.com/static/topolograph-images.pub) |
| SHA-256 of the key (DER) | `2e3299887681aeab8767ba6b230f4f9dadd3ee3ac45a5b44abde5304ff7f47ff` |

Each image carries its list of components (SBOM) and the assessment of its known vulnerabilities, signed with the same key. How to check: [Topolograph](https://github.com/Vadims06/topolograph-docker#check-the-signature), [OSPF watcher](https://github.com/Vadims06/ospfwatcher#check-the-signature), [IS-IS watcher](https://github.com/Vadims06/isiswatcher#check-the-signature). A vulnerability is reported as [SECURITY.md](SECURITY.md) says.

The images come under the [Topolograph Suite licence](https://topolograph.com/legal), the files of this repository under the [MIT licence](LICENSE).

## Complements your monitoring

Zabbix, Prometheus, Cacti, etc. watch devices and interfaces. Topolograph shows how the network routes traffic and works alongside them.

| Capability | Classic monitoring (SNMP/NMS) | Topolograph |
|---|---|---|
| Interface and device state | The main task | Outside the scope: the data stays in the existing monitoring |
| OSPF / BGP neighbor status | Through SNMP or exporters, device by device | From the protocol, for the whole network at once (collector) |
| Topology from the routing protocol | Needs integration or extra development | From the LSDB or the collector (Self-hosted / Online) |
| SPF and ECMP paths | Needs separate development | Built in (Self-hosted, Online) |
| What-if failures and links with no backup | Usually not available | Built in, on the model (Self-hosted, Online) |
| Routing changes over time | Logs and traps of single devices | Events and the topology at the time of the event (collector) |

## Integrations

* **REST API:** the schema is at [topolograph.com/api/ui](https://topolograph.com/api/ui/); examples are in the [docs](https://docs.topolograph.com/automation/).
* **Python SDK:** [topolograph-sdk](https://github.com/Vadims06/topolograph-sdk) ([docs](https://docs.topolograph.com/automation/python-sdk/)).
* **MCP server:** [topolograph-mcp-server](https://github.com/Vadims06/topolograph-mcp-server) exposes the API to LLM agents ([docs](https://docs.topolograph.com/automation/mcp-server/)).
* **AI agent:** [ospf-isis-ai-agent](https://github.com/Vadims06/ospf-isis-ai-agent) ([docs](https://docs.topolograph.com/automation/ai-agent/)).

```python
from topolograph import Topolograph

topo = Topolograph(url="topolograph-url", token="your-api-token")

with open('cisco_lsdb_output.txt') as f:
    graph = topo.graphs.upload(lsdb_data=f.read(), vendor="Cisco", protocol="ospf")

path = graph.paths.shortest("192.168.100.100", "10.1.123.23")
print(path.cost, path.paths)
```

## Documentation and community

* Documentation: [docs.topolograph.com](https://docs.topolograph.com), including analysis reports (heatmap, asymmetric paths, ECMP backup paths), YAML topologies, BMP/EVPN and contribution guides.
* Telegram: [t.me/topolograph](https://t.me/topolograph)
* Issues: [GitHub issues](https://github.com/Vadims06/topolograph/issues)
* Site: [topolograph.com](https://topolograph.com)
