---
description: IS-IS Watcher listens to the IS-IS control plane over GRE, Pure L2 or BGP-LS and sends adjacency, cost, network and TE changes to Topolograph.
---

# IS-IS Watcher

**IS-IS Watcher** is the IS-IS counterpart of the [OSPF Watcher](ospf-watcher.md).
It passively listens to the IS-IS control plane over a
[GRE adjacency](../ingestion/gre.md), a
[Pure L2 adjacency](../ingestion/index.md#pure-l2-macvlan) or
[BGP-LS](../ingestion/bgp-ls.md), and sends every change to Topolograph itself.

Topolograph 3 works with watcher 4.x. For Topolograph 2.x use watcher 3.x
([README](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)). See
[where watchers work](index.md#where-watchers-work).

!!! tip "Hands-on runbook"
    [IS-IS Watcher runbook](https://topolograph.com/docs/rb-isis): one change at a time on a containerlab lab, checked in Topolograph.

[:simple-github: vadims06/isiswatcher](https://github.com/Vadims06/isiswatcher){ .md-button }

## Detected events

- IS-IS neighbor adjacency **Up/Down**
- IS-IS link **cost changes**
- IS-IS networks **appearing/disappearing**
- IS-IS **TE attributes**: administrative group, maximum link bandwidth, maximum
  reservable bandwidth, unreserved bandwidth, TE default metric, and shared risk
  link group (SRLG)
- IS-IS **node flags**: **overload (OL)** and **attached (ATT)** transitions

Everything is grouped by **IS-IS level (L1/L2)** on the timeline:

![The Monitoring page with watcher events](../static/ui/monitoring-histogram.png)

!!! example "What the levels look like"
    A typical capture might show: a metric change on a link appearing as
    **duplicated logs for both L1 and L2**; a router going **down for L2 only**
    after `isis circuit-type level-1` is applied; a later metric change seen
    **only in L1**; and a new stub network appearing **in L2**.

## Connecting it

Add the watcher on **Monitoring** ([installing a watcher](index.md#deployment-sizes))
and choose the connection mode:

- [**GRE**](../ingestion/gre.md): an IS-IS adjacency over a GRE tunnel.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): an IS-IS
  adjacency on a segment of the watcher host. Set `isis network point-to-point`
  on the router ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)): on a
  broadcast segment one side becomes DIS, and priority 0 does not prevent that.
- [**BGP-LS**](../ingestion/bgp-ls.md): the router exports its IS-IS database to
  the watcher.

In GRE and Pure L2 mode an announcement filter lets out only the watcher's own
minimal LSP. It is always on in Pure L2 mode and on by default in GRE mode.

!!! warning "One adjacency per flooding scope"
    IS-IS floods Level 1 inside an area and Level 2 across the backbone. In GRE
    or Pure L2 mode a watcher sees only what is flooded on its adjacency, so add
    a watcher for each L1 area you want to monitor. In BGP-LS mode it sees what
    the router exports.

## TLV and metric support

IS-IS Watcher parses both old-style (narrow) and new-style (wide) metrics and
supports IPv6 reachability. The TLVs it understands — and the per-vendor support
matrix — are summarized on the
[Supported Vendors](../reference/supported-vendors.md#is-is-tlv-support) page.

Key TLVs: IS Reachability (2), Extended IS Reachability (22), IPv4 Internal/
Extended Reachability (128/135), and IPv6 Reachability (236).

## Quick lab (containerlab)

A lab under `containerlab/isis01` in the
[watcher repository](https://github.com/Vadims06/isiswatcher) lets you try IS-IS
monitoring end to end. The
[IS-IS Watcher runbook](https://topolograph.com/docs/rb-isis) walks through it,
including how to add its watcher on **Monitoring**.

## Event log format

Watcher 3.x, and watcher 4.x installed as the Docker compose bundle, also write
a local event log with the same comma-separated records as the OSPF Watcher, plus
the IS-IS **level**. See the
[OSPF Watcher log format](ospf-watcher.md#event-log-format) for examples, and
[exporting events](index.md#exporting-events). The one-command watcher writes no
local log.

---

**Related:** [OSPF Watcher](ospf-watcher.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md) ·
[ELK / Kibana](elk-kibana.md)
