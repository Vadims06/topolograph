---
description: "Topolograph 新用户入口：产品概览、Docker 安装、内置演示拓扑，以及基于路由器 LSDB 文本文件的首次分析。"
---

# 快速入门

刚接触 Topolograph？从这里开始。

<div class="grid cards" markdown>

-   :material-help-circle-outline:{ .lg .middle } __什么是 Topolograph？__

    ---

    了解 Topolograph 的功能、它所解决的问题，以及产品套件各部分是如何协同工作的。

    [:octicons-arrow-right-24: 阅读概述](what-is-topolograph.md)

-   :material-docker:{ .lg .middle } __使用 Docker 快速开始__

    ---

    使用 Docker Compose 在几分钟内启动本地自托管实例。

    [:octicons-arrow-right-24: 使用 Docker 安装](quickstart-docker.md)

-   :material-rocket-launch-outline:{ .lg .middle } __使用演示拓扑__

    ---

    首次启动时会自动加载一个包含 13 台路由器的演示拓扑，所有用户都可以使用，
    无需上传任何内容即可立即构建路径。

    [:octicons-arrow-right-24: 分析与可视化](../analysis/index.md)

-   :material-flag-checkered:{ .lg .middle } __您的第一个拓扑__

    ---

    上传一台路由器的 LSDB 输出，构建您的第一条路径。

    [:octicons-arrow-right-24: 构建您的第一个图](first-topology.md)

</div>

## 从哪里开始

1. 使用 [Docker](quickstart-docker.md) 在本地**运行 Topolograph**。
2. **打开“图”**，点击预加载的演示图，它带有**演示**标记。
3. **分析演示图**：[构建路径、模拟故障、发现薄弱环节](../analysis/index.md)。

## 下一步

1. **上传您自己的拓扑**：[上传 LSDB 文本文件](../ingestion/text-file.md)，
   或通过 [GRE](../ingestion/gre.md) 或 [BGP-LS](../ingestion/bgp-ls.md) 的
   Watcher 会话实时流式获取。
2. **开启监控**：运行 [Watcher](../monitoring/index.md) 以捕获每一次变化并
   发出告警。
