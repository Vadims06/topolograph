---
description: "Real-time monitoring with the OSPF, IS-IS and BMP Watchers: detected events, GRE, Pure L2 and BGP-LS connection modes, installation, watcher status and alerts."
---

# Real-Time Monitoring

A text-file snapshot tells you what the network looks like *now*. The **Watchers**
tell you what it's *doing* — every adjacency that flaps, every cost that changes,
every prefix that comes and goes — and turn each into a searchable, alertable
event.

There are three Watchers, one per protocol, built on the same architecture:

<div class="grid cards" markdown>

-   :material-router-network:{ .lg .middle } __OSPF Watcher__

    ---

    Monitors live OSPF topology changes via GRE, Pure L2 or BGP-LS.

    [:octicons-arrow-right-24: OSPF Watcher](ospf-watcher.md)

-   :material-router-network:{ .lg .middle } __IS-IS Watcher__

    ---

    The same for IS-IS — including L1/L2 levels and IPv6.

    [:octicons-arrow-right-24: IS-IS Watcher](isis-watcher.md)

-   :material-transit-connection-variant:{ .lg .middle } __BMP Watcher__

    ---

    BGP sessions, routes, VPN and EVPN context over a passive BMP station.

    [:octicons-arrow-right-24: BMP Watcher](bmp-watcher.md)

</div>


## Where watchers work { #where-watchers-work }

