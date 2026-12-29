---
description: "Upload an OSPF or IS-IS LSDB as a text file: why one router is enough, which database commands to run, and how an ABR exposes several areas."
---

# Text File Upload

The simplest way to get a topology into Topolograph: copy the Link-State
Database from **one** router into a text file and upload it. No agents, no tunnels,
nothing that touches the live network.

![Upload an LSDB text file and build short paths](../static/ui/upload-lsdb.png)

## Why one router is enough

OSPF and IS-IS are link-state protocols: every router inside an area/level holds
an **identical** copy of the area's database. Topolograph reconstructs the whole
topology from that single copy — so you only ever need to collect it once, from
one device.

To see the network across several areas, collect the output from an **ABR**
(Area Border Router): it holds the LSDB of every area it connects to.

## 1. Collect the database

Run the LSA/LSP database commands for your platform and save the output to a
plain text file. The commands for every vendor, for OSPFv2, OSPFv3 and IS-IS,
are on [Supported Vendors](../reference/supported-vendors.md).

You can place the LSA 1 / 2 / 5 sections (OSPF) into a single file — Topolograph
parses them together.

!!! tip "Optional: richer links with TE data"
    For FRRouting or IP Infusion OcNOS OSPF, append
    `show ip ospf database opaque-area` to the same
    file to include link bandwidth, TE metric and administrative group. The graph
    still builds without it. See [Traffic Engineering](../analysis/traffic-engineering.md).

## 2. Upload it

1. Open Topolograph (`http://localhost:8080/` for a
   [local install](../getting-started/quickstart-docker.md)).
2. Open **Graphs**, press **+ Add** and choose **LSDB output**.
3. Select the matching **vendor** and **protocol** (OSPF / IS-IS).
4. Drop your text file into the form.
5. Optionally, add a **Description** (e.g. `dc1-core, before R5 replacement`) so
   you can find the snapshot later.
6. Press **Upload**. Topolograph parses the database and renders the graph.

![Uploading an LSDB text file and building short paths](../static/ui/upload-lsdb.png)

The result is a **snapshot** — a frozen picture of the network at upload time.
Every analysis runs against the snapshot, so nothing you try affects production.

## 3. Compare states over time

Upload an updated LSDB file later and Topolograph can **diff** the two
snapshots, highlighting exactly what changed — new/removed nodes and links, cost
changes, and appearing/disappearing networks. See
[Comparing Network States](../analysis/comparing-states.md).

## Uploading via API instead

The same LSDB text can be sent with a `POST` request. The
[Python SDK](../automation/python-sdk.md) wraps this — and can even collect the
LSDB from your devices over SSH and upload it in one step:

```bash
topo ingest inventory.yaml --upload --url http://localhost:8080
```

```python
graph = topo.uploader.upload_raw(
    lsdb_text=raw_text,
    vendor="FRR",
    protocol="isis",
)
```

---

**Want live updates instead of snapshots?** Stream the topology with a
[GRE](gre.md) or [BGP-LS](bgp-ls.md) Watcher session.
