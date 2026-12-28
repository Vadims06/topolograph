---
description: 向 Topolograph 导入 OSPF 或 IS-IS 链路状态数据库的四种方式：文本文件，或通过 GRE、Pure L2 (macvlan)、BGP-LS 接入的 Watcher，并附对比。
---

# 获取拓扑数据

Topolograph 的一切都始于您的链路状态数据库（LSDB）。有四种方式可以导入它——
选择与您希望的参与程度相匹配的方式。

```mermaid
flowchart LR
    subgraph Network
      R[路由器<br/>OSPF / IS-IS]
    end
    R -->|copy/paste<br/>show ... database| F[文本文件]
    R -->|OSPF/IS-IS 邻接关系<br/>通过 GRE| W1[Watcher]
    R -->|OSPF/IS-IS 邻接关系<br/>位于 L2 网段| W3[Watcher]
    R -->|BGP-LS 会话| W2[Watcher]
    F --> T[Topolograph]
    W1 --> T
    W3 --> T
    W2 --> T
```

## 选择一种方式

<div class="grid cards" markdown>

-   :material-file-document-outline:{ .lg .middle } __上传文本文件__

    ---

    从**一台**路由器复制 `show ... database` 的输出并上传。无需部署任何东西，也不会触碰网络。

    **最适合：** 审计、临时分析、离线假设场景规划。

    [:octicons-arrow-right-24: 上传文本文件](text-file.md)

-   :material-tunnel:{ .lg .middle } __GRE 会话__

    ---

    Watcher 通过 **GRE 隧道** 建立 OSPF/IS-IS 邻接关系，并实时转发链路状态变化。
    适用于任何能够建立 GRE 隧道的路由器。

    **最适合：** 对现有网络进行持续监控。

    [:octicons-arrow-right-24: GRE 会话](gre.md)

-   :material-ethernet:{ .lg .middle } __Pure L2 (macvlan) 会话__

    ---

    Watcher 以第二个 MAC 地址接入主机的现有接口，并在该网段建立 OSPF/IS-IS 邻接关系。
    **无需隧道。**

    [:octicons-arrow-right-24: Pure L2 (macvlan)](#pure-l2-macvlan)

-   :material-transit-connection-variant:{ .lg .middle } __BGP-LS 会话__

    ---

    路由器通过 **BGP-LS** 将其 OSPF/IS-IS 拓扑导出给 Watcher。
    **无需隧道，无需 IGP 邻接。**

    **最适合：** 已经支持 BGP-LS 的路由器。

    [:octicons-arrow-right-24: BGP-LS 会话](bgp-ls.md)

</div>

## 一览对比

| | 文本文件 | GRE 会话 | Pure L2 会话 | BGP-LS 会话 |
| --- | --- | --- | --- | --- |
| 实时更新 | ❌ 仅快照 | ✅ | ✅ | ✅ |
| 部署 Watcher | ❌ | ✅ | ✅ | ✅ |
| 需要隧道 | — | ✅ GRE | ❌ | ❌ |
| 路由器配置 | 无 | GRE 隧道 + OSPF/IS-IS | 接口上配置 point-to-point OSPF/IS-IS | BGP-LS 导出 |
| 携带 TE 属性 | ✅（opaque LSA） | ✅ | ✅ | ✅ |
| 适合监控/告警 | ❌ | ✅ | ✅ | ✅ |

!!! tip "程序化上传"
    以上所有方式都会将拓扑快照存入同一位置。您也可以通过
    [REST API 和 Python SDK](../automation/python-sdk.md) 推送 LSDB 文本——
    甚至可以自动通过 SSH 从设备上采集数据。

## Pure L2 (macvlan) { #pure-l2-macvlan }

- **Watcher 主机：**位于路由器 L2 网段内的一个接口，例如 `ens192` 或 VLAN 接口
  `ens192.100`，以及 `macvlan` 内核模块。每个父接口一个 Watcher。
- **交换机或虚拟化平台：**端口必须接受 Watcher 的第二个 MAC 地址（VMware 上为
  混杂模式或 forged transmits）。
- **路由器：**该网段中接口的网络类型为点对点
  （[RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)）：
  `ip ospf network point-to-point` 或 `isis network point-to-point`，并且 MTU
  与 Watcher 一侧相同。

在**监控**页面添加 Watcher，选择 **Pure L2 (macvlan)**，并使用页面显示的路由器
示例。此模式下通告过滤器始终开启。

## 那监控呢？

GRE、Pure L2 和 BGP-LS 会话由 **OSPF Watcher** 和 **IS-IS Watcher** 运行。
Watcher 为图提供数据，并将每一次变化记录为可搜索并可接收告警的事件，参见
[实时监控](../monitoring/index.md)。