Topolograph 3 works with OSPF and IS-IS Watcher 4.x; Topolograph 2.x with
watcher 3.x ([OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
[IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

- Watchers work on topolograph.com and on a self-hosted server that has been
  [activated](../getting-started/activation.md).
- On a self-hosted server without an activation code, only the
  [BMP Watcher](bmp-watcher.md) in **Topology only** mode works.
- Up to 3 watchers per account on topolograph.com, and per installation on a
  self-hosted server. BMP Watchers in **Topology only** mode are not counted.
- On topolograph.com watcher access lasts 1 year from the first watcher and is
  renewed with a button. At its end watchers stop; 30 days later they are deleted
  with their graphs and events. A self-hosted server does not delete this data.

## What you see in Topolograph

A watcher's events land on the graph and on its timeline, in the Monitoring page and in the Events tab of a graph.

![Events on the graph and on the timeline](../static/ui/events-timeline.png)

![Monitoring: events by category over the period](../static/ui/monitoring-histogram.png)

![Event search: the table filtered by router, event type and period](../static/ui/event-search.png)

![The graph at the moment of an event](../static/ui/graph-at-event.png)

![A link cost change highlighted on the graph](../static/ui/cost-change-on-graph.png)

## What a Watcher does

A Watcher passively listens to the IGP control plane, over a
[GRE adjacency](../ingestion/gre.md), a [Pure L2 adjacency](../ingestion/index.md#pure-l2-macvlan)
or a [BGP-LS session](../ingestion/bgp-ls.md). It sends the topology and every
change to Topolograph itself. Topolograph stores the events, keeps the graph
current and sends your alerts.

```mermaid
flowchart LR
    W[Watcher] -->|snapshot + events| T[Topolograph<br/>timeline + graph]
    T --> A[Alerts<br/>webhook, Slack / Mattermost,<br/>Telegram, email]
    W -.->|local event log,<br/>your own export| E[ELK / Zabbix / WebHook]
```

![Watcher collects changes; Topolograph shows the past, the present and the future](../assets/functional-watcher-role.png)

The Watcher collects every control-plane change. Topolograph keeps them as history: it shows the topology at any past moment, its present state, and the outcome of a failure or a cost change before it happens.

## Detected events

Both Watchers detect the same classes of change:

- **Neighbor adjacency** up / down
- **Link cost** changes (old → new metric)
- **Networks/prefixes** appearing or disappearing
- **TE attributes** added, changed, or removed — admin group,
  max/reservable/unreserved bandwidth, TE metric
  (see [Traffic Engineering](../analysis/traffic-engineering.md))

IS-IS additionally groups everything by **level (L1/L2)**.

## Connection modes

Connection setup lives under [Getting Topology In](../ingestion/index.md):

- [**GRE session**](../ingestion/gre.md): a GRE tunnel and an IGP adjacency.
- [**Pure L2 (macvlan) session**](../ingestion/index.md#pure-l2-macvlan): an IGP
  adjacency on a segment of the watcher host, no tunnel.
- [**BGP-LS session**](../ingestion/bgp-ls.md): no tunnel and no adjacency; the
  watcher gets what the router exports.

## Installing a watcher { #deployment-sizes }

Open **Monitoring**, press **+ Add watcher**, choose the watcher type and the
connection mode, fill in the parameters and pick the install:

| Install | Available on | Watcher host | Local event log |
| --- | --- | --- | :---: |
| **One-command watcher** | topolograph.com | Linux x86_64 with sudo and iproute2; no Docker | ❌ |
| **Docker compose bundle** | topolograph.com and self-hosted | Linux with sudo, Docker, Docker Compose v2, containerlab, git, curl, systemd | ✅ |

Run the command the page shows, then configure the router from the example on the
same page. The command of the one-command watcher holds a code that works once,
within 10 minutes.

## Why the watcher needs root { #root }

The install command starts with `sudo`, because the watcher sets up its own network on the host:

| Mode | What needs root |
| --- | --- |
| GRE, macvlan | a network namespace with the GRE tunnel or macvlan, the announcement filter, the FRR daemons, reading OSPF or IS-IS packets |
| BGP-LS | the state directory, and TCP 179 when the router opens the session |

The watcher and its FRR run as root until they stop. The Docker install also needs root for containerlab, the systemd service and, in GRE mode, the iptables rules.

At a stop the watcher removes the namespace, the tunnel or macvlan and the iptables rules it added. Its token stays on the host for the next start, readable by root only. The BMP Watcher needs no root.

## Watcher status

The **Monitoring** page lists your watchers with type, mode, host, status, last
event and graph.

| Status | Meaning |
| --- | --- |
| **waiting for connection** | added, but the watcher has not contacted Topolograph yet |
| **no data yet** | the watcher is running; no graph has arrived |
| **connected** | the watcher is running and has a graph |
| **not connected** | the watcher stopped answering |

Every watcher has its own token. Watchers of one account appear together on
**Monitoring**.

## When Topolograph is unreachable

A 4.x watcher needs Topolograph to start. If the connection is lost later, it
keeps up to 500 MB of changes and sends them in order when the connection is
back. A restart discards them and sends a new snapshot. A watcher never runs past
the end of the activation; after a renewal it starts again with a new snapshot.

## Alerts

Topolograph sends alerts on watcher events by **Webhook**, **Slack / Mattermost**,
**Telegram** or **Email**: **Settings** → **Alerts** → **Add channel**, then
**Add rule** (adjacency down, default route lost, node in maintenance, low free
bandwidth on a link, or a custom rule).

On a self-hosted server the `alert-sender` service delivers them; see
[Alerts](../reference/deployment.md#alerts) in Deployment.

## Exporting events

Your own export reads the watcher's local event log: watcher 3.x, or watcher 4.x
installed as the Docker compose bundle.

<div class="grid cards" markdown>

-   :simple-elasticsearch:{ .lg .middle } __ELK / Kibana__

    ---

    Index events, search them, and build dashboards.

    [:octicons-arrow-right-24: ELK / Kibana](elk-kibana.md)

-   :material-bell-alert:{ .lg .middle } __Zabbix__

    ---

    Raise alarms on adjacency, cost and network events.

    [:octicons-arrow-right-24: Zabbix](zabbix.md)

-   :material-webhook:{ .lg .middle } __Webhooks & Slack__

    ---

    Get instant notifications in your chat tool.

    [:octicons-arrow-right-24: Webhooks & Slack](webhooks.md)

</div>
