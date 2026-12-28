---
description: OSPF Watcher 通过 GRE、Pure L2 或 BGP-LS 监听 OSPF 控制平面，并将邻接、开销和网络变化发送到 Topolograph。
---

# OSPF Watcher

**OSPF Watcher** 是一款用于监控 OSPF 拓扑变化的工具。它通过
[GRE 邻接关系](../ingestion/gre.md)、
[Pure L2 邻接关系](../ingestion/index.md#pure-l2-macvlan)或
[BGP-LS](../ingestion/bgp-ls.md) 被动监听 OSPF 控制平面，并自己将每一次变化
发送到 Topolograph。

Topolograph 3 配合 Watcher 4.x 使用。Topolograph 2.x 请使用 Watcher 3.x
（[README](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md)）。参见
[Watcher 的适用范围](index.md#where-watchers-work)。

!!! tip "使用说明"
    [OSPF Watcher 使用说明](https://topolograph.com/zh/docs/rb-ospf)：在 containerlab 实验环境中每次只做一项变更，并在 Topolograph 中验证。

[:simple-github: vadims06/ospfwatcher](https://github.com/Vadims06/ospfwatcher){ .md-button }

## 检测到的事件

- OSPF 邻居邻接关系 **Up/Down**
- OSPF 链路**开销变化**
- OSPF 网络的**出现/消失**
- OSPF **TE 属性**（通过 opaque LSA 或 BGP-LS）：管理组、最大链路带宽、最大
  可预留带宽、未预留带宽、TE 默认度量，以及共享风险链路组（SRLG）
- OSPF **节点角色变化**：路由器成为（或不再是）**ABR**（区域边界路由器）、
  **ASBR**（AS 边界路由器），或进入/退出 **max-metric**
  （[RFC 6987](https://datatracker.ietf.org/doc/html/rfc6987) stub router：所有
  transit 链路都以最大度量通告，以将 transit 流量引导离开该路由器；这是 OSPF 中
  与 IS-IS overload bit 相对应的机制）

![图和时间线上的事件](../static/ui/events-timeline.png)

![图上高亮显示的链路开销变化](../static/ui/cost-change-on-graph.png)

![在时间线上按路由器分组的事件](../static/ui/events-by-router.png)

## 建立连接

在**监控**页面添加 Watcher（[安装 Watcher](index.md#deployment-sizes)），并选择
连接模式：

- [**GRE**](../ingestion/gre.md)：通过 GRE 隧道建立 OSPF 邻接关系。
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan)：在 Watcher 主机
  所在网段上建立 OSPF 邻接关系。
- [**BGP-LS**](../ingestion/bgp-ls.md)：路由器将其 OSPF 数据库导出给 Watcher。

## 快速实验环境（containerlab） { #quick-lab-containerlab }

[Watcher 代码仓库](https://github.com/Vadims06/ospfwatcher)的 `containerlab/ospf01`
下有一个由 FRR 路由器组成的实验环境，无需任何真实硬件即可观察 OSPF 变化。
[OSPF Watcher 使用说明](https://topolograph.com/zh/docs/rb-ospf)会逐步讲解它，包括
如何在**监控**页面添加其 Watcher。

## 事件日志格式 { #event-log-format }

Watcher 3.x，以及以 Docker compose 安装包方式安装的 Watcher 4.x，还会将每个事件
以逗号分隔行的形式写入本地日志。一条命令安装的 Watcher 不写本地日志。一条主机
（邻接关系）事件：

```text
2023-01-01T00:00:00Z,demo-watcher,host,10.10.10.4,down,10.10.10.5,01Jan2023_00h00m00s_7_hosts,0,1234,192.168.145.5
```

> `10.10.10.5` 检测到主机 `10.10.10.4`（接口地址为 `192.168.145.5`，位于
> 区域 `0` / AS `1234`）在该时间戳**下线**。

一条度量变化事件：

```text
2023-01-01T00:00:00Z,demo-watcher,network,192.168.13.0/24,changed,old_cost:10,new_cost:12,10.10.10.1,01Jan2023_00h00m00s_7_hosts,0.0.0.0,1234,internal,0
```

> `10.10.10.1` 检测到内部 stub 网络 `192.168.13.0/24` 的度量从 `10` 变为 `12`。

一条节点标志变化事件：

```text
2023-01-01T00:00:00Z,demo-watcher,node,10.1.1.3,changed,attr:abr,old:0,new:1,10.1.1.3,01Jan2023_00h00m00s_7_hosts,0,1234
```

> `10.1.1.3` 将自己通告为 **ABR**（`abr` `0` → `1`）。每个变化的标志会发出一条
> 事件（OSPF 对应 `abr`、`asbr`、`maxmetric`；IS-IS 对应 `overload`、
> `attached`）。进入 max-metric 状态还会为每条链路发出一条 `metric` 事件，
> 因为每条 transit 链路的开销都会跳变到其最大值。

这些记录就是您[导出](index.md#exporting-events)到
[ELK](elk-kibana.md)、[Zabbix](zabbix.md) 和 [Webhooks](webhooks.md) 的内容。

## 仅监听模式（通告过滤器） { #listen-only-mode-xdp }

在 GRE 和 Pure L2 模式下，Watcher 运行一个真实的 FRR 实例，因此它绝不能向您的
OSPF 域注入前缀。Watcher 接口上的 eBPF 过滤器只放行 Watcher 自身的最小化
Router LSA：通告了更多内容的 LS Update（例如以 LSA 5 重分发的 `8.8.8.8/32`，或
LSA 1 中多出的 stub 网络）在发出之前就被丢弃。Hello、Database Description、
LS Request 和 LS Ack 原样通过。

该过滤器在 Pure L2 模式下始终开启。在 GRE 模式下默认开启，添加 Watcher 时位于
**高级**下。启动时 Watcher 会打印以下之一：

```text
Announcement filter is attached to <interface>: only the watcher's own minimal Router LSA can leave
Announcement filter is off for this watcher
```

BGP-LS 模式没有 FRR，也没有过滤器。

## 故障排查 { #troubleshooting }

Watcher 会打印它正在等待什么。

- `FRR does not have any neighbors, please set up the GRE tunnel or the L2 segment and build OSPF adjacency first.`
  检查隧道或网段，以及路由器上的 `show ip ospf neighbor`。在 GRE 模式下，检查
  主机防火墙是否放行 GRE（IP 协议 47）。
- `FRR does not report an OSPF area yet, please enable OSPF on the GRE or L2 interface.`
  在路由器一侧的隧道或网段上启用 OSPF。
- BGP-LS：没有 `BGP-LS session with <router> established` 行。参见
  [验证会话](../ingestion/bgp-ls.md#3-verify-the-bgp-ls-session)。

---

**相关内容：** [IS-IS Watcher](isis-watcher.md) ·
[ELK / Kibana](elk-kibana.md) · [Zabbix](zabbix.md) · [Webhooks](webhooks.md)
