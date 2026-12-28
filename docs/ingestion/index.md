---
description: "The four ways to feed an OSPF or IS-IS link-state database into Topolograph: a text file, a live GRE or Pure L2 adjacency, or a BGP-LS session, with a comparison."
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
    R -->|BGP-LS update| GB[GoBGP + forwarder] --> W2[Watcher]
    F --> T[Topolograph]
    W1 --> T
    W3 --> T
    W2 --> T
```

## Choosing a method

<div class="grid cards" markdown>

-   :material-file-document-outline:{ .lg .middle } __Text file upload__

    ---

    Copy the `show ... database` output from **one** router and paste it in.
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
    an OSPF/IS-IS adjacency on that segment. **No tunnel.** It is set up from the
    Monitoring page on topolograph.com.

-   :material-transit-connection-variant:{ .lg .middle } __BGP-LS session__

    ---

    The router exports its OSPF/IS-IS topology over **BGP-LS**; GoBGP and the
    Watcher forwarder turn it into a live feed. **No GRE tunnel.**

    **Best for:** modern networks, multi-area/level, easy deployment.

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

## What about monitoring?

GRE and BGP-LS sessions are powered by the **OSPF Watcher** and **IS-IS
Watcher**. Once a Watcher is connected, it doesn't just feed the graph — it also
records every change as an event you can search, visualize and alert on. That
side of the Watchers is covered in [Real-Time Monitoring](../monitoring/index.md).
