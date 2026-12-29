---
description: IS-IS Watcher listens to the IS-IS control plane over GRE or BGP-LS and exports adjacency, cost, network and TE changes to ELK, Zabbix, WebHooks, Topolograph.
---

# IS-IS Watcher

**IS-IS Watcher** is the IS-IS counterpart of the [OSPF Watcher](ospf-watcher.md).
It passively listens to the IS-IS control plane — over a
[GRE adjacency](../ingestion/gre.md) or [BGP-LS](../ingestion/bgp-ls.md) — and logs
or exports every change to **ELK**, **Zabbix**, **WebHooks**, and the
**Topolograph** monitoring dashboard. It supports a one-command bundle and containerlab deployments.

For a one-command installation, open **Monitoring → + Add watcher** in Topolograph and run its command on the watcher host. The command downloads the bundle containing the watcher, FRR and the announcement filter, checks its SHA-256 and starts the watcher.

!!! tip "Hands-on runbook"
    [IS-IS Watcher runbook](https://topolograph.com/docs/rb-isis): one change at a time on a containerlab lab, checked in Topolograph.

[:simple-github: vadims06/isiswatcher](https://github.com/Vadims06/isiswatcher){ .md-button }

![IS-IS Watcher + Topolograph architecture](../assets/isiswatcher_architecture.png)

## Detected events

- IS-IS neighbor adjacency **Up/Down**
- IS-IS link **cost changes**
- IS-IS networks **appearing/disappearing**
- IS-IS **TE attributes**: administrative group, maximum link bandwidth, maximum
  reservable bandwidth, unreserved bandwidth, TE default metric, and shared risk
  link group (SRLG)
- IS-IS **node flags**: **overload (OL)** and **attached (ATT)** transitions
  (plus ABR/ASBR derived over BGP-LS)

Everything is grouped by **IS-IS level (L1/L2)** on the timeline:

![The Monitoring page with watcher events](../static/ui/monitoring-histogram.png)

!!! example "What the levels look like"
    A typical capture might show: a metric change on a link appearing as
    **duplicated logs for both L1 and L2**; a router going **down for L2 only**
    after `isis circuit-type level-1` is applied; a later metric change seen
    **only in L1**; and a new stub network appearing **in L2**.

## Connecting it

Connection setup lives under [Getting Topology In](../ingestion/index.md):

- [**GRE mode**](../ingestion/gre.md) - FRR forms an IS-IS adjacency over a GRE tunnel. The optional **TC announcement filter** allows only the watcher's own LSP with the link subnet and one point-to-point neighbor.
- **Macvlan mode** - FRR connects directly through a physical or VLAN parent interface. Configure point-to-point IS-IS on the router too: only one router on the segment is supported. The TC filter is mandatory.
- [**BGP-LS mode**](../ingestion/bgp-ls.md) — the router exports IS-IS topology
  over BGP-LS; GoBGP + the forwarder feed the Watcher.

In v4.2.1, filter v2.1.0 rejects unknown TLVs and reachability/router-capability sub-TLVs. Hello, CSNP and PSNP pass counters help check adjacency traffic. FRR starts only after the filter attaches; a failed attachment stops startup. The watcher still advertises its permitted link subnet. The Python client retains the `Enable XDP? [Y/n]` prompt, which now controls the TC filter. Recreate older Python configurations without a `netns` node before switching the filter, following the [upgrade instructions](https://github.com/Vadims06/isiswatcher/blob/main/releases/RELEASE_NOTES_v4.2.1.md).

![GRE FRR individual instances per area](../assets/gre_frr_instances.png)

!!! warning "One GRE tunnel per area"
    IS-IS, like OSPF, floods per area/level. In GRE mode you need **at least one
    GRE tunnel into each area** you want to monitor — this is a property of
    link-state flooding, not a tool limitation. BGP-LS avoids this by carrying the
    whole domain over a single session.

!!! note "Compatibility"
    IS-IS network changes appear on the graph with
    [topolograph v2.38](https://github.com/Vadims06/topolograph/releases/tag/v2.38)
    or later.

## TLV and metric support

IS-IS Watcher parses both old-style (narrow) and new-style (wide) metrics and
supports IPv6 reachability. The TLVs it understands — and the per-vendor support
matrix — are summarized on the
[Supported Vendors](../reference/supported-vendors.md#is-is-tlv-support) page.

Key TLVs: IS Reachability (2), Extended IS Reachability (22), IPv4 Internal/
Extended Reachability (128/135), and IPv6 Reachability (236).

!!! info "Custom FRR build"
    Running IS-IS over GRE requires an FRR build capable of it; the IS-IS Watcher
    repo provides the necessary build. See the
    [repository](https://github.com/Vadims06/isiswatcher) for details.

## Quick lab (containerlab)

The repo ships a containerlab topology for trying IS-IS monitoring end to end —
see the `containerlab/` directory and the
[deployment sizes](index.md#deployment-sizes) table for how to layer on
Topolograph and ELK.

!!! tip "No device? Test mode"
    As with the OSPF Watcher, `TEST_MODE` replays demo IS-IS events from a static
    file so you can exercise the whole pipeline without hardware.

## Event log format

IS-IS Watcher emits the same comma-separated event records as the OSPF Watcher
(with the IS-IS **level** carried alongside) — so the
[ELK](elk-kibana.md), [Zabbix](zabbix.md) and [Webhook](webhooks.md) integrations
work identically. See the
[OSPF Watcher log format](ospf-watcher.md#event-log-format) for a field-by-field
breakdown.

---

**Related:** [OSPF Watcher](ospf-watcher.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md) ·
[ELK / Kibana](elk-kibana.md)
