---
description: "自动化 Topolograph 的方式：Python SDK 与 topo CLI、面向 LLM 智能体的 MCP 服务器、自然语言 AI 智能体以及 REST API。"
---

# 自动化与 API

您在 Topolograph 界面中能做的一切，都可以通过编程方式完成。选择适合您工作流程的接口：

<div class="grid cards" markdown>

-   :material-language-python:{ .lg .middle } __Python SDK__

    ---

    Python REST API 客户端、基于 SSH 的 LSDB 采集器（Nornir），以及 `topo` CLI。

    [:octicons-arrow-right-24: Python SDK](python-sdk.md)

-   :material-server-network:{ .lg .middle } __MCP Server__

    ---

    通过 Model Context Protocol，将 Topolograph API 暴露给 LLM 代理。

    [:octicons-arrow-right-24: MCP Server](mcp-server.md)

-   :material-robot-happy-outline:{ .lg .middle } __AI Agent__

    ---

    一个自然语言助手，可以回答有关您实时网络的问题。

    [:octicons-arrow-right-24: AI Agent](ai-agent.md)

</div>

## 底层的 REST API

以上所有功能都构建在 Topolograph 的 REST API 之上。完整的交互式模式（schema）位于您实例上的
**`/api/ui/`**（对于托管服务，参见
[topolograph.com/api/ui](https://topolograph.com/api/ui/)）。

### API 令牌

打开**设置**中的 **API 令牌**标签页，点击**创建令牌**。令牌值只显示一次。每个请求都需要携带它：

```python
headers = {'Authorization': 'Bearer <token>'}
```

使用邮箱和密码登录 API 的方式已弃用，并将在下一个版本中移除。

### 上传图

```python
import requests
from pprint import pprint as pp

headers = {'Authorization': 'Bearer <token>'}
with open('lsdb_output.txt') as f:
    lsdb_output = f.read()
r = requests.post('https://topolograph.com/api/graph', headers=headers,
                  json={'lsdb_output': lsdb_output, 'vendor_device': 'Quagga', 'igp_protocol': 'ospf'})
pp(r.json())
```

`igp_protocol` 为 `ospf` 或 `isis`。响应包含：

* 与之前上传的图的差异
* 节点和网络的数量，分有备份和无备份两类
* 检查结果（例如是否存在非对称链路）

下例中一条链路的开销发生了变化，一个网络被另一个网络替换：

```python
{'areas': ['0.0.0.1'],
 'diff': {'compared_with_graph_time': '28Dec2026_17h39m45s_7_hosts',
          'graphs_diff': {'links': [{'type': 'link',
                                     'edge_key': '10.1.1.2|10.1.1.4|ip:10.1.24.2',
                                     'src': {'type': 'node', 'node_id': '10.1.1.2', 'display_name': '10.1.1.2',
                                             'router_id': '10.1.1.2', 'systemid': None},
                                     'dst': {'type': 'node', 'node_id': '10.1.1.4', ...},
                                     'cost': 25,
                                     'old_cost': 10,
                                     'link_status': 'changed',
                                     ...}],
                          'new_nodes': [],
                          'old_nodes': []},
          'networks_diff': {'new_subnets': [{'type': 'network', 'prefix': '192.1.214.0/24',
                                             'advertised_by': [{'type': 'node', 'node_id': '10.1.1.2', ...}]}],
                            'old_subnets': [{'type': 'network', 'prefix': '192.1.213.0/24',
                                             'advertised_by': [{'type': 'node', 'node_id': '10.1.1.2', ...}]}]}},
 'graph_time': '28Dec2026_17h39m57s_7_hosts',
 'hosts': {'count': 7},
 'networks': {'backuped': 4, 'count': 20, 'notbackuped': 16},
 'reports': {'asym_edges_pass_status': False},
 'timestamp': '2026-12-28T17:39:57.663Z',
 ...}
```

### 最短路径

`GET /api/graph/{graph_time}/path/{node_a}/{node_b}` 返回路径开销、等价路径以及没有
备份的链路（如果这类链路故障，两个节点之间的连通性就会丢失）。节点可以用路由器
ID、主机名或 IS-IS System ID 指定。

```python
graph = 'https://topolograph.com/api/graph/<graph_time>'
r = requests.get(f'{graph}/path/192.168.100.100/10.1.123.23', headers=headers)
```

响应：

```python
r.json()
{'from': {'type': 'node', 'node_id': '192.168.100.100', 'display_name': '192.168.100.100',
          'router_id': '192.168.100.100', 'systemid': None},
 'to': {'type': 'node', 'node_id': '10.1.123.23', ...},
 'cost': 30,
 'paths_count': 1,
 'paths': [{'cost': 30,
            'nodes': [{'node_id': '192.168.100.100', ...}, {'node_id': '10.1.1.4', ...},
                      {'node_id': '10.1.1.2', ...}, {'node_id': '10.1.123.23', ...}],
            'links': [{'type': 'link',
                       'edge_key': '192.168.100.100|10.1.1.4|ip:172.17.0.100',
                       'src': {...}, 'dst': {...},
                       'local_ip_address': '172.17.0.100',
                       'remote_ip_address': '172.17.0.1',
                       'cost': 10},
                      ...]}],
 'links_without_backup': [{'edge_key': '192.168.100.100|10.1.1.4|ip:172.17.0.100', ...}]}
```

`paths` 最多包含 100 条等价路径；`paths_count` 是总数。经过隧道的路径只计算一条，
因此没有该字段。

![图上的最短路径](../static/ui/seven-routers-paths.png)

### 备份路径

`POST /api/graph/{graph_time}/analyse/what-if` 显示链路或路由器故障时网络的反应。
带上 `from` 和 `to` 时，还会列出变化前后两者之间的路径。链路用其 `edge_key` 指定；
可以向链路列表查询它：

```python
r = requests.get(f'{graph}/edges', headers=headers,
                 params={'src_node': '10.1.1.4', 'dst_node': '10.1.1.2', 'include': 'edge_key'})
edge_key = r.json()['items'][0]['edge_key']   # '10.1.1.4|10.1.1.2|ip:10.1.24.4'

r = requests.post(f'{graph}/analyse/what-if', headers=headers,
                  json={'from': '192.168.100.100', 'to': '10.1.123.23', 'failed_edges': [edge_key]})
```

故障链路在两个方向上都失效；相同路由器之间的并行链路保持可用。`failed_nodes`
使路由器失效，`changed_costs` 为链路的一个方向设置新开销。

响应：

```python
r.json()
{'result': {'connected': True,
            'subgraphs': [],
            'from': {'node_id': '192.168.100.100', ...},
            'to': {'node_id': '10.1.123.23', ...},
            'paths_before': [{'cost': 30, 'nodes': [...], 'links': [...]}],
            'paths_before_count': 1,
            'paths_after': [{'cost': 40,
                             'nodes': [{'node_id': '192.168.100.100', ...}, {'node_id': '10.1.1.4', ...},
                                       {'node_id': '10.1.1.3', ...}, {'node_id': '10.1.1.2', ...},
                                       {'node_id': '10.1.123.23', ...}],
                             'links': [...]}],
            'paths_after_count': 1,
            'links_total': {'increase': 6, 'decrease': 2},
            'links': [{'edge_key': '10.1.1.2|10.1.1.3|ip:10.1.23.2',
                       'paths_before': 4.5,
                       'paths_after': 12.0,
                       ...},
                      ...]},
 'pagination': {'page': 1, 'per_page': 50, 'total': 6, 'total_pages': 1}}
```

`result.links` 列出承载的最短路径比之前更多的链路，变化最大的在前。添加
`?change=decrease` 可列出承载更少的链路。

![图上的备份路径](../static/ui/seven-routers-backup.png)

### 网络之间的最短路径

`GET /api/graph/{graph_time}/path/network` 接受 IP 地址和 IP 网络。示例：
`192.1.113.99` 与 `192.1.213.0/24` 之间的路径。

```python
r = requests.get(f'{graph}/path/network', headers=headers,
                 params={'src_ip_or_network': '192.1.113.99', 'dst_ip_or_network': '192.1.213.0/24'})
```

响应：

```python
r.json()
{'from': {'type': 'network', 'prefix': '192.1.113.99/32'},
 'to': {'type': 'network', 'prefix': '192.1.213.0/24'},
 'cost': 20,
 'paths_count': 2,
 'paths': [{'cost': 20,
            'matched': {'type': 'network', 'prefix': '192.1.213.0/24'},
            'nodes': [{'node_id': '10.1.1.1', ...}, {'node_id': '10.1.1.4', ...}, {'node_id': '10.1.1.2', ...}],
            'links': [...]},
           {'cost': 20,
            'matched': {'type': 'network', 'prefix': '192.1.213.0/24'},
            'nodes': [{'node_id': '10.1.1.1', ...}, {'node_id': '10.1.1.3', ...}, {'node_id': '10.1.1.2', ...}],
            'links': [...]}],
 'links_without_backup': []}
```

`matched` 是路由所遵循的通告前缀。

![网络之间的最短路径](../static/ui/seven-routers-networks.png)

如果不只是一次性调用，[Python SDK](python-sdk.md) 为相同的端点提供了更加友好的接口。

!!! tip "为 LLM 而设计"
    Topolograph 的数据模型可以清晰地映射到自然语言问题，这正是 [MCP Server](mcp-server.md) 和
    [AI Agent](ai-agent.md) 存在的原因——直接问“这两个 IP 之间的路径是什么？”，而不必编写 API 调用。
