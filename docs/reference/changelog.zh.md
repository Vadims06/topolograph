---
description: Topolograph、OSPF Watcher、IS-IS Watcher、Python SDK 与 MCP 服务器的发行说明链接，并标明各 Watcher 所需的最低 Topolograph 版本。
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
    在 Topolograph 图上呈现的 Watcher 功能依赖于一个最低的 Topolograph
    版本要求（OSPF Watcher → v2.27，IS-IS Watcher → v2.38）。请让
    Topolograph 与您的 Watcher 版本保持相对一致。
