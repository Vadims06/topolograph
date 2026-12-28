---
description: "OSPF 与 IS-IS Watcher 的 GRE 模式：通过 GRE 隧道建立邻接，将链路状态变化实时送入 Topolograph，并带有通告过滤器。"
---

# GRE 会话

在 **GRE 模式**下，Watcher 通过 **GRE 隧道**
（[RFC 2784](https://datatracker.ietf.org/doc/html/rfc2784)）与您的某台路由器
建立真实的 OSPF/IS-IS 邻接关系，并将每一次链路状态变化发送到 Topolograph。
与文本文件不同，这是一种*实时*数据流：图和事件时间线会随着网络的变化而更新。

```mermaid
flowchart LR
    R[路由器] <-->|GRE 隧道<br/>OSPF / IS-IS 邻接| W[Watcher<br/>FRR + 通告过滤器]
    W -->|快照 + 事件| T[Topolograph]
```

## 工作原理

- Watcher 在自己的网络命名空间中运行 FRR，因此不会改变宿主机路由或其他
  Watcher。
- FRR 通过隧道与您的路由器建立 OSPF 或 IS-IS 邻接，路由器像对待任何邻居一样
  向其泛洪链路状态数据库。
- Watcher 将每一次变化转换为发往 Topolograph 的事件。

!!! warning "Watcher 是被动的"
    Watcher 隧道上的通告过滤器会丢弃 FRR 试图通告的、超出 Watcher 自身隧道网络
    范围的任何内容。参见
    [仅监听模式](../monitoring/ospf-watcher.md#listen-only-mode-xdp)。

## 1. 添加 Watcher

在**监控**页面点击 **+ 添加 watcher**，选择 **OSPF Watcher** 或 **IS-IS
Watcher**，然后选择 **GRE**，并填写地址。在 Watcher 主机上运行页面显示的命令。
参见[安装 Watcher](../monitoring/index.md#deployment-sizes)。

该主机需要 `ip_gre` 内核模块，并且其防火墙必须放行来自路由器的 GRE（IP 协议
47）。Docker compose 包还需要 `iptables` 和 `conntrack`。

## 2. 在路由器上配置隧道

页面会显示已填入您的地址的配置。OSPF 的 Cisco IOS 示例：

```text
interface Tunnel0
 ip address <tunnel-ip-on-router> 255.255.255.252
 tunnel mode gre ip
 tunnel source <router-ip>
 tunnel destination <watcher-host-ip>
 ip ospf <process-id> area <area>
 ip ospf network point-to-point
```

对于 IS-IS，在隧道上使用 `ip router isis <name>` 和
`isis network point-to-point`。

## 3. 验证邻接关系

在路由器上：

```text
show ip ospf neighbor      # OSPF
show isis neighbor         # IS-IS
```

Watcher 会作为邻居出现，并且在**监控**页面上其状态变为**已连接**。如果没有，
请参阅 [OSPF Watcher](../monitoring/ospf-watcher.md#troubleshooting) 页面的
故障排查部分。

## GRE 与 BGP-LS 对比

GRE 模式下，每个 OSPF 区域或 IS-IS L1 区域都需要一条隧道和一个 IGP 邻接。
如果您的路由器能够通过 **BGP-LS** 导出拓扑，该模式两者都不需要。
如果 Watcher 主机有接口位于路由器的 L2 网段内，
[Pure L2 (macvlan)](index.md#pure-l2-macvlan) 无需隧道。

[:octicons-arrow-right-24: 与 BGP-LS 对比](bgp-ls.md)

对于 Topolograph 2.x（Watcher 3.x），请按照
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) 或
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md) 的
README 操作。

---

**下一步：**看看 Watcher 如何处理这些数据 →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
