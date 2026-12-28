---
description: Topolograph MCP 服务器通过 Model Context Protocol 开放 Topolograph API，使 LLM 智能体可查询拓扑、事件与路径，并可用 Docker 运行。
---

# MCP Server

**Topolograph MCP Server** 通过 [Model Context Protocol](https://modelcontextprotocol.io/)
将 Topolograph API 暴露出来，因此 LLM 代理（Claude 及其他）可以用自然语言
实时查询拓扑、监控事件并计算路径——无需定制的 API 胶水代码。

[:simple-github: vadims06/topolograph-mcp-server](https://github.com/Vadims06/topolograph-mcp-server){ .md-button }

## 运行方式

MCP server **已捆绑在
[topolograph-docker](https://github.com/Vadims06/topolograph-docker)** 中——
这是将其作为完整技术栈一部分运行的最简单方式：

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
docker-compose pull
docker-compose up -d
```

它会在 `http://localhost:8000/mcp` 上启动，并自动连接到 Topolograph API。

### 独立运行

```bash
pip install -r requirements.txt
export TOPOLOGRAPH_API_BASE="https://your-topolograph-api-url"
export TOPOLOGRAPH_API_TOKEN="your-api-token"   # optional
python mcp-server.py
```

默认端点：`http://0.0.0.0:8000/mcp`。

## 可用工具

服务器默认只读。设置 `TOPOLOGRAPH_MCP_READ_ONLY=false` 后会增加修改数据的工具：
`upload_graph`、`add_lsp`、`update_lsp` 和 `delete_lsp`。

此列表适用于 topolograph.com。自托管的 2.73 镜像不支持全部工具。

| 工具 | 用途 |
| --- | --- |
| `get_all_graphs` | 列出可用的图，支持筛选 |
| `get_graph_by_time` | 按时间获取特定的图 |
| `get_network_by_graph_time` | 查询网络信息（按 IP、节点 ID 或掩码） |
| `get_graph_status` | 检查图的健康状况和连通性 |
| `get_network_events` | 获取网络 up/down 事件 |
| `get_adjacency_events` | 获取节点/主机和链路事件 |
| `get_events_summary` | 某一时间段内的变化，按链路或前缀汇总 |
| `get_nodes` | 查询图上的节点 |
| `get_edges` | 查询图上的链路 |
| `get_shortest_path` | 计算最短路径 |
| `get_path_tree` | 单台路由器的最短路径树 |
| `resolve_route` | 到目的地的路径，每个路由决策一行 |
| `get_what_if` | 预测链路或路由器故障以及开销变化的影响 |
| `get_cspf_path` | 按约束过滤的 (CSPF) 路径，不创建隧道 |
| `get_graph_analysis` | 全图报告：负载最高的链路、单点故障等 |
| `get_vrf_inventory` | 各路由器的 VRF |
| `list_vpns` | fabric 的 VNI 与 VRF，或某台路由器可见的 VPN |
| `get_routes` | MAC 或 IP 的位置，以及 VRF 或 VNI 的内容（BGP、EVPN） |
| `get_route_events` | 路由历史，包括 MAC 在 VTEP 之间的迁移 |
| `list_bgp_graphs` | 列出 BGP 图 |
| `get_bgp_graph` | 获取单个 BGP 图 |
| `list_bgp_nodes` | 图中的 BGP 路由器 |
| `list_bgp_sessions` | BGP 对等会话 |
| `search_bgp_routes` | 搜索 BGP 路由 |
| `get_bgp_node_route_summary` | 单台 BGP 路由器的路由统计 |
| `get_bgp_route_state` | 指定时刻的 BGP 路由 |
| `compare_bgp_routes` | 比较两个时刻之间的 BGP 路由 |
| `get_bgp_events` | BGP 事件：会话 up/down 和路由变化 |
| `list_bgp_bindings` | 与 BGP 图绑定的 IGP 图 |
| `get_bgp_binding` | 获取一条 BGP 与 IGP 的绑定 |
| `get_lsps` | 列出 MPLS TE LSP 隧道及其 CSPF 放置结果 |
| `add_lsp` | 向图中添加 MPLS TE LSP 隧道 |
| `update_lsp` | 更新或重命名 MPLS TE LSP 隧道 |
| `delete_lsp` | 删除一条或图上全部 LSP 隧道 |
| `upload_graph` | 上传一个新的图 |

## 它能带来什么

将这些工具接入一个代理后，您就可以提出诸如*"现在哪些图是连通的？"*、
*"这两个 IP 之间的路由是什么？"*，或*"上一次拓扑事件之后发生了什么变化？"*
这样的问题，并获得基于您真实 IGP 的答案——这正是 [AI Agent](ai-agent.md)
所构建的基础。

---

**相关内容：** [AI Agent](ai-agent.md) · [Python SDK](python-sdk.md) ·
[使用 Docker 快速开始](../getting-started/quickstart-docker.md)
