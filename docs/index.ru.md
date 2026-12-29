---
description: "Построение топологии OSPF и IS-IS по LSDB одного маршрутизатора: кратчайшие и резервные пути, симуляция отказов, планирование стоимостей и мониторинг изменений."
title: Topolograph - визуализация и анализ топологии OSPF и IS-IS
hide:
  - navigation
  - toc
---

<div class="tg-hero" markdown>
<div class="tg-hero__copy" markdown>

<h1 class="tg-hero__title">Сеть OSPF и IS-IS так, как её видит протокол</h1>

<p class="tg-hero__tagline">
Topolograph строит топологию OSPF/IS-IS по LSDB с одного устройства - затем
позволяет строить основные и резервные пути, моделировать отказы линков и
узлов, планировать метрики и следить за изменениями в IGP в реальном времени.
Свой сервер или topolograph.com; для начала достаточно текстового файла, без
доступа к устройствам.
</p>

<div class="tg-hero__buttons" markdown>
[Начать работу :material-rocket-launch:](getting-started/quickstart-docker.md){ .md-button .tg-cta }
[Что такое Topolograph? :material-help-circle-outline:](getting-started/what-is-topolograph.md){ .md-button }
[Открыть на GitHub :fontawesome-brands-github:](https://github.com/Vadims06/topolograph){ .md-button }
</div>

</div>
<div class="tg-hero__media" markdown>
![Topolograph - загрузка LSDB и построение кратчайших путей](static/ui/paths.png)
</div>
</div>

<div class="tg-vendors" markdown>
<span>Cisco</span> <span>Cisco NX-OS</span> <span>Juniper</span> <span>Nokia</span>
<span>Huawei</span> <span>FRRouting</span> <span>Arista</span> <span>MikroTik</span>
<span>Palo Alto</span> <span>Fortinet</span> <span>Extreme</span> <span>Bird</span>
<span>Ruckus</span> <span>Allied Telesis</span> <span>Ericsson</span> <span>Ubiquiti</span>
<span>IP Infusion OcNOS</span> <span>ZTE</span> <span>Quagga</span>
</div>

---

## Что умеет Topolograph

<div class="grid cards" markdown>

-   :material-graph-outline:{ .lg .middle } __Визуализация топологии__

    ---

    Текстовый файл LSDB или поток в реальном времени превращается в
    интерактивный граф OSPF/IS-IS, который в точности отражает то,
    что видят маршрутизаторы.

    [:octicons-arrow-right-24: Получение топологии](ingestion/index.md)

-   :material-vector-polyline:{ .lg .middle } __Построение основных и резервных путей__

    ---

    Кратчайшие пути между любыми двумя узлами,
    основные и резервные пути и поведение ECMP.

    [:octicons-arrow-right-24: Анализ и визуализация](analysis/visualizing.md)

-   :material-flash-alert:{ .lg .middle } __Симуляция отказов__

    ---

    После выключения линка или маршрутизатора сразу видно, как перестроится
    трафик - до того как настройки будут добавлены в реальную сеть.

    [:octicons-arrow-right-24: Симуляция отказов](analysis/visualizing.md#simulating-failures)

-   :material-radar:{ .lg .middle } __Мониторинг в реальном времени__

    ---

    OSPF Watcher или IS-IS Watcher позволяет фиксировать каждое
    изменение соседства, метрики и сети и получать оповещения по webhook,
    в Slack, Telegram или на почту.

    [:octicons-arrow-right-24: Мониторинг в реальном времени](monitoring/index.md)

-   :material-fire:{ .lg .middle } __Поиск слабых мест__

    ---

    Тепловая карта сети показывает по каждому маршрутизатору сети без
    резервирования. Самые нагруженные линки и единые точки отказа перечислены в
    отдельных отчётах.

    [:octicons-arrow-right-24: Тепловая карта сети](analysis/visualizing.md#network-heatmap)

-   :material-robot-happy-outline:{ .lg .middle } __Автоматизация и запросы на естественном языке__

    ---

    Всем можно управлять через Python SDK и CLI, REST API, MCP-сервер или
    AI-агента на естественном языке.

    [:octicons-arrow-right-24: Автоматизация и API](automation/index.md)

</div>

## Четыре способа передать топологию

<div class="grid cards" markdown>

-   __:material-file-document-outline: Текстовый файл__

    Вывод команд показа LSDB с одного маршрутизатора сохраняется
    в файл. Отлично подходит для разовых разборов, аудита и
    офлайн-планирования "что если".

    [:octicons-arrow-right-24: Загрузка текстового файла](ingestion/text-file.md)

-   __:material-tunnel: Сессия GRE__

    Watcher устанавливает соседство с маршрутизатором через GRE и передаёт
    изменения LSDB в Topolograph в реальном времени.

    [:octicons-arrow-right-24: Сессия GRE](ingestion/gre.md)

-   __:material-ethernet: Сессия Pure L2__

    Watcher подключается к L2-сегменту маршрутизатора со вторым MAC-адресом на
    интерфейсе хоста. Туннель не нужен.

    [:octicons-arrow-right-24: Pure L2 (macvlan)](ingestion/index.md#pure-l2-macvlan)

-   __:material-transit-connection-variant: Сессия BGP-LS__

    Маршрутизатор экспортирует свою LSDB OSPF или IS-IS в Watcher по BGP-LS.
    Туннель не нужен.

    [:octicons-arrow-right-24: Сессия BGP-LS](ingestion/bgp-ls.md)

</div>

## Продукты Topolograph

| Компонент | Что это | Документация |
| --- | --- | --- |
| **Topolograph** | Веб-приложение: визуализация, анализ, симуляция, сравнение | [Анализ и визуализация](analysis/index.md) |
| **OSPF Watcher** | Мониторинг изменений OSPF в реальном времени (GRE, Pure L2 или BGP-LS) | [OSPF Watcher](monitoring/ospf-watcher.md) |
| **IS-IS Watcher** | Мониторинг изменений IS-IS в реальном времени (GRE, Pure L2 или BGP-LS) | [IS-IS Watcher](monitoring/isis-watcher.md) |
| **BMP Watcher** | Сессии BGP, маршруты и контекст VPN в реальном времени (BMP) | [BMP Watcher](monitoring/bmp-watcher.md) |
| **Python SDK** | Объектно-ориентированный API-клиент + SSH-коллектор + CLI `topo` | [Python SDK](automation/python-sdk.md) |
| **MCP Server** | Model Context Protocol для LLM-агентов | [MCP Server](automation/mcp-server.md) |
| **AI Agent** | Сетевой ассистент на естественном языке | [AI Agent](automation/ai-agent.md) |

---

<p style="text-align:center; margin-top:2rem;">
Готовы попробовать? <a href="getting-started/quickstart-docker.md"><strong>Локальный экземпляр в Docker разворачивается за несколько минут →</strong></a>
</p>
