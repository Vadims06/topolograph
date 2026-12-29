---
description: "The four ways to feed an OSPF or IS-IS link-state database into Topolograph: a text file, or a watcher over GRE, Pure L2 (macvlan) or BGP-LS, with a comparison."
---

# Getting Topology In

Everything Topolograph does starts with your link-state database. There are four
ways to get it in — pick the one that matches how hands-on you want to be.

```mermaid
flowchart LR
    subgraph Network
      R[Router<br/>OSPF / IS-IS]
    end
    R -->|copy/paste<br/>show ... database| F[Text file]
    R -->|OSPF/IS-IS adjacency<br/>over GRE| W1[Watcher]
    R -->|OSPF/IS-IS adjacency<br/>in the L2 segment| W3[Watcher]
    R -->|BGP-LS session| W2[Watcher]
    F --> T[Topolograph]
    W1 --> T
    W3 --> T
    W2 --> T
```

## Choosing a method

<div class="grid cards" markdown>

-   :material-file-document-outline:{ .lg .middle } __Text file upload__

    ---

    Copy the `show ... database` output from **one** router and upload it.
    Nothing to deploy; nothing touches the network.

    **Best for:** audits, one-off analysis, offline what-if planning.

    [:octicons-arrow-right-24: Text file upload](text-file.md)

-   :material-tunnel:{ .lg .middle } __GRE session__

    ---

    A Watcher forms an OSPF/IS-IS adjacency over a **GRE tunnel** and forwards
    live link-state changes. Works with any router that can build a GRE tunnel.

    **Best for:** continuous monitoring of an existing network.

    [:octicons-arrow-right-24: GRE session](gre.md)

-   :material-ethernet:{ .lg .middle } __Pure L2 (macvlan) session__

    ---

    A Watcher joins an existing host interface with a second MAC address and forms
    an OSPF/IS-IS adjacency on that segment. **No tunnel.**

    [:octicons-arrow-right-24: Pure L2 (macvlan)](#pure-l2-macvlan)

-   :material-transit-connection-variant:{ .lg .middle } __BGP-LS session__

    ---

    The router exports its OSPF/IS-IS topology over **BGP-LS** to the Watcher.
    **No tunnel, no IGP adjacency.**

    **Best for:** routers that already support BGP-LS.

    [:octicons-arrow-right-24: BGP-LS session](bgp-ls.md)

</div>

## At a glance

| | Text file | GRE session | Pure L2 session | BGP-LS session |
| --- | --- | --- | --- | --- |
| Live updates | ❌ snapshot only | ✅ | ✅ | ✅ |
| Deploy a Watcher | ❌ | ✅ | ✅ | ✅ |
| Tunnel required | — | ✅ GRE | ❌ | ❌ |
| Router config | none | GRE tunnel + OSPF/IS-IS | point-to-point OSPF/IS-IS on the interface | BGP-LS export |
| Carries TE attributes | ✅ (opaque LSA) | ✅ | ✅ | ✅ |
| Good for monitoring/alerting | ❌ | ✅ | ✅ | ✅ |

!!! tip "Programmatic upload"
    All methods put a topology snapshot into the same place. You can also
    push LSDB text through the [REST API and Python SDK](../automation/python-sdk.md) —
    including collecting it from devices over SSH automatically.

## Pure L2 (macvlan) { #pure-l2-macvlan }

- **Watcher host:** an interface in the router's L2 segment, for example `ens192`
  or the VLAN interface `ens192.100`, and the `macvlan` kernel module. One
  watcher per parent interface.
- **Switch or hypervisor:** the port must accept the watcher's second MAC address
  (on VMware: promiscuous mode or forged transmits).
- **Router:** point-to-point network type on the interface in that segment
  ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)):
  `ip ospf network point-to-point` or `isis network point-to-point`, and the same
  MTU as the watcher side.

Add a watcher on **Monitoring**, choose **Pure L2 (macvlan)**, and use the router
example the page shows. The announcement filter is always on in this mode.

## What about monitoring?

GRE, Pure L2 and BGP-LS sessions are run by the **OSPF Watcher** and **IS-IS
Watcher**. A Watcher feeds the graph and records every change as an event you can
search and get alerts on, see [Real-Time Monitoring](../monitoring/index.md).
