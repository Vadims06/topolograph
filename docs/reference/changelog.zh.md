---
description: Topolograph、OSPF Watcher、IS-IS Watcher、Python SDK 与 MCP 服务器的发行说明链接，并标明各 Topolograph 版本所需的 OSPF 与 IS-IS Watcher 版本。
---

# 更新日志

Topolograph 及其各个 Watcher 都在 GitHub 上逐版本发布说明。本页不再镜像
这些内容，而是直接链接到源头。

## 各组件的发布说明

| 组件 | 发布记录 |
| --- | --- |
| Topolograph | <https://github.com/Vadims06/topolograph/releases> |
| OSPF Watcher | <https://github.com/Vadims06/ospfwatcher/releases> |
| IS-IS Watcher | <https://github.com/Vadims06/isiswatcher/releases> |
| Python SDK | <https://pypi.org/project/topolograph-sdk/> |
| MCP Server | <https://github.com/Vadims06/topolograph-mcp-server/releases> |

!!! note "兼容性配对"
    OSPF 和 IS-IS Watcher：Topolograph 3 配合 Watcher 4.x 使用，Topolograph 2.x
    配合 Watcher 3.x 使用（OSPF 变化需要 v2.27 或更高版本，IS-IS 需要 v2.38 或
    更高版本）。
