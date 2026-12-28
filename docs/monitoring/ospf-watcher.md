---
description: OSPF Watcher listens to the OSPF control plane over GRE, Pure L2 or BGP-LS and sends adjacency, cost and network changes to Topolograph.
---

# OSPF Watcher

**OSPF Watcher** is a monitoring tool for OSPF topology changes. It passively
listens to the OSPF control plane over a [GRE adjacency](../ingestion/gre.md), a
[Pure L2 adjacency](../ingestion/index.md#pure-l2-macvlan) or
[BGP-LS](../ingestion/bgp-ls.md), and sends every change to Topolograph itself.

Topolograph 3 works with watcher 4.x. For Topolograph 2.x use watcher 3.x
([README](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md)). See
[where watchers work](index.md#where-watchers-work).

!!! tip "Hands-on runbook"
    [OSPF Watcher runbook](https://topolograph.com/docs/rb-ospf): one change at a time on a containerlab lab, checked in Topolograph.

[:simple-github: vadims06/ospfwatcher](https://github.com/Vadims06/ospfwatcher){ .md-button }

## Detected events

- OSPF neighbor adjacency **Up/Down**
- OSPF link **cost changes**
- OSPF networks **appearing/disappearing**
- OSPF **TE attributes** (via opaque LSA or BGP-LS): administrative group,
  maximum link bandwidth, maximum reservable bandwidth, unreserved bandwidth,
  TE default metric, and shared risk link group (SRLG)
- OSPF **node role changes**: a router becoming (or ceasing to be) an **ABR**
  (Area Border Router), **ASBR** (AS Boundary Router), or entering/leaving
  **max-metric** ([RFC 6987](https://datatracker.ietf.org/doc/html/rfc6987) stub router: all transit links advertised at the
  maximum metric to steer transit traffic away; the OSPF analog of the IS-IS
  overload bit)

![Events on the graph and on the timeline](../static/ui/events-timeline.png)

![A link cost change highlighted on the graph](../static/ui/cost-change-on-graph.png)

![Events grouped by router on the timeline](../static/ui/events-by-router.png)

## Connecting it

Add the watcher on **Monitoring** ([installing a watcher](index.md#deployment-sizes))
and choose the connection mode:

- [**GRE**](../ingestion/gre.md): an OSPF adjacency over a GRE tunnel.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): an OSPF
  adjacency on a segment of the watcher host.
- [**BGP-LS**](../ingestion/bgp-ls.md): the router exports its OSPF database to
  the watcher.

## Quick lab (containerlab) { #quick-lab-containerlab }

A lab of FRR routers under `containerlab/ospf01` in the
[watcher repository](https://github.com/Vadims06/ospfwatcher) lets you watch OSPF
changes with no real hardware. The
[OSPF Watcher runbook](https://topolograph.com/docs/rb-ospf) walks through it,
including how to add its watcher on **Monitoring**.

## Event log format { #event-log-format }

Watcher 3.x, and watcher 4.x installed as the Docker compose bundle, also write
each event to a local log as a comma-separated line. The one-command watcher
writes no local log. A host (adjacency) event:

```text
2023-01-01T00:00:00Z,demo-watcher,host,10.10.10.4,down,10.10.10.5,01Jan2023_00h00m00s_7_hosts,0,1234,192.168.145.5
```

> `10.10.10.5` detected that host `10.10.10.4`, on the interface with
> `192.168.145.5`, in area `0` / AS `1234`, went **down** at the timestamp.

A metric-change event:

```text
2023-01-01T00:00:00Z,demo-watcher,network,192.168.13.0/24,changed,old_cost:10,new_cost:12,10.10.10.1,01Jan2023_00h00m00s_7_hosts,0.0.0.0,1234,internal,0
```

> `10.10.10.1` detected that the metric of internal stub network
> `192.168.13.0/24` changed from `10` to `12`.

A node-flag change event:

```text
2023-01-01T00:00:00Z,demo-watcher,node,10.1.1.3,changed,attr:abr,old:0,new:1,10.1.1.3,01Jan2023_00h00m00s_7_hosts,0,1234
```

> `10.1.1.3` advertised itself as an **ABR** (`abr` `0` → `1`). One event is
> emitted per changed flag (`abr`, `asbr`, `maxmetric` for OSPF; `overload`,
> `attached` for IS-IS). Entering max-metric also emits a `metric` event per
> link, since every transit link cost jumps to its maximum.

These lines are what you [export](index.md#exporting-events) to
[ELK](elk-kibana.md), [Zabbix](zabbix.md) and [Webhooks](webhooks.md).

## Listen-only mode (announcement filter) { #listen-only-mode-xdp }

In GRE and Pure L2 mode the Watcher runs a real FRR instance, so it must never
inject prefixes into your OSPF domain. An eBPF filter on the watcher's interface
lets out only the watcher's own minimal Router LSA: an LS Update that announces
more, for example a redistributed `8.8.8.8/32` as LSA 5 or an extra stub network
in LSA 1, is dropped before it leaves. Hello, Database Description, LS Request
and LS Ack pass unchanged.

The filter is always on in Pure L2 mode. In GRE mode it is on by default, under
**Advanced** when you add the watcher. On start the watcher prints one of:

```text
Announcement filter is attached to <interface>: only the watcher's own minimal Router LSA can leave
Announcement filter is off for this watcher
```

BGP-LS mode has no FRR and no filter.

## Troubleshooting

The watcher prints what it waits for.

- `FRR does not have any neighbors, please set up the GRE tunnel or the L2 segment and build OSPF adjacency first.`
  Check the tunnel or segment and `show ip ospf neighbor` on the router. In GRE
  mode, check that the host firewall allows GRE (IP protocol 47).
- `FRR does not report an OSPF area yet, please enable OSPF on the GRE or L2 interface.`
  Enable OSPF on the router's side of the tunnel or segment.
- BGP-LS: no `BGP-LS session with <router> established` line. See
  [verifying the session](../ingestion/bgp-ls.md#3-verify-the-bgp-ls-session).

---

**Related:** [IS-IS Watcher](isis-watcher.md) ·
[ELK / Kibana](elk-kibana.md) · [Zabbix](zabbix.md) · [Webhooks](webhooks.md)
