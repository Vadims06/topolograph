---
description: IS-IS Watcher слушает плоскость управления IS-IS через GRE, Pure L2 или BGP-LS и отправляет изменения соседств, стоимостей, сетей и TE в Topolograph.
---

# IS-IS Watcher

**IS-IS Watcher** - аналог [OSPF Watcher](ospf-watcher.md) для IS-IS. Он
пассивно слушает control plane IS-IS через [соседство по GRE](../ingestion/gre.md),
[соседство Pure L2](../ingestion/index.md#pure-l2-macvlan) или
[BGP-LS](../ingestion/bgp-ls.md) и сам отправляет каждое изменение в Topolograph.

Topolograph 3 работает с watcher 4.x. Для Topolograph 2.x используется
watcher 3.x
([README](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)). См.
[где работают watcher-ы](index.md#where-watchers-work).

!!! tip "Практикум"
    [Практикум по IS-IS Watcher](https://topolograph.com/ru/docs/rb-isis): по одному изменению за раз на лаборатории containerlab с проверкой в Topolograph.

[:simple-github: vadims06/isiswatcher](https://github.com/Vadims06/isiswatcher){ .md-button }

## Обнаруживаемые события

- Соседство с IS-IS-соседом: **подъём/разрыв**
- **Изменения метрики** линка IS-IS
- **Появление/исчезновение** сетей IS-IS
- **Атрибуты TE** IS-IS: административная группа, максимальная пропускная
  способность линка, максимальная резервируемая пропускная способность,
  незарезервированная пропускная способность, TE-метрика по умолчанию и shared
  risk link group (SRLG)
- **Флаги узла** IS-IS: переходы **overload (OL)** и **attached (ATT)**

На временной шкале всё группируется по **уровню IS-IS (L1/L2)**:

![Страница «Мониторинг» с событиями watcher-а](../static/ui/monitoring-histogram.png)

!!! example "Как выглядят уровни"
    Типичный захват может показывать: изменение метрики линка,
    отображающееся как **дублированные записи для L1 и L2**;
    маршрутизатор, переходящий **в состояние down только для L2** после
    применения `isis circuit-type level-1`; более позднее изменение
    метрики, видимое **только в L1**; и новую stub-сеть, появляющуюся **в
    L2**.

## Подключение

Watcher можно добавить на странице **Мониторинг**
([установка watcher-а](index.md#deployment-sizes)). Режимы подключения:

- [**GRE**](../ingestion/gre.md): соседство IS-IS через туннель GRE.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): соседство IS-IS
  в сегменте хоста watcher-а. На маршрутизаторе задаётся
  `isis network point-to-point`
  ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)): в broadcast-сегменте
  одна из сторон становится DIS, и priority 0 этому не препятствует.
- [**BGP-LS**](../ingestion/bgp-ls.md): маршрутизатор экспортирует свою базу IS-IS
  в watcher.

В режимах GRE и Pure L2 фильтр анонсов выпускает только собственный минимальный
LSP watcher-а. В режиме Pure L2 он включён всегда, в режиме GRE - по умолчанию.

!!! warning "Одно соседство на каждую область распространения"
    IS-IS распространяет Level 1 внутри area, а Level 2 по backbone. В режиме GRE
    или Pure L2 watcher видит только то, что распространяется через его
    соседство, поэтому watcher добавляется для каждой L1 area, которую нужно
    мониторить. В режиме BGP-LS он видит то, что экспортирует маршрутизатор.

## Поддержка TLV и метрик

IS-IS Watcher разбирает как метрики старого стиля (narrow), так и нового
стиля (wide), и поддерживает достижимость IPv6. Понимаемые им TLV - и
таблица поддержки по производителям - приведены на странице
[Поддерживаемые производители](../reference/supported-vendors.md#is-is-tlv-support).

Ключевые TLV: IS Reachability (2), Extended IS Reachability (22), IPv4
Internal/Extended Reachability (128/135) и IPv6 Reachability (236).

## Быстрая лаборатория (containerlab)

Лаборатория в `containerlab/isis01` в
[репозитории watcher-а](https://github.com/Vadims06/isiswatcher) позволяет
опробовать мониторинг IS-IS от начала до конца.
[Практикум по IS-IS Watcher](https://topolograph.com/ru/docs/rb-isis) проходит по ней
шаг за шагом, включая добавление её watcher-а на странице **Мониторинг**.

## Формат журнала событий

Watcher 3.x и watcher 4.x, установленный как bundle с docker compose, также ведут
локальный журнал событий с теми же записями через запятую, что и OSPF Watcher,
плюс **уровень** IS-IS. Примеры есть в разделе
[формата журнала OSPF Watcher](ospf-watcher.md#event-log-format), см. также
[экспорт событий](index.md#exporting-events). Watcher, установленный одной
командой, локальный журнал не пишет.

---

**Связанные страницы:** [OSPF Watcher](ospf-watcher.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md) ·
[ELK / Kibana](elk-kibana.md)
