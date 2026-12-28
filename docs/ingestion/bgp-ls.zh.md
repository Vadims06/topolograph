---
description: "OSPF 与 IS-IS Watcher 的 BGP-LS 模式（RFC 9552）：路由器将链路状态数据库导出给 Watcher，无需 GRE 隧道或 IGP 邻接。"
---

# BGP-LS 会话

**BGP-LS**（BGP Link-State，[RFC 9552](https://datatracker.ietf.org/doc/html/rfc9552)）
让路由器可以将其 OSPF 或 IS-IS 链路状态数据库导出到 BGP 中。在 **BGP-LS 模式**
下，Watcher 接收这些数据并提供给 Topolograph，**无需 GRE 隧道或 IGP 邻接**。

## 工作原理

```mermaid
flowchart LR
    R[路由器<br/>OSPF / IS-IS] <-->|BGP-LS 会话<br/>TCP 179| W[Watcher<br/>OSPF / IS-IS]
    W -->|快照 + 事件| T[Topolograph]
```

Watcher 自己与路由器建立对等关系。它接收路由器导出的内容，将拓扑发送到
Topolograph，然后把每一次变化作为事件发送。

## 1. 添加 Watcher

在**监控**页面点击 **+ 添加 watcher**，选择 **OSPF Watcher** 或 **IS-IS
Watcher**，然后选择 **BGP-LS**。输入路由器地址、路由器和 Watcher 的 AS 号以及
Watcher 的 router-id，然后运行页面显示的命令。参见
[安装 Watcher](../monitoring/index.md#deployment-sizes)。

默认情况下，Watcher 连接到路由器的 TCP 179。启用 **Passive mode**（位于
**高级**下）后，由路由器连接到 Watcher 主机的 TCP 179：只应对路由器地址放行
该端口；每台主机只能有一个被动模式的 Watcher。

## 2. 在路由器上配置 BGP-LS

启用指向 Watcher 主机的 BGP link-state 地址族，并将 IGP 数据库导出到其中。
**+ 添加 watcher** 页面会给出示例（OSPF 为 Cisco IOS-XR，IS-IS 为 Juniper
Junos）。在 IOS-XR 上：

```text
router ospf 1
 distribute link-state
!
router bgp <router-as>
 address-family link-state link-state
 !
 neighbor <watcher-host-ip>
  remote-as <watcher-as>
  ! 对于 eBGP：ebgp-multihop 255
  address-family link-state link-state
```

## 3. 验证 BGP-LS 会话 { #3-verify-the-bgp-ls-session }

Watcher 会打印

```text
BGP-LS session with <router> established
```

收集完路由器导出的内容后即出现拓扑，并且在**监控**页面上 Watcher 变为
**已连接**。如果没有出现该行，请在路由器上检查该邻居在 link-state 地址族中是否
处于 up 状态，以及 TCP 179 是否开放。

## 通过 BGP-LS 的流量工程

BGP-LS 携带 TE 链路属性：管理组/颜色、最大带宽和可预留带宽、未预留带宽以及
TE 默认度量
（[RFC 9552 第 5.3.2 节](https://datatracker.ietf.org/doc/html/rfc9552#section-5.3.2)）。
参见[流量工程](../analysis/traffic-engineering.md)。

## BGP-LS 与 GRE 对比

| | GRE | BGP-LS |
| --- | --- | --- |
| 需要隧道 | ✅ GRE | ❌ |
| IGP 邻接关系 | ✅ | ❌ |
| 路由器功能要求 | GRE + OSPF/IS-IS | BGP-LS 导出 |
| Watcher 能看到的内容 | 其邻接所在的区域或级别 | 路由器导出的内容 |

[:octicons-arrow-right-24: 与 GRE 对比](gre.md)

对于 Topolograph 2.x（Watcher 3.x），请按照
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) 或
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md) 的
README 操作。

---

**下一步：**看看 Watcher 如何处理这些数据 →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
