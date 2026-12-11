---
description: "IS-IS Segment Routing read from an LSDB: SRv6 locators and End.X, End.DT4/DT6/DT46 SIDs (RFC 9352), SR-MPLS (RFC 8667) and the SRv6 SID list of a path."
---

# Segment Routing (SR)

Topolograph reads IS-IS Segment Routing from an uploaded LSDB: **SRv6**
(RFC 9352) and **SR-MPLS** (RFC 8667). It shows which SIDs each router and link
advertises and builds the SRv6 SID list of a path. Requires Topolograph 3.0.23
or later.

!!! tip "Hands-on runbook"
    [SRv6 runbook](https://topolograph.com/docs/rb-srv6): one change at a time on a containerlab lab, checked in Topolograph.

!!! tip "Try it on the demo"
    The demo opened on a first visit includes an IS-IS graph with SRv6:
    locators, End.X SIDs and End.DT4/DT6/DT46 service SIDs.

## What Topolograph reads { #what-topolograph-reads }

| Element | Belongs to | API name | Defined in |
| --- | --- | --- | --- |
| SR capabilities: SRGB, SRLB, algorithms, Node MSD | node, per level | `router_capabilities` | RFC 8667 §3, RFC 8491 |
| SRv6 capabilities (O flag) | node, per level | `router_capabilities` | RFC 9352 §2 |
| SRv6 locator with its End SIDs (End, End.DT4, End.DT6, End.DT46) | node, per level and topology | `srv6_locators` | RFC 9352 §7, RFC 8986 |
| SRv6 End.X and LAN End.X SID | link, per level | `srv6_end_x` | RFC 9352 §8 |
| Adj-SID and LAN Adj-SID | link, per level | `adj_sids` | RFC 8667 §2.2 |
| Prefix-SID | network | `prefix_sids` | RFC 8667 §2.1 |

Every SID carries the topology it was advertised in (`mt_id`, RFC 5120).

## By vendor { #sr-by-vendor }

The usual IS-IS command of each vendor is enough, see
[Supported Vendors](../reference/supported-vendors.md#is-is).

| Vendor | SRv6 | SR-MPLS |
| --- | --- | --- |
| Cisco IOS XR | Locators (End SIDs are not printed) | |
| Nokia SR OS | | SRGB, algorithms, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| FRRouting | Capabilities, locators, End SIDs, End.X, LAN End.X; NEXT-CSID uN, uA, uDT4/DT6/DT46 (3.0.24) | SRGB, SRLB, algorithms, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| Huawei | Capabilities, locators, End SIDs, End.X | Adj-SID |
| ZTE | Capabilities, locators, End SIDs, End.X | |

An empty cell means the parser does not read it from that output yet. Share
an LSDB sample to add it.

## In the graph

- **Router card**: the **SRv6** and **Locators** rows list the locators and
  End SIDs; service SIDs are grouped by behavior (End.DT4, End.DT6, End.DT46).
- **Link card**: the **End.X** row.
- **Tables**: the **Locator** column of the routers table and the
  **End.X SID** column of the links table.
- **Search** by **SID** finds the router whose locator holds the SID and the
  link whose End.X it is.
- **MT layer** shows the topologies of each link. A link that is only in the
  IPv6 topology is left out of standard-topology paths.

SR-MPLS values (SRGB, Prefix-SID, Adj-SID) are in the API.

## SRv6 SID list of a path { #srv6-sid-list }

When the graph carries SRv6, every shortest path gets an **SRv6 SID list** in
two forms:

- **Minimal**: node SIDs where the IGP shortest path follows the path, End.X
  SIDs where it would leave it.
- **Strict**: the End.X SID of every hop, then the node SID of the
  destination.

The lists are built in the lowest topology in which every router of the path
has a locator. A list is empty (`null`) when a SID it needs is not advertised;
the strict list is also empty when a hop has several equal parallel links.

The public API returns them as `sid_lists`, one entry per path. Each SID also
carries its behavior and the routers it belongs to, left out below:

```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://topolograph.com/api/graph/<graph_time>/path/router1/router6
```

```json
{
  "spt_path_nodes_name_as_ll_in_ll": [["router1", "router3", "router6"]],
  "cost": 20,
  "sid_lists": [{
    "mt_id": 2,
    "minimal": [{"sid": "fc00:0:6::"}],
    "strict": [
      {"sid": "fc00:0:1:1::"},
      {"sid": "fc00:0:3:4::"},
      {"sid": "fc00:0:6::"}
    ]
  }]
}
```

With the [Python SDK](../automation/python-sdk.md) (0.6.0 or later):

```python
path = graph.paths.shortest("router1", "router6")
for sid_list in path.sid_lists or []:
    print([sid["sid"] for sid in sid_list["minimal"] or []])
```

## SR path type { #sr-path-type }

Requires Topolograph 3.0.24 or later. On a graph with SRv6, **Paths** gets the
**SR** path type. **From** is the head router, the router that pushes the
header.

- **From + To**: the IGP shortest path with its SID lists. The path card shows
  the size of the header; the **SRv6 header** table lists one row per SID: the
  address in the header that carries it, its behavior and the segment it steers.
  The table switches between the minimal and the strict list, compressed or not.
- **From + SID list**: Topolograph walks the list as the routers forward it and
  draws where the packet goes. With **To** filled in, it also checks that the
  list ends there.

![SR path type from r1 to r8 with the compressed SRv6 header in the table](../static/ui/sr-path-type.png)

### Compressed SID lists (NEXT-CSID) { #compressed-sid-lists }

With NEXT-CSID (RFC 9800, uSID: `uN`, `uA`), several SIDs that share a locator
block fit in one 128-bit address: each SID takes only its locator node and
function bits after the block. A strict list of 8 SIDs over 7 hops packs into
4 addresses:

| | Addresses | SRH |
| --- | --- | --- |
| Uncompressed | 8 | 136 B |
| Compressed | 4 | 72 B |

The SRH costs 8 + 16 B per address; a single address needs no SRH. A SID of
another block, with argument bits, or without a NEXT-CSID behavior keeps its own
address.

In the API every `sid_lists` entry has `compressed`, one item per address and
the SIDs it carries:

```json
"compressed": {
  "strict": [
    {"sid": "fc00:0:1:e000:2:e001:3:e001",
     "sids": ["fc00:0:1:e000::", "fc00:0:2:e001::", "fc00:0:3:e001::"]}
  ]
}
```

### Walk a SID list { #walk-a-sid-list }

Paste SIDs and compressed addresses, separated by spaces, commas or new lines
(up to 64). Each address is matched to the End or End.X SID with the longest
agreeing locator, node and function bits; a NEXT-CSID SID moves the next one up.
Between SIDs the packet takes the IGP shortest paths of the SID's topology, and
an End.X SID then crosses its link. A decapsulation SID (End.DT4/DT6/DT46) ends
the walk at its router.

A list that stops early shows where and why:

| Reason | When |
| --- | --- |
| `unknown_sid` | No router advertises the next SID |
| `unreachable` | The router of the next SID cannot be reached from where the packet is |
| `not_an_address` | An entry is not an IPv6 address |
| `ends_before_to` | The list ends on another router than **To** |

![A SID list that stops at r3 on a SID no router advertises](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  https://topolograph.com/api/graph/<graph_time>/srv6-path \
  -d '{"head": "r1", "to": "r8", "sid_list": "fc00:0:1:e000:2:e001:3:e001 fc00:0:7::"}'
```

With the [Python SDK](../automation/python-sdk.md):

```python
walk = graph.paths.srv6("r1", ["fc00:0:1:e000:2:e001:3:e001", "fc00:0:7::"], to="r8")
print(walk.cost, walk.failure)
```

The MCP shortest-path tool takes the same list as `sid_list`.

### Compression check { #compression-check }

On a graph with SRv6 the network score adds the check **SRv6 compression**. It
fails when a router advertises no compressed End SID, when routers of one
locator block advertise different SID structures, or when NEXT-CSID and
REPLACE-CSID routers are mixed.

![The SRv6 compression check in the network score](../static/ui/sr-score.png)
