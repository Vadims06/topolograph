---
description: "Обзор инструментов анализа Topolograph на загруженном снимке: визуализация путей, сравнение состояний, YAML-топологии, traffic engineering и Segment Routing."
---

# Анализ и визуализация

Как только топология загружена в Topolograph, она становится интерактивной
моделью, с которой можно исследовать и экспериментировать - безопасно, на
вашем снимке, никогда на действующей сети.

<div class="grid cards" markdown>

-   :material-vector-polyline:{ .lg .middle } __Визуализация и анализ__

    ---

    Кратчайшие пути, основные и вторичные резервные пути, ECMP, симуляция
    отказов, планирование метрик и тепловая карта сети.

    [:octicons-arrow-right-24: Исследуйте граф](visualizing.md)

-   :material-compare:{ .lg .middle } __Сравнение состояний сети__

    ---

    Сделайте снимок сети, внесите изменение и посмотрите, что именно
    отличается между двумя моментами времени.

    [:octicons-arrow-right-24: Сравнение двух снимков](comparing-states.md)

-   :material-file-code-outline:{ .lg .middle } __Топологии на основе YAML__

    ---

    Постройте и визуализируйте произвольную топологию из описания в YAML - без
    реальной сети.

    [:octicons-arrow-right-24: Проектирование с YAML](yaml-topologies.md)

-   :material-tune-variant:{ .lg .middle } __Traffic Engineering (TE)__

    ---

    Подключите данные о пропускной способности, TE-метрике и административных
    группах и работайте с TE-путями.

    [:octicons-arrow-right-24: Работа с атрибутами TE](traffic-engineering.md)

-   :material-sign-direction:{ .lg .middle } __Segment Routing (SR)__

    ---

    Локаторы SRv6, SID End и End.X, Prefix-SID и Adj-SID SR-MPLS и список SID SRv6
    для пути.

    [:octicons-arrow-right-24: Чтение SR из LSDB](segment-routing.md)

</div>
