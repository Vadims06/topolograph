---
description: "GRE mode of the OSPF and IS-IS Watchers: an adjacency over a GRE tunnel streams link-state changes into Topolograph live, with an announcement filter."
---

# GRE Session

In **GRE mode**, a Watcher forms a real OSPF/IS-IS adjacency with one of your
routers over a **GRE tunnel** ([RFC 2784](https://datatracker.ietf.org/doc/html/rfc2784))
and sends every link-state change to Topolograph. Unlike a text file, this is a
*live* feed: the graph and the event timeline update as the network changes.

```mermaid
flowchart LR
    R[Router] <-->|GRE tunnel<br/>OSPF / IS-IS adjacency| W[Watcher<br/>FRR + announcement filter]
    W -->|snapshot + events| T[Topolograph]
```

## How it works

- The Watcher runs FRR in its own network namespace, so it does not change host
  routing or other watchers.
- FRR forms an OSPF or IS-IS adjacency with your router over the tunnel, and the
  router floods its link-state database to it like to any neighbor.
- The Watcher turns each change into an event for Topolograph.

!!! warning "The Watcher is passive"
    An announcement filter on the watcher's tunnel drops anything FRR would
    advertise beyond the watcher's own tunnel network. See
    [Listen-only mode](../monitoring/ospf-watcher.md#listen-only-mode-xdp).

## 1. Add the watcher

On **Monitoring**, press **+ Add watcher**, choose **OSPF Watcher** or **IS-IS
Watcher**, then **GRE**, and fill in the addresses. Run the command the page
shows on the watcher host. See
[installing a watcher](../monitoring/index.md#deployment-sizes).

The host needs the `ip_gre` kernel module, and its firewall must allow GRE
(IP protocol 47) from the router. The Docker compose bundle also needs
`iptables` and `conntrack`.

## 2. Configure the tunnel on the router

The page shows the configuration with your addresses filled in. A Cisco IOS
example for OSPF:

```text
interface Tunnel0
 ip address <tunnel-ip-on-router> 255.255.255.252
 tunnel mode gre ip
 tunnel source <router-ip>
 tunnel destination <watcher-host-ip>
 ip ospf <process-id> area <area>
 ip ospf network point-to-point
```

For IS-IS use `ip router isis <name>` and `isis network point-to-point` on the
tunnel.

## 3. Verify the adjacency

On the router:

```text
show ip ospf neighbor      # OSPF
show isis neighbor         # IS-IS
```

The watcher appears as a neighbor, and on **Monitoring** its status turns
**connected**. If not, see Troubleshooting on the
[OSPF Watcher](../monitoring/ospf-watcher.md#troubleshooting) page.

## GRE vs BGP-LS

GRE mode needs a tunnel and an IGP adjacency per OSPF area or IS-IS L1 area.
If your routers can export topology over **BGP-LS**, that mode needs neither.
If the watcher host has an interface in the router's L2 segment,
[Pure L2 (macvlan)](index.md#pure-l2-macvlan) needs no tunnel.

[:octicons-arrow-right-24: Compare with BGP-LS](bgp-ls.md)

For Topolograph 2.x (watcher 3.x), follow the README of the
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) or
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Next:** see what the Watcher does with the feed →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
