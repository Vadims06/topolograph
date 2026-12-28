---
description: MCP-сервер Topolograph предоставляет API Topolograph по Model Context Protocol, чтобы LLM-агенты запрашивали топологии, события и пути; запускается в Docker.
---

# MCP Server

**MCP Server Topolograph** предоставляет API Topolograph через
[Model Context Protocol](https://modelcontextprotocol.io/), поэтому
LLM-агенты (Claude и другие) могут запрашивать топологии, отслеживать
события и вычислять пути в реальном времени - на естественном языке, без
написания собственного связующего кода для API.

[:simple-github: vadims06/topolograph-mcp-server](https://github.com/Vadims06/topolograph-mcp-server){ .md-button }

## Запуск

MCP-сервер **входит в состав
[topolograph-docker](https://github.com/Vadims06/topolograph-docker)** - это
самый простой способ запустить его в составе полного стека:

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
docker-compose pull
docker-compose up -d
```

Он поднимается по адресу `http://localhost:8000/mcp` и автоматически
подключается к API Topolograph.

### Автономный запуск

```bash
pip install -r requirements.txt
export TOPOLOGRAPH_API_BASE="https://your-topolograph-api-url"
export TOPOLOGRAPH_API_TOKEN="your-api-token"   # optional
python mcp-server.py
```

Эндпоинт по умолчанию: `http://0.0.0.0:8000/mcp`.

## Доступные инструменты

По умолчанию сервер работает только на чтение. С `TOPOLOGRAPH_MCP_READ_ONLY=false` добавляются
инструменты, которые меняют данные: `upload_graph`, `add_lsp`, `update_lsp` и `delete_lsp`.

Список приведён для topolograph.com. Образ 2.73 для своего сервера поддерживает не все инструменты.

| Инструмент | Назначение |
| --- | --- |
| `get_all_graphs` | Список доступных графов с фильтрацией |
| `get_graph_by_time` | Получить конкретный граф по времени |
| `get_network_by_graph_time` | Запрос информации о сети (по IP, ID узла или маске) |
| `get_graph_status` | Проверка состояния и связности графа |
| `get_network_events` | Получение событий появления/пропадания сетей |
| `get_adjacency_events` | Получение событий узлов/хостов и линков |
| `get_events_summary` | Что изменилось за период, по каждому линку и префиксу |
| `get_nodes` | Запрос узлов диаграммы |
| `get_edges` | Запрос линков диаграммы |
| `get_shortest_path` | Вычисление кратчайших путей |
| `get_path_tree` | Дерево кратчайших путей одного маршрутизатора |
| `resolve_route` | Путь до назначения, по строке на каждое решение маршрутизации |
| `get_what_if` | Прогноз влияния отказов линков и маршрутизаторов и изменения метрик |
| `get_cspf_path` | Путь с фильтрацией по ограничениям (CSPF), без создания туннеля |
| `get_graph_analysis` | Отчёты по всему графу: самые нагруженные линки, единые точки отказа и другие |
| `get_vrf_inventory` | VRF по маршрутизаторам |
| `list_vpns` | VNI и VRF фабрики или VPN, которые видит один роутер |
| `get_routes` | Где находится MAC или IP и что содержит VRF или VNI (BGP, EVPN) |
| `get_route_events` | История маршрутов, включая переезды MAC между VTEP |
| `list_bgp_graphs` | Список BGP-графов |
| `get_bgp_graph` | Получить один BGP-граф |
| `list_bgp_nodes` | BGP-спикеры графа |
| `list_bgp_sessions` | BGP-сессии |
| `search_bgp_routes` | Поиск BGP-маршрутов |
| `get_bgp_node_route_summary` | Количество маршрутов одного BGP-спикера |
| `get_bgp_route_state` | BGP-маршруты на заданный момент времени |
| `compare_bgp_routes` | Сравнение BGP-маршрутов между двумя моментами |
| `get_bgp_events` | События BGP: сессии up/down и изменения маршрутов |
| `list_bgp_bindings` | IGP-графы, связанные с BGP-графом |
| `get_bgp_binding` | Получить одну связь BGP с IGP |
| `get_lsps` | Список туннелей MPLS TE LSP и результат их размещения через CSPF |
| `add_lsp` | Добавить туннель MPLS TE LSP на граф |
| `update_lsp` | Изменить или переименовать туннель MPLS TE LSP |
| `delete_lsp` | Удалить один туннель LSP или все туннели графа |
| `upload_graph` | Загрузка нового графа |

## Что это даёт

Подключив эти инструменты к агенту, вы можете задавать вопросы вроде *«какие
графы сейчас связны?»*, *«какой маршрут между этими двумя IP?»* или *«что
изменилось после последнего события топологии?»* и получать ответы,
основанные на данных вашего реального IGP - именно на этом построен
[AI Agent](ai-agent.md).

---

**См. также:** [AI Agent](ai-agent.md) · [Python SDK](python-sdk.md) ·
[Быстрый старт с Docker](../getting-started/quickstart-docker.md)
