---
description: OSPF Watcher слушает плоскость управления OSPF через GRE, Pure L2 или BGP-LS и отправляет изменения соседств, стоимостей и сетей в Topolograph.
---

# OSPF Watcher

**OSPF Watcher** - инструмент для мониторинга изменений топологии OSPF. Он
пассивно слушает control plane OSPF через [соседство по GRE](../ingestion/gre.md),
[соседство Pure L2](../ingestion/index.md#pure-l2-macvlan) или
[BGP-LS](../ingestion/bgp-ls.md) и сам отправляет каждое изменение в Topolograph.

Topolograph 3 работает с watcher 4.x. Для Topolograph 2.x используется
watcher 3.x
([README](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md)). См.
[где работают watcher-ы](index.md#where-watchers-work).

!!! tip "Практикум"
    [Практикум по OSPF Watcher](https://topolograph.com/ru/docs/rb-ospf): по одному изменению за раз на лаборатории containerlab с проверкой в Topolograph.

[:simple-github: vadims06/ospfwatcher](https://github.com/Vadims06/ospfwatcher){ .md-button }

## Обнаруживаемые события

- Соседство с OSPF-соседом: **подъём/разрыв**
- **Изменения метрики** линка OSPF
- **Появление/исчезновение** сетей OSPF
- **Атрибуты TE** OSPF (через opaque LSA или BGP-LS): административная группа,
  максимальная пропускная способность линка, максимальная резервируемая
  пропускная способность, незарезервированная пропускная способность, TE-метрика
  по умолчанию и shared risk link group (SRLG)
- **Изменения роли узла** OSPF: маршрутизатор становится (или перестаёт быть)
  **ABR** (Area Border Router), **ASBR** (AS Boundary Router) или входит/выходит
  из режима **max-metric** (stub-маршрутизатор по
  [RFC 6987](https://datatracker.ietf.org/doc/html/rfc6987): все транзитные линки
  анонсируются с максимальной метрикой, чтобы увести от него транзитный трафик;
  аналог бита overload в IS-IS для OSPF)

![События на графе и на шкале времени](../static/ui/events-timeline.png)

![Изменение стоимости линка, подсвеченное на графе](../static/ui/cost-change-on-graph.png)

![События по роутерам на шкале времени](../static/ui/events-by-router.png)

## Подключение

Watcher можно добавить на странице **Мониторинг**
([установка watcher-а](index.md#deployment-sizes)). Режимы подключения:

- [**GRE**](../ingestion/gre.md): соседство OSPF через туннель GRE.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): соседство OSPF в
  сегменте хоста watcher-а.
- [**BGP-LS**](../ingestion/bgp-ls.md): маршрутизатор экспортирует свою базу OSPF
  в watcher.

## Быстрая лаборатория (containerlab) { #quick-lab-containerlab }

Лаборатория из маршрутизаторов FRR в `containerlab/ospf01` в
[репозитории watcher-а](https://github.com/Vadims06/ospfwatcher) позволяет
наблюдать изменения OSPF без реального оборудования.
[Практикум по OSPF Watcher](https://topolograph.com/ru/docs/rb-ospf) проходит по ней
шаг за шагом, включая добавление её watcher-а на странице **Мониторинг**.

## Формат журнала событий { #event-log-format }

Watcher 3.x и watcher 4.x, установленный как bundle с docker compose, также
записывают каждое событие в локальный журнал строкой с разделителями-запятыми.
Watcher, установленный одной командой, локальный журнал не пишет. Событие хоста
(соседства):

```text
2023-01-01T00:00:00Z,demo-watcher,host,10.10.10.4,down,10.10.10.5,01Jan2023_00h00m00s_7_hosts,0,1234,192.168.145.5
```

> `10.10.10.5` обнаружил, что хост `10.10.10.4` на интерфейсе с
> `192.168.145.5`, в области `0` / AS `1234`, перешёл в состояние **down**
> в указанный момент времени.

Событие изменения метрики:

```text
2023-01-01T00:00:00Z,demo-watcher,network,192.168.13.0/24,changed,old_cost:10,new_cost:12,10.10.10.1,01Jan2023_00h00m00s_7_hosts,0.0.0.0,1234,internal,0
```

> `10.10.10.1` обнаружил, что метрика внутренней stub-сети
> `192.168.13.0/24` изменилась с `10` на `12`.

Событие изменения флага узла:

```text
2023-01-01T00:00:00Z,demo-watcher,node,10.1.1.3,changed,attr:abr,old:0,new:1,10.1.1.3,01Jan2023_00h00m00s_7_hosts,0,1234
```

> `10.1.1.3` анонсировал себя как **ABR** (`abr` `0` → `1`). На каждый
> изменённый флаг генерируется отдельное событие (`abr`, `asbr`,
> `maxmetric` для OSPF; `overload`, `attached` для IS-IS). Вход в режим
> max-metric также генерирует событие `metric` для каждого линка, поскольку
> стоимость каждого транзитного линка подскакивает до максимума.

Именно эти строки [экспортируются](index.md#exporting-events) в
[ELK](elk-kibana.md), [Zabbix](zabbix.md) и [Webhooks](webhooks.md).

## Режим только для прослушивания (фильтр анонсов) { #listen-only-mode-xdp }

В режимах GRE и Pure L2 Watcher запускает настоящий экземпляр FRR, поэтому он
никогда не должен внедрить префиксы в домен OSPF. eBPF-фильтр на интерфейсе
watcher-а выпускает только собственную минимальную Router LSA watcher-а:
LS Update, который анонсирует больше, например перераспределённый `8.8.8.8/32`
как LSA 5 или лишнюю stub-сеть в LSA 1, отбрасывается до отправки. Hello,
Database Description, LS Request и LS Ack проходят без изменений.

В режиме Pure L2 фильтр включён всегда. В режиме GRE он включён по умолчанию;
настройка находится в разделе **Дополнительно** при добавлении watcher-а. При
запуске watcher выводит одну из строк:

```text
Announcement filter is attached to <interface>: only the watcher's own minimal Router LSA can leave
Announcement filter is off for this watcher
```

В режиме BGP-LS нет ни FRR, ни фильтра.

## Устранение неполадок { #troubleshooting }

Watcher выводит, чего он ждёт.

- `FRR does not have any neighbors, please set up the GRE tunnel or the L2 segment and build OSPF adjacency first.`
  Нужно проверить туннель или сегмент и `show ip ospf neighbor` на
  маршрутизаторе. В режиме GRE также проверяется, что firewall хоста пропускает
  GRE (IP protocol 47).
- `FRR does not report an OSPF area yet, please enable OSPF on the GRE or L2 interface.`
  Нужно включить OSPF на стороне маршрутизатора в туннеле или сегменте.
- BGP-LS: нет строки `BGP-LS session with <router> established`. См.
  [проверку сессии](../ingestion/bgp-ls.md#3-verify-the-bgp-ls-session).

---

**Связанные страницы:** [IS-IS Watcher](isis-watcher.md) ·
[ELK / Kibana](elk-kibana.md) · [Zabbix](zabbix.md) · [Webhooks](webhooks.md)
