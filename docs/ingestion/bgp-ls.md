---
description: "BGP-LS mode of the OSPF and IS-IS Watchers (RFC 9552): the router exports its link-state database to the watcher, with no GRE tunnel or IGP adjacency."
---

# BGP-LS Session

**BGP-LS** (BGP Link-State, [RFC 9552](https://datatracker.ietf.org/doc/html/rfc9552))
lets a router export its OSPF or IS-IS link-state database into BGP. In **BGP-LS
mode** the Watcher receives it and feeds Topolograph **without a GRE tunnel or an
IGP adjacency**.

## How it works

```mermaid
flowchart LR
    R[Router<br/>OSPF / IS-IS] <-->|BGP-LS session<br/>TCP 179| W[Watcher<br/>OSPF / IS-IS]
    W -->|snapshot + events| T[Topolograph]
```

The Watcher itself peers with the router. It receives what the router exports,
sends the topology to Topolograph, and then sends every change as an event.

## 1. Add the watcher

On **Monitoring**, press **+ Add watcher**, choose **OSPF Watcher** or **IS-IS
Watcher**, then **BGP-LS**. Enter the router's address, the router and watcher AS
numbers and the watcher's router-id, and run the command the page shows. See
[installing a watcher](../monitoring/index.md#deployment-sizes).

By default the watcher connects to TCP 179 of the router. With **Passive mode**
(under Advanced) the router connects to TCP 179 of the watcher host: allow it
from the router's address only; one passive watcher per host.

## 2. Configure BGP-LS on the router

Enable the BGP link-state address family towards the watcher host and export the
IGP database into it. The **+ Add watcher** page shows an example (Cisco IOS-XR
for OSPF, Juniper Junos for IS-IS). On IOS-XR:

```text
router ospf 1
 distribute link-state
!
router bgp <router-as>
 address-family link-state link-state
 !
 neighbor <watcher-host-ip>
  remote-as <watcher-as>
  ! for eBGP: ebgp-multihop 255
  address-family link-state link-state
```

## 3. Verify the BGP-LS session { #3-verify-the-bgp-ls-session }

The watcher prints

```text
BGP-LS session with <router> established
```

The topology follows once the router's export is collected, and on **Monitoring**
the watcher turns **connected**. If the line does not appear, check on the router
that the neighbor is up in the link-state address family, and that TCP 179 is
open.

## Traffic Engineering over BGP-LS

BGP-LS carries TE link attributes: administrative group/color, maximum and
reservable bandwidth, unreserved bandwidth and the TE default metric
([RFC 9552, section 5.3.2](https://datatracker.ietf.org/doc/html/rfc9552#section-5.3.2)).
See [Traffic Engineering](../analysis/traffic-engineering.md).

## BGP-LS vs GRE

| | GRE | BGP-LS |
| --- | --- | --- |
| Tunnel required | ✅ GRE | ❌ |
| IGP adjacency | ✅ | ❌ |
| Router feature | GRE + OSPF/IS-IS | BGP-LS export |
| What the watcher sees | the area or level of its adjacency | what the router exports |

[:octicons-arrow-right-24: Compare with GRE](gre.md)

For Topolograph 2.x (watcher 3.x), follow the README of the
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) or
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Next:** see what the Watcher does with the feed →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
