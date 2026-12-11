---
description: Topolograph 对已上传快照的分析工具概览：路径可视化、状态对比、YAML 拓扑、流量工程以及 Segment Routing。
---

# 分析与可视化

一旦拓扑数据进入 Topolograph，它就会变成一个可交互的模型，您可以对其进行探索和
实验——全部在您的快照上安全进行，永远不会影响生产网络。

<div class="grid cards" markdown>

-   :material-vector-polyline:{ .lg .middle } __可视化与分析__

    ---

    最短路径、主路径和次要备份路径、ECMP、故障模拟、开销规划，以及网络热力图。

    [:octicons-arrow-right-24: 探索拓扑图](visualizing.md)

-   :material-compare:{ .lg .middle } __比较网络状态__

    ---

    对网络进行快照、进行变更，然后精确查看两个时间点之间的差异。

    [:octicons-arrow-right-24: 比较两个快照](comparing-states.md)

-   :material-file-code-outline:{ .lg .middle } __基于 YAML 的拓扑__

    ---

    根据 YAML 定义构建并可视化任意拓扑——无需真实网络。

    [:octicons-arrow-right-24: 使用 YAML 设计](yaml-topologies.md)

-   :material-tune-variant:{ .lg .middle } __流量工程（TE）__

    ---

    引入带宽、TE 度量和管理组数据，推导 TE 感知路径。

    [:octicons-arrow-right-24: 使用 TE 属性](traffic-engineering.md)

-   :material-sign-direction:{ .lg .middle } __Segment Routing (SR)__

    ---

    SRv6 locator、End 和 End.X SID、SR-MPLS Prefix-SID 和 Adj-SID，以及路径的
    SRv6 SID 列表。

    [:octicons-arrow-right-24: 从 LSDB 读取 SR](segment-routing.md)

</div>
