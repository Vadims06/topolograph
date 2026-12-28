---
description: "借助 OSPF、IS-IS 与 BMP Watcher 实时监控：可检测的事件、GRE、Pure L2 与 BGP-LS 连接模式、安装、Watcher 状态与告警。"
---

# 实时监控

文本文件快照能告诉您网络*现在*是什么样子。**Watcher** 则会告诉您网络*正在
发生*什么——每一次邻接关系抖动、每一次开销变化、每一个前缀的出现和消失——
并将每一次变化都转变为可搜索、可告警的事件。

有三种 Watcher，每种协议一个，基于相同的架构构建：

<div class="grid cards" markdown>

-   :material-router-network:{ .lg .middle } __OSPF Watcher__

    ---

    通过 GRE、Pure L2 或 BGP-LS 监控实时的 OSPF 拓扑变化。

    [:octicons-arrow-right-24: OSPF Watcher](ospf-watcher.md)

-   :material-router-network:{ .lg .middle } __IS-IS Watcher__

    ---

    面向 IS-IS 的同类工具——包括 L1/L2 级别和 IPv6。

    [:octicons-arrow-right-24: IS-IS Watcher](isis-watcher.md)

-   :material-transit-connection-variant:{ .lg .middle } __BMP Watcher__

    ---

    通过被动 BMP 站点采集 BGP 会话、路由以及 VPN 与 EVPN 上下文。

    [:octicons-arrow-right-24: BMP Watcher](bmp-watcher.md)

</div>


## Watcher 的适用范围 { #where-watchers-work }

Topolograph 3 配合 OSPF 和 IS-IS Watcher 4.x 使用；Topolograph 2.x 配合
Watcher 3.x 使用
（[OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md)、
[IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)）。

- Watcher 可在 topolograph.com 上工作，也可在已
  [激活](../getting-started/activation.md)的自托管服务器上工作。
- 在没有激活码的自托管服务器上，只有处于 **Topology only** 模式的
  [BMP Watcher](bmp-watcher.md) 可以工作。
- topolograph.com 上每个账户最多 3 个 Watcher，自托管服务器上每个安装最多
  3 个。处于 **Topology only** 模式的 BMP Watcher 不计入。
- 在 topolograph.com 上，Watcher 访问权限自第一个 Watcher 起有效期为 1 年，可
  通过按钮续期。到期后 Watcher 停止运行；30 天后它们会连同其图和事件一起被
  删除。自托管服务器不会删除这些数据。

## 在 Topolograph 中看到什么

Watcher 的事件会显示在图及其时间线上、“监控”页面以及图的“事件”标签页中。

![图和时间线上的事件](../static/ui/events-timeline.png)

![监控：按类别显示时间段内的事件](../static/ui/monitoring-histogram.png)

![事件搜索：按路由器、事件类型和时间段筛选的表格](../static/ui/event-search.png)

![事件发生时刻的图](../static/ui/graph-at-event.png)

![图上高亮显示的链路开销变化](../static/ui/cost-change-on-graph.png)

## Watcher 做什么

