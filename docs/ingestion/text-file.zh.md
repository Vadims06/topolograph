---
description: 以文本文件上传 OSPF 或 IS-IS LSDB：为何一台路由器就足够，需要执行哪些数据库命令，以及 ABR 如何呈现多个区域。
---

# 上传文本文件

将拓扑数据导入 Topolograph 最简单的方式：从**一台**路由器复制链路状态数据库，
保存到文本文件中并上传。无需代理，无需隧道，不会触碰实际运行中的网络。

![上传 LSDB 文本文件并构建最短路径](../static/ui/upload-lsdb.png)

## 为什么一台路由器就够了

OSPF 和 IS-IS 都是链路状态协议：区域/级别内的每台路由器都保存着该区域数据库的
**完全相同**的副本。Topolograph 仅凭这一份副本就能重建整个拓扑——因此您只需
从**一台**设备采集一次即可。

若要查看跨多个区域的网络，请从 **ABR**（Area Border Router，区域边界路由器）
采集输出：它保存着所连接的所有区域的 LSDB。

## 1. 采集数据库

运行适用于您平台的 LSA/LSP 数据库命令，并将输出保存为纯文本文件。各厂商的 OSPFv2、OSPFv3 和 IS-IS 命令请参阅
[支持的厂商](../reference/supported-vendors.md)。

您可以将 LSA 1 / 2 / 5 部分（OSPF）放入同一个文件——Topolograph 会将它们一并解析。

!!! tip "可选：借助 TE 数据获得更丰富的链路信息"
    对于 FRRouting 或 IP Infusion OcNOS OSPF，将 `show ip ospf database opaque-area` 追加到同一个文件中，
    即可包含链路带宽、TE 度量和管理组。没有它，图仍然可以构建。参见
    [流量工程](../analysis/traffic-engineering.md)。

## 2. 上传它

1. 打开 Topolograph（[本地安装](../getting-started/quickstart-docker.md)时为
   `http://localhost:8080/`）。
2. 打开**图**，点击 **+ 添加**，选择 **LSDB 输出**。
3. 选择匹配的**厂商**和**协议**（OSPF / IS-IS）。
4. 将文本文件拖入表单。
5. 可以添加**描述**（例如 `dc1-core, before R5 replacement`），便于以后找到该
   快照。
6. 点击**上传**。Topolograph 会解析数据库并渲染图。

![上传 LSDB 文本文件并构建最短路径](../static/ui/upload-lsdb.png)

结果是一个**快照**——采集时刻网络的一张定格图片。所有分析都是针对该快照运行的，
因此您在这里所做的任何尝试都不会影响生产环境。

## 3. 随时间比较状态

之后再上传一次新的采集数据，Topolograph 就可以**比较**这两个快照，精确
高亮显示发生了哪些变化——新增/移除的节点和链路、开销变化，以及出现/消失的
网络。参见[比较网络状态](../analysis/comparing-states.md)。

## 改用 API 上传

同样的 LSDB 文本可以通过 `POST` 请求发送。[Python SDK](../automation/python-sdk.md)
对此进行了封装——甚至可以通过 SSH 从您的设备采集 LSDB 并一步完成上传：

```bash
topo ingest inventory.yaml --upload --url http://localhost:8080
```

```python
graph = topo.uploader.upload_raw(
    lsdb_text=raw_text,
    vendor="FRR",
    protocol="isis",
)
```

---

**想要实时更新而非快照？**使用 [GRE](gre.md) 或 [BGP-LS](bgp-ls.md) 的 Watcher
会话实时流式获取拓扑。
