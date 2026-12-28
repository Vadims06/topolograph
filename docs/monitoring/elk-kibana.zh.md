---
description: 通过 Logstash 或 Fluent Bit 将 OSPF 与 IS-IS Watcher 事件送入 Elasticsearch，并在 Kibana 中检索拓扑历史、构建仪表盘。
---

# ELK / Kibana 集成

!!! note "适用于哪些 Watcher"
    OSPF 和 IS-IS Watcher **3.x**（Topolograph 2.x），以及以 **Docker compose
    安装包**方式安装的 Watcher **4.x**，后者在与 Topolograph 保持连接期间写入
    本地事件日志。一条命令安装的 Watcher 不写本地日志。

若需要对拓扑事件进行全文搜索、构建仪表盘并保留长期历史记录，请将 Watcher
的输出发送到 **Elastic Stack（ELK）**。**Logstash**（或 **Fluent Bit**）
转发每一条事件；**Elasticsearch** 对其建立索引；**Kibana** 让您探索这些数据。

您也可以在 Topolograph 本身中浏览事件，无需 ELK。

## 流水线

```mermaid
flowchart LR
    W[OSPF / IS-IS Watcher] --> LS[Logstash / Fluent Bit]
    LS --> ES[Elasticsearch]
    ES --> K[Kibana]
```

!!! info "Logstash 与 Fluent Bit 对比"
    Logstash 将数据索引到 Elasticsearch 并向 Zabbix 提供数据；Fluent Bit 是更
    轻量的传输器，仅支持 HTTP/WebHook 输出。两者发送的 HTTP 载荷格式不同。启动
    各自的命令因 Watcher 而异，参见
    [OSPF](https://github.com/Vadims06/ospfwatcher/blob/compose-v4.0.0/docs/exporters.md) 和
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/main/docs/exporters.md) 指南
    （3.x：[OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md)、
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)）。

## 连接您自己的 ELK

如果您已经在运行 ELK，请在 Watcher 的 `.env` 中设置 `ELASTIC_IP`，并取消
`logstash/pipeline/logstash.conf` 中 Elastic 代码块的注释。对于启用了安全功能的
ELK，请按照代码仓库指南的说明，从 `logstash/index_template/` 创建索引模板。

还没有 ELK？可以从 [docker-elk](https://github.com/deviantony/docker-elk)
启动一个。对于演示环境，可以在
`docker-elk/elasticsearch/config/elasticsearch.yml` 中将许可证设置为 basic
并禁用安全功能：

```yaml
xpack.license.self_generated.type: basic
xpack.security.enabled: false
```

!!! tip "Elastic 输出失败时会阻塞其他输出"
    如果 Elastic 输出无法连接到其主机，它会阻塞*其他*输出，并不断重试，
    无论 `EXPORT_TO_ELASTICSEARCH_BOOL` 设置为何值。只有在您确实运行了 ELK
    时才启用（取消注释）Elastic 配置。

## Kibana 设置

**索引模板**由 index-creator 容器创建。在
**Management → Stack Management → Index Management → Index Templates** 下，
您应该能看到如下条目：

- `ospf-watcher-costs-changes`
- `ospf-watcher-updown-events`

![Kibana 索引模板](../assets/kibana_index_template.png)

然后针对 watcher 索引创建一个 **data view**，即可开始探索：

![Kibana data view](../assets/kibana_data_view.png)

## 探索事件

数据开始流入后，原始事件可在 **Discover** 中被搜索到：

=== "开销变化"

    ![OSPF 开销变化原始日志](../assets/cost-changes-raw-logs.png)

=== "邻接关系 up/down"

    ![主机 up/down 原始日志](../assets/host-updown-raw-logs.png)

=== "TE 日志"

    ![Kibana IS-IS TE 日志](../assets/kibana_te_log.png)

对于 TE，您可以按诸如管理组之类的属性进行筛选：

![按管理组筛选的 Kibana TE 日志](../assets/kibana_te_log_admin_group.png)

---

**相关内容：** [Zabbix](zabbix.md) · [Webhooks & Slack](webhooks.md) ·
[流量工程](../analysis/traffic-engineering.md)
