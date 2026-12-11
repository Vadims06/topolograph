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
| Huawei | 能力、locator、End SID、End.X | Adj-SID |
| ZTE | 能力、locator、End SID、End.X | |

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

列表在最低的、且路径上每台路由器都有 locator 的拓扑中构建。若所需的 SID 未通告，列表为空（`null`）；
若某一跳存在多条等价并行链路，严格列表同样为空。

公共 API 以 `sid_lists` 返回它们，每条路径一项。每个 SID 还带有其行为及所属路由器，下面已省略：

```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://topolograph.com/api/graph/<graph_time>/path/router1/router6
```

```json
{
  "spt_path_nodes_name_as_ll_in_ll": [["router1", "router3", "router6"]],
  "cost": 20,
  "sid_lists": [{
    "mt_id": 2,
    "minimal": [{"sid": "fc00:0:6::"}],
    "strict": [
      {"sid": "fc00:0:1:1::"},
      {"sid": "fc00:0:3:4::"},
      {"sid": "fc00:0:6::"}
    ]
  }]
}
```

使用 [Python SDK](../automation/python-sdk.md)（0.6.0 或更高版本）：

```python
path = graph.paths.shortest("router1", "router6")
for sid_list in path.sid_lists or []:
    print([sid["sid"] for sid in sid_list["minimal"] or []])
```

## SR 路径类型 { #sr-path-type }

需要 Topolograph 3.0.24 或更高版本。在带有 SRv6 的图上，**路径** 中会出现
**SR** 路径类型。**起点** 是头端路由器，即压入报头的路由器。

- **起点 + 终点**：IGP 最短路径及其 SID 列表。路径卡片显示报头大小；
  **SRv6 头** 表格每个 SID 一行：承载它的报头地址、它的行为以及它引导的段。
  表格可在最小列表和严格列表之间切换，压缩或不压缩。
- **起点 + SID 列表**：Topolograph 按路由器转发的方式遍历该列表，并画出报文的
  去向。填写了 **终点** 时，还会检查列表是否在那里结束。

![从 r1 到 r8 的 SR 路径类型，表格中为压缩的 SRv6 报头](../static/ui/sr-path-type.png)

### 压缩的 SID 列表（NEXT-CSID） { #compressed-sid-lists }

使用 NEXT-CSID（RFC 9800，uSID：`uN`、`uA`）时，共享同一 locator 块的多个 SID
可以放进一个 128 位地址：每个 SID 只占块之后的节点位和功能位。7 跳的 8 个 SID
严格列表可以压缩成 4 个地址：

| | 地址数 | SRH |
| --- | --- | --- |
| 不压缩 | 8 | 136 B |
| 压缩 | 4 | 72 B |

SRH 每个地址 8 + 16 B；只有一个地址时不需要 SRH。属于其他块、带参数位或没有
NEXT-CSID 行为的 SID 保留自己的地址。

在 API 中，每个 `sid_lists` 条目都有 `compressed`：每个地址一项，以及它承载的
SID：

```json
"compressed": {
  "strict": [
    {"sid": "fc00:0:1:e000:2:e001:3:e001",
     "sids": ["fc00:0:1:e000::", "fc00:0:2:e001::", "fc00:0:3:e001::"]}
  ]
}
```

### 遍历 SID 列表 { #walk-a-sid-list }

粘贴 SID 和压缩地址，用空格、逗号或换行分隔（最多 64 个）。每个地址与 locator、
节点和功能位匹配最长的 End 或 End.X SID 对应；NEXT-CSID SID 会把下一个前移。
SID 之间报文走该 SID 拓扑中的 IGP 最短路径，End.X SID 随后经过其链路。解封装
SID（End.DT4/DT6/DT46）在其路由器处结束遍历。

列表提前停止时会显示位置和原因：

| 原因 | 何时 |
| --- | --- |
| `unknown_sid` | 没有路由器通告下一个 SID |
| `unreachable` | 从报文所在位置无法到达下一个 SID 的路由器 |
| `not_an_address` | 某个条目不是 IPv6 地址 |
| `ends_before_to` | 列表结束在 **终点** 以外的路由器上 |

![在 r3 停止的 SID 列表：下一个 SID 没有路由器通告](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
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
