---
description: 借助 OSPF、IS-IS 与 BMP Watcher 实时监控：可检测的事件、GRE 与 BGP-LS 连接模式、部署规模、心跳及事件导出。
---

# 实时监控

文本文件快照能告诉您网络*现在*是什么样子。**Watcher** 则会告诉您网络*正在
发生*什么——每一次邻接关系抖动、每一次开销变化、每一个前缀的出现和消失——
并将每一次变化都转变为可搜索、可告警的事件。

有三种 Watcher，每种协议一个，基于相同的架构构建：

<div class="grid cards" markdown>

-   :material-router-network:{ .lg .middle } __OSPF Watcher__

    ---

    通过 GRE 或 BGP-LS 监控实时的 OSPF 拓扑变化。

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


## 在 Topolograph 中看到什么

watcher 的事件显示在图及其时间线上：Monitoring 页面和图的 Events 标签页中。

在有 watcher 的网络的图页面上，**时刻**条位于模式工具栏和画布之间。它显示堆叠的事件直方图，用红色标出邻接处于 down 状态的区间，并在每次 watcher 重启处画一条虚线。拖动光标时，图会在浏览器中重绘；松开后打开该时刻，因此当时断开的链路会按当时的样子绘制。按钮可跳到上一个或下一个事件并缩小时间段，**返回实时**回到当前状态，右侧的箭头把该条收起为一条细轨道。Events 标签页保留其过滤器、时间段和表格。该条需要 Enterprise 版。

![图上方的时刻条：事件直方图，光标位于当前状态](../static/ui/moment-strip.png)

![Monitoring：按类别显示时间段内的事件](../static/ui/monitoring-histogram.png)

![事件搜索：按路由器、事件类型和时间段筛选的表格](../static/ui/event-search.png)

![处于 down 区间内某一时刻的图：断开的邻接以红色虚线绘制](../static/ui/moment-down.png)

![收起为细轨道的时刻条，带有 down 区间的红色区段](../static/ui/moment-collapsed.png)

![图上高亮显示的链路开销变化](../static/ui/cost-change-on-graph.png)

## Watcher 做什么

Watcher 通过 [GRE 邻接关系](../ingestion/gre.md)或 [BGP-LS 会话](../ingestion/bgp-ls.md)
被动监听 IGP 控制平面——对于每一次变化，它都会：

1. 将拓扑数据**提供**给 Topolograph（保持图形是最新的），并
2. **发出一个事件**，可以将其发送到一个或多个目标：

```mermaid
flowchart LR
    W[Watcher] --> T[Topolograph<br/>时间线 + 图]
    W --> L[Logstash / Fluent Bit]
    L --> E[ELK / Kibana<br/>搜索与仪表盘]
    L --> Z[Zabbix<br/>告警]
    L --> H[WebHook / Slack<br/>即时通知]
```

![Watcher 收集变化；Topolograph 展示过去、现在和未来](../assets/functional-watcher-role.png)

Watcher 收集控制平面的每一次变化。Topolograph 将其保存为历史：显示任意过去时刻的拓扑、当前状态，以及故障或开销变化在发生之前的影响。

## 检测到的事件

两种 Watcher 都会检测同样的一类变化：

- **邻居邻接关系** up / down
- **链路开销**变化（旧度量 → 新度量）
- **网络/前缀**的出现或消失
- **TE 属性**——管理组、最大/可预留/未预留带宽、TE 度量
  （参见[流量工程](../analysis/traffic-engineering.md)）

IS-IS 还会额外按**级别（L1/L2）**对所有内容进行分组。

## 连接方式

连接的建立方式记录在[获取拓扑数据](../ingestion/index.md)中：

- [**GRE 会话**](../ingestion/gre.md) —— 兼容性广泛；每个区域/级别都需要一条
  GRE 隧道和一个 IGP 邻接关系。
- [**BGP-LS 会话**](../ingestion/bgp-ls.md) —— 无需隧道；单个会话即可承载整个域。
  需要 Watcher 镜像 `v3.1.0` 或更高版本。

## 部署规模 { #deployment-sizes }

您可以从一个小小的 containerlab 演示开始，逐步扩展到完整的 Watcher +
Topolograph + ELK 技术栈。一个典型的演进路径：

| # | 部署 | 文本日志 | 在地图上查看 | Zabbix / Slack | 搜索事件 |
| --- | --- | :---: | :---: | :---: | :---: |
| 1 | 最小化部署（containerlab） | ✅ | ❌ | ❌ | ❌ |
| 2 | 本地 Topolograph + Watcher（ELK 关闭） | ✅ | ✅ | ✅ | ❌ |
| 3 | 本地 Topolograph + Watcher + ELK | ✅ | ✅ | ✅ | ✅ |
| 4 | 与 #2 相同，但用 **Fluent Bit** 代替 Logstash | ✅ | ✅ | 仅 HTTP/Webhook | ❌ |

来自 [topolograph-docker](https://github.com/Vadims06/topolograph-docker) 的
`install.sh` 脚本可以一并启动 Topolograph 和一个 Watcher。

## Watcher 心跳

每个 Watcher 都可以定期向 Topolograph POST 一次**心跳**，因此 UI 会列出每个已
注册的 Watcher 及其存活状态（`up` / `stale` / `down`）——无论网络当前是否正在
产生事件。

!!! note "多 Watcher 组织"
    需要在 UI 中一起显示的多个 Watcher 必须共享**同一个 Topolograph
    用户/API 令牌**。需要 Topolograph v3.x 或更高版本。

## 导出事件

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
