---
description: Ship OSPF and IS-IS Watcher events to Elasticsearch through Logstash or Fluent Bit and explore topology history, searches and dashboards in Kibana.
---

# ELK / Kibana Integration

!!! note "Which watcher this applies to"
    OSPF and IS-IS Watcher **3.x** (Topolograph 2.x), and watcher **4.x**
    installed as the **Docker compose bundle**, which writes a local event log
    while it is connected to Topolograph. The one-command watcher writes no local
    log.

For full-text search, dashboards and long-term history of topology events, ship
Watcher output into the **Elastic Stack (ELK)**. **Logstash** (or **Fluent Bit**)
forwards each event; **Elasticsearch** indexes it; **Kibana** lets you explore
it.

You can also browse events in Topolograph itself, with no ELK.

## Pipeline

```mermaid
flowchart LR
    W[OSPF / IS-IS Watcher] --> LS[Logstash / Fluent Bit]
    LS --> ES[Elasticsearch]
    ES --> K[Kibana]
```

!!! info "Logstash vs Fluent Bit"
    Logstash indexes into Elasticsearch and feeds Zabbix; Fluent Bit is a lighter
    shipper with HTTP/WebHook output only. They send HTTP payloads in different
    shapes. The commands that start each one differ between the watchers, see the
    [OSPF](https://github.com/Vadims06/ospfwatcher/blob/compose-v4.0.0/docs/exporters.md) and
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/main/docs/exporters.md) guides
    (3.x: [OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

## Connecting your ELK

If you already run ELK, set `ELASTIC_IP` in the Watcher's `.env` and uncomment
the Elastic block in `logstash/pipeline/logstash.conf`. For an ELK with security
enabled, create the index templates from `logstash/index_template/` as the
repository guide describes.

No ELK yet? Spin one up from
[docker-elk](https://github.com/deviantony/docker-elk). For a demo, set the
license to basic and disable security in
`docker-elk/elasticsearch/config/elasticsearch.yml`:

```yaml
xpack.license.self_generated.type: basic
xpack.security.enabled: false
```

!!! tip "Elastic output blocks other outputs on failure"
    If the Elastic output can't reach its host it blocks the *other* outputs and
    keeps retrying regardless of `EXPORT_TO_ELASTICSEARCH_BOOL`. Only enable
    (uncomment) the Elastic config when you actually have ELK running.

## Kibana setup

**Index templates** are created by the index-creator container.
Under **Management → Stack Management → Index Management → Index Templates** you
should see entries such as:

- `ospf-watcher-costs-changes`
- `ospf-watcher-updown-events`

![Kibana index template](../assets/kibana_index_template.png)

Then create a **data view** over the watcher indices to start exploring:

![Kibana data view](../assets/kibana_data_view.png)

## Exploring events

Once data flows, raw events are searchable in **Discover**:

=== "Cost changes"

    ![OSPF cost change raw logs](../assets/cost-changes-raw-logs.png)

=== "Adjacency up/down"

    ![Host up/down raw logs](../assets/host-updown-raw-logs.png)

=== "TE log"

    ![Kibana IS-IS TE log](../assets/kibana_te_log.png)

For TE, you can filter by attributes such as administrative group:

![Kibana TE log filtered by admin group](../assets/kibana_te_log_admin_group.png)

---

**Related:** [Zabbix](zabbix.md) · [Webhooks & Slack](webhooks.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md)
