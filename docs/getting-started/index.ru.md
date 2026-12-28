---
description: "Точка входа для новых пользователей Topolograph: обзор продукта, установка через Docker, встроенная демо-топология и первый анализ по текстовому файлу LSDB."
---

# Начало работы

Здесь начинается знакомство с Topolograph.

<div class="grid cards" markdown>

-   :material-help-circle-outline:{ .lg .middle } __Что такое Topolograph?__

    ---

    О том, что делает Topolograph, какую проблему решает и как части набора
    инструментов работают вместе.

    [:octicons-arrow-right-24: Читать обзор](what-is-topolograph.md)

-   :material-docker:{ .lg .middle } __Быстрый старт с Docker__

    ---

    Локальный экземпляр разворачивается за несколько минут с помощью Docker Compose.

    [:octicons-arrow-right-24: Установка через Docker](quickstart-docker.md)

-   :material-rocket-launch-outline:{ .lg .middle } __Демо-топология__

    ---

    Демо-топология из 13 маршрутизаторов загружается автоматически при первом
    запуске и доступна всем пользователям - можно сразу строить пути, ничего
    не загружая.

    [:octicons-arrow-right-24: Анализ и визуализация](../analysis/index.md)

-   :material-flag-checkered:{ .lg .middle } __Ваша первая топология__

    ---

    Загрузка вывода LSDB с одного маршрутизатора и построение первого пути.

    [:octicons-arrow-right-24: Первый граф](first-topology.md)

</div>

## С чего начать

1. **Запуск Topolograph** локально с помощью [Docker](quickstart-docker.md).
2. **Страница «Графы»**: предустановленный демо-граф с пометкой **демо**
   открывается щелчком по нему.
3. **Анализ демо-графа** - [построение путей, моделирование отказов,
   поиск слабых мест](../analysis/index.md).

## Дальнейшие шаги

1. **Своя топология** - [загрузка текстового файла LSDB](../ingestion/text-file.md)
   или поток в реальном времени через сессию Watcher по [GRE](../ingestion/gre.md)
   или [BGP-LS](../ingestion/bgp-ls.md).
2. **Мониторинг** - [Watcher](../monitoring/index.md) фиксирует каждое
   изменение и позволяет получать оповещения.
