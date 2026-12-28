---
description: "What Topolograph is: a visualizer for OSPF and IS-IS, self-hosted or on topolograph.com, that rebuilds the whole topology from one router's link-state database."
---

# What is Topolograph?

**Topolograph** is a web-based tool for visualizing and analyzing **OSPF** and
**IS-IS** network topologies - self-hosted or on topolograph.com. To analyze a
topology it needs no access to your devices.

Because OSPF and IS-IS are *link-state* protocols, every router in an area holds
an identical copy of the area's Link-State Database (LSDB). That means
Topolograph can reconstruct the **entire** topology from the LSDB of a *single*
device. Feed it that database — as a text file, or as a live feed — and it
builds an interactive graph of your network exactly as the protocol sees it.

![Topolograph in the network engineer's workflow](../assets/functional-topolograph-role.png)

## Why use it

A running IGP knows everything about your topology, but that knowledge is hard to
*see* and impossible to *experiment* with on the live network. Topolograph turns
the LSDB into something you can explore and test:

- **Visualize** the OSPF/IS-IS topology as an interactive graph.
- **Build shortest paths** between any two nodes — and discover the **backup
  paths** (including secondary backups) the network would use.
- **Simulate failures** - shut a link or a router and watch how traffic
  re-routes, before the changes reach the real network.
- **Plan link costs** — change IGP metrics on the fly and see the effect on
  path selection.
- **Find weak spots** — identify the most loaded nodes and links, single points
  of failure, and networks that have no backup path.
- **Compare snapshots** — take a topology snapshot, make a change (e.g. a
  route-map redistribution), upload the new state, and see exactly what changed.
- **Detect asymmetric routing** between any pair of endpoints.
- **Monitor in real time**: stream live changes from the network with
  [watchers](../monitoring/index.md#where-watchers-work) and alert on them.

All of this happens on **your** snapshot of the topology, so experiments never
affect the production network.

## How a topology gets in

Topolograph accepts the same link-state data four different ways. See
[Getting Topology In](../ingestion/index.md) for the full picture:

| Method | How it works | Best for |
| --- | --- | --- |
| [Text file](../ingestion/text-file.md) | Paste/upload `show ... database` output from one router | Audits, one-off analysis, offline planning |
| [GRE session](../ingestion/gre.md) | A Watcher forms an adjacency over GRE and forwards live LSAs/LSPs | Continuous monitoring of an existing network |
| [Pure L2 session](../ingestion/index.md#pure-l2-macvlan) | A Watcher forms an adjacency on a segment of its host | A watcher host next to a router, no tunnel |
| [BGP-LS session](../ingestion/bgp-ls.md) | The router exports its link-state database to a Watcher | Routers with BGP-LS, no tunnel |

You can also push topology programmatically through the
[REST API and Python SDK](../automation/python-sdk.md).

## The Topolograph suite

Topolograph is the centerpiece of a small family of components that share the
same data model:

```mermaid
flowchart LR
    R[Routers<br/>OSPF / IS-IS] -->|text file| T
    R -->|GRE / Pure L2 / BGP-LS| OW[OSPF / IS-IS Watcher]
    OW -->|live events| T[Topolograph]
    T -->|alerts| N[Webhook / Slack /<br/>Telegram / email]
    OW -.->|own export| ELK[ELK / Zabbix]
    SDK[Python SDK / CLI] -->|REST API| T
    MCP[MCP Server] --> T
    AI[AI Agent] --> MCP
```

| Component | Role |
| --- | --- |
| **Topolograph** | The web application — visualization, path analysis, failure simulation, comparison, real-time dashboard. |
| **OSPF Watcher** | Agent that monitors live OSPF changes (GRE, Pure L2 or BGP-LS) and sends events to Topolograph. |
| **IS-IS Watcher** | The same idea for IS-IS, including L1/L2 levels and IPv6. |
| **Python SDK** | Object-oriented REST client, SSH-based LSDB collector (Nornir), and the `topo` CLI. |
| **MCP Server** | Exposes the Topolograph API to LLM agents via the Model Context Protocol. |
| **AI Agent** | A natural-language network assistant that answers questions about your network (not only your IGP). |

## What Topolograph is *not*

- It is **not** a routing daemon - it never injects routes and takes no part in
  forwarding traffic (the data plane). Watchers are *passive* listeners.
- It is **not** a NMS replacement - it focuses specifically on link-state IGP
  topology and its analysis.
- It does **not** require credentials to your devices to *analyze* a topology -
  a text file is enough. (Credentials are only needed if you let the SDK
  collect LSDBs over SSH for you.)

---

**Next:** [Quick Start with Docker →](quickstart-docker.md)
