---
description: 从 LSDB 读取 IS-IS Segment Routing：SRv6 定位符、End.X 与 End.DT4/DT6/DT46 SID（RFC 9352）、SR-MPLS（RFC 8667）以及路径的 SRv6 SID 列表。
---

# Segment Routing (SR)

Topolograph 从上传的 LSDB 中读取 IS-IS Segment Routing：**SRv6**
（RFC 9352）和 **SR-MPLS**（RFC 8667）。它显示每台路由器和每条链路通告的 SID，并构建路径的
SRv6 SID 列表。需要 Topolograph 3.0.23 或更高版本。

!!! tip "使用说明"
    [SRv6 使用说明](https://topolograph.com/zh/docs/rb-srv6)：在 containerlab 实验环境中每次只做一项变更，并在 Topolograph 中验证。

!!! tip "在演示中试用"
    首次访问时打开的演示包含一个带 SRv6 的 IS-IS 图：locator、End.X SID 和
    End.DT4/DT6/DT46 服务 SID。

## Topolograph 解析的内容 { #what-topolograph-reads }

| 元素 | 所属对象 | API 名称 | 定义于 |
| --- | --- | --- | --- |
| SR 能力：SRGB、SRLB、算法、Node MSD | 节点，按层级 | `router_capabilities` | RFC 8667 §3, RFC 8491 |
| SRv6 能力（O 标志） | 节点，按层级 | `router_capabilities` | RFC 9352 §2 |
| 带 End SID 的 SRv6 locator（End、End.DT4、End.DT6、End.DT46） | 节点，按层级和拓扑 | `srv6_locators` | RFC 9352 §7, RFC 8986 |
| SRv6 End.X 和 LAN End.X SID | 链路，按层级 | `srv6_end_x` | RFC 9352 §8 |
| Adj-SID 和 LAN Adj-SID | 链路，按层级 | `adj_sids` | RFC 8667 §2.2 |
| Prefix-SID | 网络 | `prefix_sids` | RFC 8667 §2.1 |

每个 SID 都带有其通告所在的拓扑（`mt_id`，RFC 5120）。

## 按厂商 { #sr-by-vendor }

使用各厂商常用的 IS-IS 命令即可，参见
[支持的厂商](../reference/supported-vendors.md#is-is)。

| 厂商 | SRv6 | SR-MPLS |
| --- | --- | --- |
| Cisco IOS XR | Locator（不输出 End SID） | |
| Nokia SR OS | | SRGB、算法、Node MSD、Prefix-SID、Adj-SID、LAN Adj-SID |
| FRRouting | 能力、locator、End SID、End.X、LAN End.X；NEXT-CSID uN、uA、uDT4/DT6/DT46（3.0.24） | SRGB、SRLB、算法、Node MSD、Prefix-SID、Adj-SID、LAN Adj-SID |
| Huawei | 能力、locator、End SID、End.X；REPLACE-CSID End.X（flavor COC） | Adj-SID |
| ZTE | 能力、locator、End SID、End.X；NEXT-CSID End SID | |

空单元格表示解析器目前尚未从该输出中读取相应内容。请分享 LSDB 样本以便添加支持。

## 在图中

- **路由器卡片**：**SRv6** 和 **Locators** 行列出 locator 和 End SID；服务 SID
  按行为分组（End.DT4、End.DT6、End.DT46）。
- **链路卡片**：**End.X** 行。
- **表格**：路由器表的 **Locator** 列和链路表的 **End.X SID** 列。
- 按 **SID** **搜索**，可找到其 locator 包含该 SID 的路由器，以及以它为 End.X 的链路。
- **MT 图层**显示每条链路所在的拓扑。仅存在于 IPv6 拓扑中的链路不会出现在标准拓扑的路径中。

SR-MPLS 的值（SRGB、Prefix-SID、Adj-SID）可通过 API 获取。

## 路径的 SRv6 SID 列表 { #srv6-sid-list }

当图中包含 SRv6 时，每条最短路径都会得到两种形式的 **SRv6 SID 列表**：

- **最小**：IGP 最短路径与该路径一致处用节点 SID，会偏离该路径处用 End.X SID。
- **严格**：每一跳的 End.X SID，然后是目的节点的节点 SID。

列表只在计算该路径所用的 IS-IS 拓扑（`mt_id`，
[RFC 5120](https://www.rfc-editor.org/rfc/rfc5120)）中读取；locator 及其 SID 属于
同一个拓扑（[RFC 9352 §5](https://www.rfc-editor.org/rfc/rfc9352#section-5)）。
如果网络的 SRv6 通告在 MT 2（IPv6 拓扑，
[RFC 5120 §7.5](https://www.rfc-editor.org/rfc/rfc5120#section-7.5)）中，不带
`mt_id` 请求的路径会在拓扑 0 中计算，其列表为 `null`：需要传入 `mt_id=2`。
所需的 SID 未通告时列表同样为 `null`；若某一跳存在多条等价并行链路，严格列表
也为 `null`。3.2.2 之前，列表取自路径上每台路由器都有 locator 的最低拓扑。

公共 API 在 `paths` 的每一项上以 `sid_list` 返回它们。每个 SID 还带有其行为及所属路由器，下面已省略：

```bash
curl -H "Authorization: Bearer <token>" \
  "https://topolograph.com/api/graph/<graph_time>/path/router1/router6?mt_id=2"
```

```json
{
  "cost": 20,
  "paths_count": 1,
  "paths": [{
    "cost": 20,
    "nodes": ["..."],
    "links": ["..."],
    "sid_list": {
      "mt_id": 2,
      "minimal": [{"sid": "fc00:0:6::"}],
      "strict": [
        {"sid": "fc00:0:1:1::"},
        {"sid": "fc00:0:3:4::"},
        {"sid": "fc00:0:6::"}
      ],
      "compressed": {"...": "see below"}
    }
  }],
  "...": "..."
}
```

使用 [Python SDK](../automation/python-sdk.md)（1.0.0 或更高版本，支持 `mt_id`）：

```python
path = graph.paths.shortest("router1", "router6", mt_id=2)
for p in path.paths:
    sid_list = p.get("sid_list") or {}
    print([sid["sid"] for sid in sid_list.get("minimal") or []])
```

## SR 路径类型 { #sr-path-type }

需要 Topolograph 3.0.24 或更高版本。在带有 SRv6 的图上，**路径** 中会出现
**SR** 路径类型。**起点** 是头端路由器，即压入报头的路由器。

- **起点 + 终点**：IGP 最短路径及其 SID 列表。路径卡片显示源路由器和报头的
  目的地址；**SRv6 头** 表格每个 SID 一行：承载它的报头地址、它的行为、压缩、
  flavor 以及它引导的段。表格可在最小列表和严格列表之间切换，压缩或不压缩。
- **起点 + SID 列表**：Topolograph 按路由器转发的方式遍历该列表，并画出报文的
  去向。填写了 **终点** 时，还会检查列表是否在那里结束。

![从 router1 到 router6 的 SR 路径类型，表格中为 SRv6 报头](../static/ui/sr-path-type.png)

### 压缩选择 { #compression-selector }

需要 Topolograph 3.2.2 或更高版本。SR 表单中有路径 SID 列表的 **Compression** 选择：

- **自动**：在路径上至少有一个 SID 提供的格式中，选条目最少的；并列时选
  NEXT-CSID，没有任何格式可用时不压缩。这是初始选择。
- **不压缩**、**NEXT-CSID**、**REPLACE-CSID**：就用该格式。

SID 列表输入框有内容时该选择不可用，因为这个列表按输入原样遍历。旁边的
**IS-IS 拓扑** 选择出现在有多个拓扑的图上，在 SR 类型中从最低的、且每台带
locator 的路由器都通告它的拓扑开始（演示中为 MT 2）。在 **SRv6 头** 表格中，
路径上没有 SID 提供的格式仍然可见，并带有点名该格式的提示。在 API 中，同一选择
是 `compression`（`auto`、`none`、`next`、`replace`）；实际使用的格式在
`compressed.compression` 中。

### SID 列表编排器 { #sid-list-composer }

需要 Topolograph 3.2.2 或更高版本。**IPv6 Destination 或 SID 列表** 输入框末尾的
**编排** 按钮用路由器和链路组装 SID 列表，而不必手工输入：

- 按名称选择 **路由器或链路**，或在图上点击路由器或链路：路由器添加其 End SID，
  链路添加其 End.X SID。
- 一个 **CSID sequence** 只有一种格式：**不压缩**、**NEXT-CSID** 或
  **REPLACE-CSID**，由第一个 SID 决定。其他格式放入新的序列（**+ CSID sequence**），
  或在清空本序列之后。
- 服务器把序列打包成 128 位地址。面板按 16 位一组画出每个地址，为每个 SID 占用
  的部分着色，并显示报头的 **Source Address**、**Destination Address**、
  **Segments Left** 和 **Last Entry**；SID 上的叉号将其移除。
- 头端路由器限制列表：它能向 SRH 添加的 SID 数量（Maximum H.Encaps，
  [RFC 9352 §4.3](https://www.rfc-editor.org/rfc/rfc9352#section-4.3)）和它接受的
  Segments Left（Maximum Segments Left，
  [RFC 9352 §4.1](https://www.rfc-editor.org/rfc/rfc9352#section-4.1)）。超出限制时
  面板会指出。没有 SID 的项，或无法放在下一条之前的 REPLACE-CSID SID，会阻止
  **构建路径**。

编排好的列表进入输入框，**构建路径** 按下文所述遍历它。

![SID 列表编排器：从 r2 出发的三个 CSID 序列](../static/ui/sr-composer.png)

### 压缩的 SID 列表（NEXT-CSID 与 REPLACE-CSID） { #compressed-sid-lists }

[RFC 9800](https://www.rfc-editor.org/rfc/rfc9800) 的两种 flavor 把同一 locator 块的
多个 SID 打包进更少的 128 位地址。

**NEXT-CSID**（[RFC 9800 §4.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.1)，
uSID：`uN`、`uA`）：共享同一 locator 块的多个 SID 可以放进一个地址：每个 SID 只占
块之后的节点位和功能位。7 跳的 8 个 SID 严格列表可以压缩成 4 个地址：

| | 地址数 | SRH |
| --- | --- | --- |
| 不压缩 | 8 | 136 B |
| 压缩 | 4 | 72 B |

这些大小按不带 TLV 的完整 SRH 计算：固定报头 8 B，每个地址 16 B
（[RFC 8754 §2](https://www.rfc-editor.org/rfc/rfc8754#section-2)）；只有一个地址时
不需要 SRH（[RFC 8754 §4.1](https://www.rfc-editor.org/rfc/rfc8754#section-4.1)）。
属于其他块、带参数位或没有 NEXT-CSID 行为的 SID 保留自己的地址。

**REPLACE-CSID**（3.2.2 或更高版本，
[RFC 9800 §4.2](https://www.rfc-editor.org/rfc/rfc9800#section-4.2)）：第一个地址是
第一个 CSID 的完整 SID，其参数携带当前 CSID 的索引。后面的地址是按 CSID 长度切成
若干位置的容器：序列的第二个 CSID 在第一个容器的最后一个位置，第三个在它之前，
依此类推。序列中除最后一个外，每个 SID 都带 REPLACE-CSID flavor，并且共用同一个
locator 块和压缩方案
（[RFC 9800 §6.4](https://www.rfc-editor.org/rfc/rfc9800#section-6.4)）。Topolograph
同样打包、编排并遍历 REPLACE-CSID 序列。

在 API 中，每个 `sid_list` 都有 `compressed`：实际使用的格式（`compression`）、
该路径可以采用的格式（`offered_formats`），以及每个列表中每个地址一项和它承载的
SID。格式无法表达某个列表时，该列表为 `null`：

```json
"compressed": {
  "compression": "next",
  "offered_formats": ["none", "next"],
  "minimal": [
    {"sid": "fc00:0:6::", "sids": [{"sid": "fc00:0:6::", "...": "..."}]}
  ],
  "strict": [
    {"sid": "fc00:0:1:1:3:4:6:0",
     "sids": [{"sid": "fc00:0:1:1::"}, {"sid": "fc00:0:3:4::"}, {"sid": "fc00:0:6::"}]}
  ]
}
```

### 遍历 SID 列表 { #walk-a-sid-list }

粘贴 SID 和压缩地址，用空格、逗号或换行分隔（最多 64 个）。每个地址与 locator、
节点和功能位匹配最长的 End 或 End.X SID 对应；NEXT-CSID SID 会把下一个前移。
SID 之间报文走该 SID 拓扑中的 IGP 最短路径，End.X SID 随后经过其链路。解封装
SID（End.DT4/DT6/DT46）在其路由器处结束遍历。

REPLACE-CSID SID 从下一个容器取下一个 CSID
（[RFC 9800 §4.2.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.2.1)）。
容器内值为 0 的 CSID 在该处结束 CSID 序列。新容器读取时不做这项检查（同一节的
R20 行），因此空的第一个位置会给出没有任何路由器拥有的目的地址，遍历以
`unknown_sid` 停止（3.2.2 或更高版本）。


列表提前停止时会显示位置和原因：

| 原因 | 何时 |
| --- | --- |
| `unknown_sid` | 没有路由器通告下一个 SID |
| `unreachable` | 从报文所在位置无法到达下一个 SID 的路由器 |
| `not_an_address` | 某个条目不是 IPv6 地址 |
| `ends_before_to` | 列表结束在 **终点** 以外的路由器上 |

![在 r3 停止的 SID 列表：下一个 SID 没有路由器通告](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  https://topolograph.com/api/graph/<graph_time>/srv6-path \
  -d '{"head": "r1", "to": "r8", "sid_list": "fc00:0:1:e000:2:e001:3:e001 fc00:0:7::"}'
```

使用 [Python SDK](../automation/python-sdk.md)：

```python
walk = graph.paths.srv6("r1", ["fc00:0:1:e000:2:e001:3:e001", "fc00:0:7::"], to="r8")
print(walk.cost, walk.failure)
```

MCP 的最短路径工具通过 `sid_list` 接收同样的列表。

### 压缩检查 { #compression-check }

在带有 SRv6 的图上，网络评分会增加 **SRv6 压缩** 检查。当某台路由器没有通告
压缩的 End SID、同一 locator 块的路由器通告了不同的 SID 结构，或者 NEXT-CSID
与 REPLACE-CSID 路由器混用时，检查不通过。

![网络评分中的 SRv6 压缩检查](../static/ui/sr-score.png)

## 卡片上的 SRv6 { #srv6-cards }

需要 Topolograph 3.2.2 或更高版本。

- **路由器卡片**：每个 **SRv6** 行（每个 IS-IS 级别一行）展开 locator 及其算法，
  然后是 **End SID** 列表。
- **链路卡片**：**SRv6 End.X SID** 行按方向分组（`router1 → router3`），涵盖所有
  并行链路，每组列出其 End.X SID。
- 每个 SID 都有复制按钮，并显示其行为、**Flavors**、**Compression**（NEXT-CSID 或
  REPLACE-CSID）和 **SID structure**：块、节点、功能和参数的位长
  （[RFC 9352 §9](https://www.rfc-editor.org/rfc/rfc9352#section-9)）。End.X SID
  还会加上只有链路才有的内容：方向有多个级别时的级别、并行链路时的接口地址、
  LAN 邻居，以及非 0 的拓扑。
- 比卡片能容纳的更长的列表以 **↓ 还有 N 项** 结尾，点击后打开包含其余内容的表格。

![路由器卡片：SRv6 定位符和 End SID](../static/ui/sr-router-card.png)

![链路卡片：两个方向的 End.X SID](../static/ui/sr-link-card.png)

## SR 事件 { #sr-events }

需要 Topolograph 3.2.2 或更高版本。IS-IS watcher 上报的 Segment Routing 事件构成
类别 **SR**，与邻接关系、度量、网络和路由器并列。只有所选时段内存在这类事件时，
才会出现它的筛选项。SR-MPLS 的变化（SR 能力、Prefix-SID、Adj-SID）也在其中；
SRv6 事件有子筛选 **Locator Up**、**Locator Down** 和 **End.X**。

SR 事件卡片列出 **时间**，locator 事件的 **路由器** 和 **Locator**，或 End.X 事件的
**链路**（`router1 → router3`）和 **End.X SID**，变化时的旧值和新值（**原值**、
**现值**），以及 **IS-IS 级别**。恢复的 locator 显示为良好，消失的显示为不良，其他
变化显示为警告。

## SRv6 高亮组 { #srv6-highlight }

需要 Topolograph 3.2.2 或更高版本。**高亮** 菜单中有 **SRv6 Compression** 一节。它
按 End SID 的格式给 **路由器 · End SID** 着色，按每个方向的 End.X SID 格式给
**有向链路 · End.X SID** 着色。某组中有路由器或链路时才会提供该组：

| 组 | 含义 |
| --- | --- |
| **两种格式** | 既有 NEXT-CSID 又有 REPLACE-CSID 的 SID |
| **仅 NEXT-CSID** | 仅 NEXT-CSID 的 SID |
| **仅 REPLACE-CSID** | 仅 REPLACE-CSID 的 SID |
| **无压缩** | 没有 CSID flavor 的 SID |

**两侧没有共同格式** 标出两个方向无法用同一种格式书写的链路。图例给出每台路由器和
每条链路所在的组，路由器的提示框列出其 End SID 的格式和 flavor。

![高亮：按 SRv6 压缩着色的路由器和链路](../static/ui/sr-highlight.png)
