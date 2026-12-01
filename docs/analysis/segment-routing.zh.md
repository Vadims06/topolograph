# Segment Routing (SR)

Topolograph 从上传的 LSDB 中读取 IS-IS Segment Routing：**SRv6**
（RFC 9352）和 **SR-MPLS**（RFC 8667）。它显示每台路由器和每条链路通告的 SID，并构建路径的
SRv6 SID 列表。需要 Topolograph 3.0.23 或更高版本。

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
| FRRouting | 能力、locator、End SID、End.X、LAN End.X | SRGB、SRLB、算法、Node MSD、Prefix-SID、Adj-SID、LAN Adj-SID |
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
