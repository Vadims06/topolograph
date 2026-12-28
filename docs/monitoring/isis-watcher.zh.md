---
description: IS-IS Watcher 通过 GRE、Pure L2 或 BGP-LS 监听 IS-IS 控制平面，并将邻接、开销、网络及 TE 变化发送到 Topolograph。
---

# IS-IS Watcher

**IS-IS Watcher** 是 [OSPF Watcher](ospf-watcher.md) 的 IS-IS 对应版本。它通过
[GRE 邻接关系](../ingestion/gre.md)、
[Pure L2 邻接关系](../ingestion/index.md#pure-l2-macvlan)或
[BGP-LS](../ingestion/bgp-ls.md) 被动监听 IS-IS 控制平面，并自己将每一次变化
发送到 Topolograph。

Topolograph 3 配合 Watcher 4.x 使用。Topolograph 2.x 请使用 Watcher 3.x
（[README](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)）。参见
[Watcher 的适用范围](index.md#where-watchers-work)。

!!! tip "使用说明"
    [IS-IS Watcher 使用说明](https://topolograph.com/zh/docs/rb-isis)：在 containerlab 实验环境中每次只做一项变更，并在 Topolograph 中验证。

[:simple-github: vadims06/isiswatcher](https://github.com/Vadims06/isiswatcher){ .md-button }

## 检测到的事件

- IS-IS 邻居邻接关系 **Up/Down**
- IS-IS 链路**开销变化**
- IS-IS 网络的**出现/消失**
- IS-IS **TE 属性**：管理组、最大链路带宽、最大可预留带宽、未预留带宽、
  TE 默认度量，以及共享风险链路组（SRLG）
- IS-IS **节点标志**：**overload（OL）**和 **attached（ATT）**的转换

在时间线上，所有内容都按 **IS-IS 级别（L1/L2）**分组：

![带有 watcher 事件的监控页面](../static/ui/monitoring-histogram.png)

!!! example "各级别看起来是什么样子"
    一次典型的采集可能会显示：某条链路上的度量变化在 **L1 和 L2 上都出现了
    重复日志**；应用 `isis circuit-type level-1` 后，一台路由器**仅在 L2 上
    下线**；随后的一次度量变化**仅在 L1 中**可见；以及一个新的 stub 网络
    **出现在 L2 中**。

## 建立连接

在**监控**页面添加 Watcher（[安装 Watcher](index.md#deployment-sizes)），并选择
连接模式：

- [**GRE**](../ingestion/gre.md)：通过 GRE 隧道建立 IS-IS 邻接关系。
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan)：在 Watcher 主机
  所在网段上建立 IS-IS 邻接关系。在路由器上设置 `isis network point-to-point`
  （[RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)）：在广播网段上，
  某一方会成为 DIS，优先级 0 也无法阻止。
- [**BGP-LS**](../ingestion/bgp-ls.md)：路由器将其 IS-IS 数据库导出给 Watcher。

在 GRE 和 Pure L2 模式下，通告过滤器只放行 Watcher 自身的最小化 LSP。它在
Pure L2 模式下始终开启，在 GRE 模式下默认开启。

!!! warning "每个泛洪范围一个邻接"
    IS-IS 在区域内泛洪 Level 1，在骨干上泛洪 Level 2。在 GRE 或 Pure L2 模式下，
    Watcher 只能看到其邻接上泛洪的内容，因此要监控的每个 L1 区域都应添加一个
    Watcher。在 BGP-LS 模式下，它看到的是路由器导出的内容。

## TLV 与度量支持

IS-IS Watcher 同时解析旧式（narrow）和新式（wide）度量，并支持 IPv6 可达性。
它所理解的 TLV——以及各厂商的支持矩阵——汇总在
[支持的厂商](../reference/supported-vendors.md#is-is-tlv-support)页面。

关键 TLV：IS Reachability（2）、Extended IS Reachability（22）、IPv4 Internal/
Extended Reachability（128/135），以及 IPv6 Reachability（236）。

## 快速实验环境（containerlab）

[Watcher 代码仓库](https://github.com/Vadims06/isiswatcher)的 `containerlab/isis01`
下有一个实验环境，可端到端体验 IS-IS 监控。
[IS-IS Watcher 使用说明](https://topolograph.com/zh/docs/rb-isis)会逐步讲解它，
包括如何在**监控**页面添加其 Watcher。

## 事件日志格式

Watcher 3.x，以及以 Docker compose 安装包方式安装的 Watcher 4.x，还会写入本地
事件日志，记录格式与 OSPF Watcher 相同，都是逗号分隔，另外带有 IS-IS **级别**。
示例参见 [OSPF Watcher 日志格式](ospf-watcher.md#event-log-format)，以及
[导出事件](index.md#exporting-events)。一条命令安装的 Watcher 不写本地日志。

---

**相关内容：** [OSPF Watcher](ospf-watcher.md) ·
[流量工程](../analysis/traffic-engineering.md) ·
[ELK / Kibana](elk-kibana.md)
