---
description: Build an OSPF and IS-IS topology from one router's LSDB, trace shortest and backup paths, simulate failures, plan link costs and watch changes live.
title: Topolograph — OSPF & IS-IS topology visualization and analysis
hide:
  - navigation
  - toc
---

<div class="tg-hero" markdown>
<div class="tg-hero__copy" markdown>

<h1 class="tg-hero__title">See your OSPF & IS-IS network the way the protocol does</h1>

<p class="tg-hero__tagline">
Topolograph builds your OSPF/IS-IS topology from a single device's Link-State
Database — then lets you trace shortest and backup paths, simulate link and node
failures, plan link costs, and watch your IGP change in real time. Self-hosted or
on topolograph.com; a text file is enough to start, with no access to your devices.
</p>

<div class="tg-hero__buttons" markdown>
[Get started :material-rocket-launch:](getting-started/quickstart-docker.md){ .md-button .tg-cta }
[What is Topolograph? :material-help-circle-outline:](getting-started/what-is-topolograph.md){ .md-button }
[View on GitHub :fontawesome-brands-github:](https://github.com/Vadims06/topolograph){ .md-button }
</div>

</div>
<div class="tg-hero__media" markdown>
![Topolograph — upload an LSDB and build shortest paths](static/ui/paths.png)
</div>
</div>

<div class="tg-vendors" markdown>
<span>Cisco</span> <span>Cisco NX-OS</span> <span>Juniper</span> <span>Nokia</span>
<span>Huawei</span> <span>FRRouting</span> <span>Arista</span> <span>MikroTik</span>
<span>Palo Alto</span> <span>Fortinet</span> <span>Extreme</span> <span>Bird</span>
<span>Ruckus</span> <span>Allied Telesis</span> <span>Ericsson</span> <span>Ubiquiti</span>
<span>IP Infusion OcNOS</span> <span>ZTE</span> <span>Quagga</span>
</div>

---

## What you can do

<div class="grid cards" markdown>

-   :material-graph-outline:{ .lg .middle } __Visualize the topology__

    ---

    Upload an LSDB text file or stream it live, and get an interactive OSPF/IS-IS
    graph that reflects exactly what the routers see.

    [:octicons-arrow-right-24: Getting topology in](ingestion/index.md)

-   :material-vector-polyline:{ .lg .middle } __Build primary & backup paths__

    ---

    Compute shortest paths between any two nodes, then reveal primary and
    secondary backup paths and ECMP behavior.

    [:octicons-arrow-right-24: Analysis & visualization](analysis/visualizing.md)

-   :material-flash-alert:{ .lg .middle } __Simulate failures__

    ---

    Shut a link or a router and instantly see how traffic re-routes - before the
    changes are applied to the real network.

    [:octicons-arrow-right-24: Failure simulation](analysis/visualizing.md#simulating-failures)

-   :material-radar:{ .lg .middle } __Monitor in real time__

    ---

    Run OSPF Watcher or IS-IS Watcher to capture every adjacency, cost and
    network change, and get alerts by webhook, Slack, Telegram or email.

    [:octicons-arrow-right-24: Real-time monitoring](monitoring/index.md)

-   :material-fire:{ .lg .middle } __Find weak spots__

    ---

    The Network heatmap shows, per router, which networks have no backup. Separate
    reports list the most loaded links and single points of failure.

    [:octicons-arrow-right-24: Network heatmap](analysis/visualizing.md#network-heatmap)

-   :material-robot-happy-outline:{ .lg .middle } __Automate & ask in plain English__

    ---

    Drive everything through the Python SDK and CLI, the REST API, an MCP server,
    or a natural-language AI agent.

    [:octicons-arrow-right-24: Automation & APIs](automation/index.md)

</div>

## Four ways to feed your topology in

<div class="grid cards" markdown>

-   __:material-file-document-outline: Text file__

    Run the LSDB show commands on one router and save the output to a file.
    Great for ad-hoc analysis, audits, and offline what-if planning.

    [:octicons-arrow-right-24: Text file upload](ingestion/text-file.md)

-   __:material-tunnel: GRE session__

    A Watcher forms an adjacency with a router over GRE and forwards live
    link-state changes into Topolograph.

    [:octicons-arrow-right-24: GRE session](ingestion/gre.md)

-   __:material-ethernet: Pure L2 session__

    A Watcher joins a router's L2 segment with a second MAC address on a host
    interface. No tunnel.

    [:octicons-arrow-right-24: Pure L2 (macvlan)](ingestion/index.md#pure-l2-macvlan)

-   __:material-transit-connection-variant: BGP-LS session__

    The router exports its OSPF or IS-IS link-state database to a Watcher over
    BGP-LS. No tunnel.

    [:octicons-arrow-right-24: BGP-LS session](ingestion/bgp-ls.md)

</div>

## The Topolograph suite

| Component | What it is | Docs |
| --- | --- | --- |
| **Topolograph** | The web app: visualize, analyze, simulate, compare | [Analysis & Visualization](analysis/index.md) |
| **OSPF Watcher** | Live OSPF change monitoring (GRE, Pure L2 or BGP-LS) | [OSPF Watcher](monitoring/ospf-watcher.md) |
| **IS-IS Watcher** | Live IS-IS change monitoring (GRE, Pure L2 or BGP-LS) | [IS-IS Watcher](monitoring/isis-watcher.md) |
| **BMP Watcher** | Live BGP sessions, routes and VPN context (BMP) | [BMP Watcher](monitoring/bmp-watcher.md) |
| **Python SDK** | Object-oriented API client + SSH collector + `topo` CLI | [Python SDK](automation/python-sdk.md) |
| **MCP Server** | Model Context Protocol for LLM agents | [MCP Server](automation/mcp-server.md) |
| **AI Agent** | Natural-language network assistant | [AI Agent](automation/ai-agent.md) |

---

<p style="text-align:center; margin-top:2rem;">
Ready to try it? <a href="getting-started/quickstart-docker.md"><strong>Spin up a local instance with Docker in a few minutes →</strong></a>
</p>