Watcher 通过 [GRE 邻接关系](../ingestion/gre.md)、
[Pure L2 邻接关系](../ingestion/index.md#pure-l2-macvlan)或
[BGP-LS 会话](../ingestion/bgp-ls.md)被动监听 IGP 控制平面。它自己将拓扑和每一次
变化发送到 Topolograph。Topolograph 存储事件，保持图为最新状态，并发送您的告警。

```mermaid
flowchart LR
    W[Watcher] -->|快照 + 事件| T[Topolograph<br/>时间线 + 图]
    T --> A[告警<br/>webhook、Slack / Mattermost、<br/>Telegram、电子邮件]
    W -.->|本地事件日志，<br/>您自己的导出| E[ELK / Zabbix / WebHook]
```

![Watcher 收集变化；Topolograph 展示过去、现在和未来](../assets/functional-watcher-role.png)

Watcher 收集控制平面的每一次变化。Topolograph 将其保存为历史：显示任意过去时刻的拓扑、当前状态，以及故障或开销变化在发生之前的影响。

## 检测到的事件

两种 Watcher 都会检测同样的几类变化：

- **邻居邻接关系** up / down
- **链路开销**变化（旧度量 → 新度量）
- **网络/前缀**的出现或消失
- **TE 属性**的添加、变化或移除：管理组、最大/可预留/未预留带宽、TE 度量
  （参见[流量工程](../analysis/traffic-engineering.md)）

IS-IS 还会额外按**级别（L1/L2）**对所有内容进行分组。

## 连接方式

连接的建立方式记录在[获取拓扑数据](../ingestion/index.md)中：

- [**GRE 会话**](../ingestion/gre.md)：一条 GRE 隧道和一个 IGP 邻接关系。
- [**Pure L2 (macvlan) 会话**](../ingestion/index.md#pure-l2-macvlan)：在 Watcher
  主机所在网段上建立 IGP 邻接关系，无需隧道。
- [**BGP-LS 会话**](../ingestion/bgp-ls.md)：无需隧道，也无需邻接关系；Watcher
  获得路由器导出的内容。

## 安装 Watcher { #deployment-sizes }

打开**监控**，点击 **+ 添加 watcher**，选择 Watcher 类型和连接模式，填写参数并
选择安装方式：

| 安装方式 | 可用于 | Watcher 主机 | 本地事件日志 |
| --- | --- | --- | :---: |
| **一条命令安装的 watcher** | topolograph.com | 带 sudo 和 iproute2 的 Linux x86_64；无需 Docker | ❌ |
| **Docker compose 安装包** | topolograph.com 和自托管 | 带 sudo、Docker、Docker Compose v2、containerlab、git、curl、systemd 的 Linux | ✅ |

运行页面显示的命令，然后按同一页面上的示例配置路由器。一条命令安装的 Watcher
命令中包含一个只能使用一次、10 分钟内有效的安装码。

## 为什么 watcher 需要 root { #root }

安装命令以 `sudo` 开头，因为 watcher 会在主机上创建自己的网络：

| 模式 | 需要 root 的操作 |
| --- | --- |
| GRE、macvlan | 包含 GRE 隧道或 macvlan 的 network namespace、通告过滤器、FRR 进程、读取 OSPF 或 IS-IS 报文 |
| BGP-LS | 状态目录；由路由器发起会话时还需要 TCP 179 |

watcher 及其 FRR 在停止之前一直以 root 运行。Docker 安装方式还需要 root 来运行 containerlab、systemd 服务，以及 GRE 模式下的 iptables 规则。

停止时，watcher 会删除它添加的 namespace、隧道或 macvlan 以及 iptables 规则。token 保留在主机上供下次启动使用，只有 root 可以读取。BMP Watcher 不需要 root。

## Watcher 状态

**监控**页面列出您的 Watcher，包括类型、模式、主机、状态、最近事件和图。

| 状态 | 含义 |
| --- | --- |
| **等待连接** | 已添加，但 Watcher 尚未与 Topolograph 联系 |
| **暂无数据** | Watcher 正在运行；尚未收到图 |
| **已连接** | Watcher 正在运行并且有图 |
| **未连接** | Watcher 不再响应 |

每个 Watcher 都有自己的令牌。同一账户的 Watcher 一起显示在**监控**页面上。

## Topolograph 不可达时

4.x Watcher 启动时需要 Topolograph。如果之后连接丢失，它最多保留 500 MB 的
变化，并在连接恢复后按顺序发送。重启会丢弃这些数据并发送新的快照。Watcher
绝不会在激活到期之后继续运行；续期后它会以新的快照重新启动。

## 告警 { #alerts }

Topolograph 通过 **Webhook**、**Slack / Mattermost**、**Telegram** 或**电子邮件**
发送 Watcher 事件告警：**设置** → **告警** → **添加渠道**，然后**添加规则**
（邻接关系中断、默认路由消失、节点进入维护、链路可用带宽不足，或自定义规则）。

在自托管服务器上，由 `alert-sender` 服务发送告警；参见“部署”页面中的
[告警](../reference/deployment.md#alerts)。

## 导出事件 { #exporting-events }

您自己的导出读取 Watcher 的本地事件日志：Watcher 3.x，或以 Docker compose
安装包方式安装的 Watcher 4.x。

<div class="grid cards" markdown>

-   :simple-elasticsearch:{ .lg .middle } __ELK / Kibana__

    ---

    对事件建立索引、进行搜索，并构建仪表盘。

    [:octicons-arrow-right-24: ELK / Kibana](elk-kibana.md)

-   :material-bell-alert:{ .lg .middle } __Zabbix__

    ---

    针对邻接关系、开销和网络事件触发告警。

    [:octicons-arrow-right-24: Zabbix](zabbix.md)

-   :material-webhook:{ .lg .middle } __Webhooks & Slack__

    ---

    在您的聊天工具中获取即时通知。

    [:octicons-arrow-right-24: Webhooks & Slack](webhooks.md)

</div>
