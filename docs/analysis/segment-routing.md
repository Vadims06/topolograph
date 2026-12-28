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
| Huawei | Capabilities, locators, End SIDs, End.X; REPLACE-CSID End.X (flavor COC) | Adj-SID |
| ZTE | Capabilities, locators, End SIDs, End.X; NEXT-CSID End SIDs | |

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

The lists are read only in the IS-IS topology the path was calculated in
(`mt_id`, [RFC 5120](https://www.rfc-editor.org/rfc/rfc5120)); locators and
their SIDs belong to one topology
([RFC 9352 §5](https://www.rfc-editor.org/rfc/rfc9352#section-5)). When the
SRv6 of a network is advertised in MT 2, the IPv6 topology
([RFC 5120 §7.5](https://www.rfc-editor.org/rfc/rfc5120#section-7.5)), a path
requested without `mt_id` is calculated in topology 0 and its lists are `null`:
pass `mt_id=2`. A list is also `null` when a SID it needs is not advertised;
the strict list is also `null` when a hop has several equal parallel links.
Before 3.2.2 the lists came from the lowest topology in which every router of
the path had a locator.

The public API returns them as `sid_list` on each item of `paths`. Each SID
also carries its behavior and the routers it belongs to, left out below:

```bash
curl -H "Authorization: Bearer <token>" \
  "https://topolograph.com/api/graph/<graph_time>/path/router1/router6?mt_id=2"
```

```json
{
  "cost": 20,
  "paths_count": 1,
  "paths": [{
    "cost": 20,
    "nodes": ["..."],
    "links": ["..."],
    "sid_list": {
      "mt_id": 2,
      "minimal": [{"sid": "fc00:0:6::"}],
      "strict": [
        {"sid": "fc00:0:1:1::"},
        {"sid": "fc00:0:3:4::"},
        {"sid": "fc00:0:6::"}
      ],
      "compressed": {"...": "see below"}
    }
  }],
  "...": "..."
}
```

With the [Python SDK](../automation/python-sdk.md) (1.0.0 or later, which
takes `mt_id`):

```python
path = graph.paths.shortest("router1", "router6", mt_id=2)
for p in path.paths:
    sid_list = p.get("sid_list") or {}
    print([sid["sid"] for sid in sid_list.get("minimal") or []])
```

## SR path type { #sr-path-type }

Requires Topolograph 3.0.24 or later. On a graph with SRv6, **Paths** gets the
**SR** path type. **From** is the head router, the router that pushes the
header.

- **From + To**: the IGP shortest path with its SID lists. The path card shows
  the source router and the destination address of the header; the **SRv6
  header** table lists one row per SID: the address in the header that carries
  it, its behavior, compression, flavors and the segment it steers. The table
  switches between the minimal and the strict list, compressed or not.
- **From + SID list**: Topolograph walks the list as the routers forward it and
  draws where the packet goes. With **To** filled in, it also checks that the
  list ends there.

![SR path type from router1 to router6 with the SRv6 header in the table](../static/ui/sr-path-type.png)

### Compression selector { #compression-selector }

Requires Topolograph 3.2.2 or later. The SR form has a **Compression** choice
for the SID lists of a path:

- **Auto**: of the formats that some SID of the path offers, the one with the
  fewest entries; NEXT-CSID wins a tie, and no compression is used when no
  format is offered. This is the start choice.
- **No compression**, **NEXT-CSID**, **REPLACE-CSID**: that format.

The choice is off while the SID list field is filled, because that list is
walked as typed. The **IS-IS topology** choice next to it appears on a graph
with several topologies and, in the SR type, starts in the lowest topology in
which every router with a locator advertises it (MT 2 on the demo). In the
**SRv6 header** table a format no SID of the path offers stays visible, with a
tip that names it. In the API the same choice is `compression` (`auto`,
`none`, `next`, `replace`); the format in use is `compressed.compression`.

### SID list composer { #sid-list-composer }

Requires Topolograph 3.2.2 or later. The **Compose** button at the end of the
**IPv6 Destination or SID list** field builds a SID list of routers and links
instead of typing it:

- Pick a **Router or link** by its name, or click a router or a link on the
  graph: a router adds its End SID, a link its End.X SID.
- A **CSID sequence** has one format: **No compression**, **NEXT-CSID** or
  **REPLACE-CSID**, set by its first SID. Another format goes into a new
  sequence (**+ CSID sequence**) or after the sequence is cleared.
- The server packs the sequences into 128-bit addresses. The panel draws each
  address in 16-bit groups, colours the part each SID takes, and shows the
  **Source Address**, **Destination Address**, **Segments Left** and **Last
  Entry** of the header; the cross on a SID removes it.
- The head router limits the list: the number of SIDs it can add to the SRH
  (Maximum H.Encaps,
  [RFC 9352 §4.3](https://www.rfc-editor.org/rfc/rfc9352#section-4.3)) and the
  Segments Left it accepts (Maximum Segments Left,
  [RFC 9352 §4.1](https://www.rfc-editor.org/rfc/rfc9352#section-4.1)). A list
  over a limit is named in the panel. An item that advertises no SID, or a
  REPLACE-CSID SID that cannot stand before the next entry, blocks **Build path**.

The composed list goes into the field, and **Build path** walks it as described
below.

![SID list composer: three CSID sequences from r2](../static/ui/sr-composer.png)

### Compressed SID lists (NEXT-CSID and REPLACE-CSID) { #compressed-sid-lists }

Two flavors of [RFC 9800](https://www.rfc-editor.org/rfc/rfc9800) pack several
SIDs of one locator block into fewer 128-bit addresses.

**NEXT-CSID** ([RFC 9800 §4.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.1),
uSID: `uN`, `uA`): several SIDs that share a locator block fit in one address;
each SID takes only its locator node and function bits after the block. A strict
list of 8 SIDs over 7 hops packs into 4 addresses:

| | Addresses | SRH |
| --- | --- | --- |
| Uncompressed | 8 | 136 B |
| Compressed | 4 | 72 B |

The sizes assume a full SRH without TLVs: 8 B of fixed header and 16 B per
address ([RFC 8754 §2](https://www.rfc-editor.org/rfc/rfc8754#section-2)); a
single address needs no SRH
([RFC 8754 §4.1](https://www.rfc-editor.org/rfc/rfc8754#section-4.1)). A SID of
another block, with argument bits, or without a NEXT-CSID behavior keeps its own
address.

**REPLACE-CSID** (3.2.2 or later,
[RFC 9800 §4.2](https://www.rfc-editor.org/rfc/rfc9800#section-4.2)): the first
address is a full SID of the first CSID whose argument carries the index of the
current CSID. The next addresses are containers cut into positions of the CSID
length; the second CSID of the sequence sits in the last position of the first
container, the third before it, and so on. Every SID of a sequence but the last
has the REPLACE-CSID flavor, and all share one locator block and compression
scheme ([RFC 9800 §6.4](https://www.rfc-editor.org/rfc/rfc9800#section-6.4)).
Topolograph packs, composes and walks REPLACE-CSID sequences, too.

In the API every `sid_list` has `compressed`: the format in use
(`compression`), the formats this path can be written in (`offered_formats`),
and, for each list, one item per address and the SIDs it carries. A list is
`null` when its format cannot express it:

```json
"compressed": {
  "compression": "next",
  "offered_formats": ["none", "next"],
  "minimal": [
    {"sid": "fc00:0:6::", "sids": [{"sid": "fc00:0:6::", "...": "..."}]}
  ],
  "strict": [
    {"sid": "fc00:0:1:1:3:4:6:0",
     "sids": [{"sid": "fc00:0:1:1::"}, {"sid": "fc00:0:3:4::"}, {"sid": "fc00:0:6::"}]}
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

A REPLACE-CSID SID takes the next CSID from the following container
([RFC 9800 §4.2.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.2.1)).
A CSID of 0 inside a container ends the CSID sequence there. A new container is
read without that check (line R20 of the same section), so an empty first
position gives a destination address no router owns, and the walk stops with
`unknown_sid` (3.2.2 or later).


A list that stops early shows where and why:

| Reason | When |
| --- | --- |
| `unknown_sid` | No router advertises the next SID |
| `unreachable` | The router of the next SID cannot be reached from where the packet is |
| `not_an_address` | An entry is not an IPv6 address |
| `ends_before_to` | The list ends on another router than **To** |

![A SID list that stops at r3 on a SID no router advertises](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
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

## SRv6 on the cards { #srv6-cards }

Requires Topolograph 3.2.2 or later.

- **Router card**: each **SRv6** row (one per IS-IS level) folds the locators
  with their algorithm, then the **End SID** list.
- **Link card**: the **SRv6 End.X SID** row has one group per direction
  (`router1 → router3`) over all parallel links, each with its End.X SIDs.
- Every SID has a copy button and shows its behavior, **Flavors**,
  **Compression** (NEXT-CSID or REPLACE-CSID) and **SID structure**: the block,
  node, function and argument length in bits
  ([RFC 9352 §9](https://www.rfc-editor.org/rfc/rfc9352#section-9)). An
  End.X SID adds what only a link has: its level when the direction has
  several, the interface address when links are parallel, the LAN neighbor and
  a topology other than 0.
- A list longer than the card holds ends with **↓ N more**, which opens the table
  with the rest.

![Router card: SRv6 locators and End SIDs](../static/ui/sr-router-card.png)

![Link card: End.X SIDs of both directions](../static/ui/sr-link-card.png)

## SR events { #sr-events }

Requires Topolograph 3.2.2 or later. Events reported by an IS-IS watcher about
Segment Routing form the category **SR**, next to Adjacency, Metric, Networks
and Routers. Its chip appears only while the chosen period has such events.
SR-MPLS changes (SR capabilities, Prefix-SID, Adj-SID) are in it, too; the
SRv6 ones have sub-filters **Locator Up**, **Locator Down** and **End.X**.

An SR event card lists the **Time**, the **Router** and **Locator** of a
locator event or the **Link** (`router1 → router3`) and **End.X** SID of an
End.X event, the old and new values (**Was**, **Now**) of a change, and the
**IS-IS level**. A locator that comes up is shown as good, one that goes down as
bad, any other change as a warning.

## SRv6 Highlight group { #srv6-highlight }

Requires Topolograph 3.2.2 or later. **Highlight** has the section **SRv6
Compression**. It colours **Routers · End SID** by the formats of their End
SIDs and **Directed links · End.X SID** by the formats of the End.X SIDs of
each direction. A group is offered when a router or link is in it:

| Group | Meaning |
| --- | --- |
| **Both formats** | SIDs of NEXT-CSID and of REPLACE-CSID |
| **NEXT-CSID only** | Only SIDs of NEXT-CSID |
| **REPLACE-CSID only** | Only SIDs of REPLACE-CSID |
| **No compression** | SIDs with no CSID flavor |

**No format shared by the two sides** marks links whose two directions cannot
be written in one format. The legend names the group of each router and link,
and a router tooltip lists its End SID formats and flavors.

![Highlight: routers and links by SRv6 compression](../static/ui/sr-highlight.png)
