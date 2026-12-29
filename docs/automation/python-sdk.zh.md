---
description: "Topolograph Python SDK：从 PyPI 安装，上传并查询拓扑图，计算路径与故障反应，读取事件，通过 SSH 收集 LSDB，并使用 topo CLI。"
---

# Python SDK

**Topolograph Python SDK** 是用 Python 编写的 Topolograph REST API 客户端——此外还内置了从设备采集
LSDB 的 **SSH 采集器**，以及基于其构建的 `topo` **CLI**。

[:simple-pypi: PyPI 上的 topolograph-sdk](https://pypi.org/project/topolograph-sdk/){ .md-button }
[:simple-github: vadims06/topolograph-sdk](https://github.com/Vadims06/topolograph-sdk){ .md-button }

## 安装

```bash
pip install topolograph-sdk
```

!!! info "版本"
    示例适用于 SDK 1.1 和 Topolograph 3（自托管或 topolograph.com）。

## 连接

```python
from topolograph import Topolograph

topo = Topolograph(
    url="http://localhost:8080",
    token="your-api-token",   # 或设置 TOPOLOGRAPH_TOKEN
)

graph = topo.graphs.get(latest=True)
print(graph.graph_time, graph.protocols, graph.hosts['count'])
print(graph.status()['status'])
```

!!! info "身份验证（按优先级排序）"
    1. **Token** 参数：`Topolograph(url=..., token=...)`
    2. **环境变量**：`export TOPOLOGRAPH_TOKEN=...`

    在界面中创建令牌：**设置**中的 **API 令牌**标签页，点击**创建令牌**。
    `username` 和 `password` 仍然可用，但已弃用。

## 通过 SSH 采集拓扑数据

该 SDK 可以登录到您的设备，运行相应厂商的 LSDB 命令，并将原始输出返回给您——随时可以上传。各厂商的具体命令列在[支持的厂商](../reference/supported-vendors.md)页面。

```python
from topolograph import TopologyCollector

collector = TopologyCollector("inventory.yaml")
result = collector.collect()

graph = topo.uploader.upload_raw(
    lsdb_text=result.raw_lsdb_text,
    vendor="FRR",
    protocol="isis",
)
```

### 清单文件格式

```yaml
router1:
  hostname: 172.20.20.2
  username: admin
  password: admin
  vendor: frr
  protocol: isis
  port: 22

router2:
  hostname: 172.20.20.3
  username: admin
  password: admin
  vendor: cisco
  protocol: ospf
```

每台主机必须包含：`hostname`、`username`、`password`、`vendor` 以及 `protocol`（`ospf` / `isis`）。
`port` 是可选项（默认为 22）。对于 OSPF，`vendor` 可以是[支持的厂商](../reference/supported-vendors.md)中
标记了 SDK SSH 驱动的任一厂商，使用小写（`cisco_nxos`、`allied_telesis`、`paloalto`）。
对于 IS-IS：`cisco`、`juniper`、`frr`、`nokia`、`huawei`。项目中附带了一个示例文件
`inventory.yaml.example`。

## 处理图

```python
graphs = topo.graphs.list(protocol="ospf")
graph = topo.graphs.get_by_time("2024-01-15T10:30:00Z")

for node in graph.nodes.all():
    print(node['display_name'], node['node_id'])

graph.networks.find_by_ip("10.10.10.1")
graph.networks.find_by_node("1.1.1.1")
graph.networks.find_by_network("10.10.10.0/24")
```

## 计算路径

```python
# 节点之间的最短路径
path = graph.paths.shortest("1.1.1.1", "2.2.2.2")
print(path.cost)
# 最多列出 100 条等价路径；这里是总数
print(path.raw.get("paths_count"))
for p in path.paths:
    print(" -> ".join(n["display_name"] for n in p["nodes"]))

# IP/网络之间
graph.paths.shortest_network("192.168.1.1", "192.168.2.1")

# 备份路径：使一条链路故障后重新计算
link = graph.edges_list(src_node="1.1.1.1", dst_node="3.3.3.3")["items"][0]
answer = graph.paths.what_if(failed_edges=[link["edge_key"]],
                             src_node="1.1.1.1", dst_node="2.2.2.2")
for p in answer["result"]["paths_after"]:
    print(" -> ".join(n["display_name"] for n in p["nodes"]))
```

## 故障时的网络反应

测试场景：在 7 台路由器的拓扑中关闭节点 `10.1.1.2` 和 `10.1.1.4`。

![7 台路由器的测试拓扑](../static/ui/seven-routers-two-failed.png)

该测试回答以下问题：

* 某条链路是否会过载？
* 网络可达性是否会被破坏，某些节点是否会被隔离？

**REST API：**

```python
import requests
from pprint import pprint as pp
r = requests.post('http://<topolograph-host>/api/graph/<graph_time>/analyse/what-if',
                  headers={'Authorization': 'Bearer <token>'},
                  json={"failed_nodes": ["10.1.1.2", "10.1.1.4"]})
pp(r.json())
```

响应：

```python
{'pagination': {'page': 1, 'per_page': 50, 'total': 0, 'total_pages': 0},
 'result': {'connected': False,
            'links': [],
            'links_total': {'increase': 0, 'decrease': 2},
            'subgraphs': [[{'type': 'node', 'node_id': '10.1.1.1', 'display_name': '10.1.1.1', ...},
                           {'node_id': '10.1.1.3', ...}],
                          [{'node_id': '10.1.123.23', ...},
                           {'node_id': '10.1.123.24', ...}],
                          [{'node_id': '192.168.100.100', ...}]]}}
```

`result.links` 列出获得的最短路径比之前更多的链路。此例中没有这样的链路，而有两条
链路获得的路径更少：添加 `?change=decrease` 可列出它们。

**SDK：**

```python
graph = topo.graphs.get_by_time("25Nov2021_08h20m45s_7_hosts")

reaction = graph.paths.what_if(failed_nodes=["10.1.1.2", "10.1.1.4"])

print(f"Graph still connected: {reaction['result']['connected']}")
print(f"Disjointed node groups: {reaction['result']['subgraphs']}")
print(f"Links with more and fewer paths: {reaction['result']['links_total']}")

losing = graph.paths.what_if(failed_nodes=["10.1.1.2", "10.1.1.4"], change="decrease")
for link in losing['result']['links']:
    print(link['edge_key'], link['paths_before'], link['paths_after'])
```

## 读取事件

事件存在于 Watcher 图中。在自托管服务器上，收集事件需要
[激活码](../getting-started/activation.md)。

```python
for e in graph.events.networks(last_minutes=60)['items']:
    print(e.event_object, e.event_status)

adj = graph.events.adjacency(
    start_time="2024-01-15T10:00:00Z",
    end_time="2024-01-15T11:00:00Z",
)

# 按发生变化的链路或前缀，up/down 与开销变化分开：次数和起止时间
for item in graph.events.summary(last_minutes=60)['items']:
    print(item['event_object'], item['event_status'], item['count'])
```

参见[事件、摘要与状态](../monitoring/events-timeline.md)。

## 按 TE 属性过滤链路

```python
graph.edges_list(temetric__gte=100)
graph.edges_list(unreserved_bw_0__lt=1e9)
graph.edges_list(src_node="1.1.1.1", dst_node="2.2.2.2", max_link_bw__gt=1e10)
```

属性列表和操作符请参阅 [流量工程](../analysis/traffic-engineering.md)。

## MPLS TE 隧道

读取图上已声明隧道的 CSPF 放置结果：

```python
graph.lsps_list()                                    # 所有隧道路径
graph.lsps_list(status="unplaced")                   # 仅放置失败的路径
graph.lsps_list(via_node="10.10.10.2")               # 经过某节点的路径
graph.lsps_list(via_edge="10.10.10.1,10.10.10.2")    # 经过某链路的路径
graph.lsps_list(include_path=True)                   # 附加展开后的节点路径

graph.lsp("TUN_R1_R3")                               # 单条隧道，始终包含路径
```

每条路径都带有 `placed`、`cost`，以及——当放置失败时——`reason`、`reason_code` 和
`binding_constraints`。`reason_code` 区分了两类需要不同修复方式的失败：`disconnected`
表示即使解除所有约束也不存在路径（需要修复拓扑），而 `constraints_unsatisfiable` 表示路径存在，
但请求过于严格——需要放宽 `binding_constraints` 中列出的约束（`bandwidth`、`affinity`、
`srlg`）。如果列出了多个约束条目，说明它们只有组合在一起时才会造成阻塞。

使用 `via_edge_key` 而不是 `via_edge`，可以精确锁定并行/ECMP 链路中的某一条；该键值可通过
`graph.edges_list(include=["edge_key"])` 获取。

管理隧道。在自托管服务器上，添加或修改隧道需要
[激活码](../getting-started/activation.md)，适用于所有图，包括 YAML 图；读取和删除
已存储的隧道不需要激活码：

```python
graph.add_lsp({"name": "TUN_R1_R3", "src": "10.10.10.1", "dst": "10.10.10.3",
               "bandwidth": "2G"})
graph.update_lsp("TUN_R1_R3", bandwidth="5G")
graph.delete_lsp("TUN_R1_R3")
graph.delete_lsps()                                  # 图上的所有隧道
```

检查是否存在满足约束条件的路径，而无需创建隧道——该检查会考虑已放置隧道占用的带宽：

```python
graph.cspf_path("10.10.10.1", "10.10.10.7",
                bandwidth="5G",
                metric_type="te",
                admin_exclude_any=["red"],
                srlg_exclude=[1001],
                setup_priority=0)
# {'cost': 42, 'paths': [...], 'reason': '', ...}
```

普通的最短路径会忽略隧道，就像未启用 autoroute 时真实的 IP 转发一样。传入 `with_lsps=True`
可以让路径通过 `autoroute` 隧道进行路由：

```python
graph.paths.shortest("10.10.10.1", "10.10.10.4", with_lsps=True)
```

在计入所有已放置隧道之后，某条链路还剩余多少 TE 带宽：

```python
graph.edges_list(include=["lsp_left_bw"])
```

YAML 键参考和 CSPF 放置规则请参阅 [MPLS TE 隧道](../analysis/mpls-te-tunnels.md)。

## `topo` CLI

该 SDK 会安装一个 `topo` 命令：

```bash
# 图
topo graphs --list
topo graphs --latest
topo graphs --list --protocol ospf --watcher production-watcher

# 采集并上传
topo ingest inventory.yaml --protocol isis
topo ingest inventory.yaml --output lsdb.txt
topo ingest inventory.yaml --upload --url http://localhost:8080

# 路径
topo path --src 1.1.1.1 --dst 2.2.2.2
topo path --src 192.168.1.1 --dst 192.168.2.1 --network
topo path --src 1.1.1.1 --dst 2.2.2.2 --graph-time "2024-01-15T10:30:00Z"

# 上传已有的 LSDB 文件
topo upload --file lsdb.txt --vendor FRR --protocol isis
topo upload --file lsdb.txt --vendor Cisco --protocol ospf --watcher prod-watcher
```

## 错误处理

```python
from topolograph.exceptions import (
    AuthenticationError, NotFoundError, ValidationError, APIError,
)

try:
    graph = topo.graphs.get_by_time("invalid-time")
except NotFoundError:
    ...
except AuthenticationError:
    ...
except APIError as e:
    print(f"API error: {e}")
```

---

**相关内容：** [获取拓扑数据](../ingestion/index.md) ·
[MCP Server](mcp-server.md)
