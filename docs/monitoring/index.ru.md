---
description: "Мониторинг в реальном времени через watcher-ы OSPF, IS-IS и BMP: обнаруживаемые события, режимы GRE, Pure L2 и BGP-LS, установка, статус watcher-ов и оповещения."
---

# Мониторинг в реальном времени

Снимок из текстового файла показывает, как выглядит сеть *сейчас*. **Watcher-ы**
показывают, что она *делает* - каждое соседство, которое флапает, каждую метрику,
которая меняется, каждый префикс, который появляется и исчезает, - и превращают
всё это в событие, которое можно искать и по которому можно получать оповещения.

Есть три Watcher-а, по одному на протокол, построенных на одной архитектуре:

<div class="grid cards" markdown>

-   :material-router-network:{ .lg .middle } __OSPF Watcher__

    ---

    Отслеживает изменения топологии OSPF в реальном времени через GRE, Pure L2
    или BGP-LS.

    [:octicons-arrow-right-24: OSPF Watcher](ospf-watcher.md)

-   :material-router-network:{ .lg .middle } __IS-IS Watcher__

    ---

    То же самое для IS-IS - включая уровни L1/L2 и IPv6.

    [:octicons-arrow-right-24: IS-IS Watcher](isis-watcher.md)

-   :material-transit-connection-variant:{ .lg .middle } __BMP Watcher__

    ---

    Сессии BGP, маршруты, контекст VPN и EVPN через пассивную станцию BMP.

    [:octicons-arrow-right-24: BMP Watcher](bmp-watcher.md)

</div>


## Где работают watcher-ы { #where-watchers-work }

Topolograph 3 работает с OSPF и IS-IS Watcher 4.x; Topolograph 2.x - с
watcher 3.x ([OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
[IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

- Watcher-ы работают на topolograph.com и на своём сервере после
  [активации](../getting-started/activation.md).
- На своём сервере без активационного кода работает только
  [BMP Watcher](bmp-watcher.md) в режиме **Topology only**.
- До 3 watcher-ов на учётную запись на topolograph.com и на установку на своём
  сервере. BMP Watcher в режиме **Topology only** не считается.
- На topolograph.com доступ к watcher-ам действует 1 год с первого watcher-а и
  продлевается кнопкой. По окончании watcher-ы останавливаются; через 30 дней они
  удаляются вместе с их графами и событиями. Свой сервер эти данные не удаляет.

## Что видно в Topolograph

События watcher-а попадают на граф и на его шкалу времени: на странице
**Мониторинг** и во вкладке **События** графа.

![События на графе и на шкале времени](../static/ui/events-timeline.png)

![Мониторинг: события по категориям за период](../static/ui/monitoring-histogram.png)

![Поиск по событиям: таблица с фильтром по роутеру, типу события и периоду](../static/ui/event-search.png)

![Граф в момент события](../static/ui/graph-at-event.png)

![Изменение стоимости линка, подсвеченное на графе](../static/ui/cost-change-on-graph.png)

## Что делает Watcher

Watcher пассивно слушает control plane IGP через
[GRE-соседство](../ingestion/gre.md), [соседство Pure L2](../ingestion/index.md#pure-l2-macvlan)
или [сессию BGP-LS](../ingestion/bgp-ls.md). Топологию и каждое изменение он сам
отправляет в Topolograph. Topolograph хранит события, поддерживает граф в
актуальном состоянии и отправляет оповещения.

```mermaid
flowchart LR
    W[Watcher] -->|снимок + события| T[Topolograph<br/>шкала времени + граф]
    T --> A[Оповещения<br/>webhook, Slack / Mattermost,<br/>Telegram, email]
    W -.->|локальный журнал событий,<br/>свой экспорт| E[ELK / Zabbix / WebHook]
```

![Watcher собирает изменения; Topolograph показывает прошлое, настоящее и будущее](../assets/functional-watcher-role.png)

Watcher собирает каждое изменение control plane. Topolograph хранит их как
историю: показывает топологию на любой прошлый момент, её текущее состояние и
последствия отказа или изменения стоимости до того, как они произойдут.

## Обнаруживаемые события

Оба Watcher-а обнаруживают одни и те же классы изменений:

- **Соседство** - установление / потеря
- **Изменения метрики линка** (старая → новая метрика)
- **Появление или исчезновение сетей/префиксов**
- **Атрибуты TE** - появление, изменение или удаление: административная группа,
  максимальная / резервируемая / незарезервированная полоса пропускания, метрика
  TE (см. [Traffic Engineering](../analysis/traffic-engineering.md))

IS-IS дополнительно группирует всё по **уровню (L1/L2)**.

## Режимы подключения

Настройка подключения описана в разделе [Получение топологии](../ingestion/index.md):

- [**Сессия GRE**](../ingestion/gre.md): туннель GRE и соседство IGP.
- [**Сессия Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan):
  соседство IGP в сегменте хоста watcher-а, без туннеля.
- [**Сессия BGP-LS**](../ingestion/bgp-ls.md): без туннеля и без соседства;
  watcher получает то, что экспортирует маршрутизатор.

## Установка watcher-а { #deployment-sizes }

На странице **Мониторинг** нужно нажать **+ Добавить watcher**, выбрать тип
watcher-а и режим подключения, заполнить параметры и выбрать способ
установки:

| Установка | Где доступна | Хост watcher-а | Локальный журнал событий |
| --- | --- | --- | :---: |
| **Watcher одной командой** | topolograph.com | Linux x86_64 с sudo и iproute2; без Docker | ❌ |
| **Bundle с docker compose** | topolograph.com и свой сервер | Linux с sudo, Docker, Docker Compose v2, containerlab, git, curl, systemd | ✅ |

Дальше нужно запустить на хосте команду, которую покажет страница, и настроить
маршрутизатор по примеру с той же страницы. Для watcher-а одной командой в ней есть
одноразовый код, который действует 10 минут.

## Зачем watcher-у нужен root { #root }

Команда установки начинается с `sudo`: watcher создаёт на хосте собственную сеть.

| Режим | Для чего нужен root |
| --- | --- |
| GRE, macvlan | network namespace с туннелем GRE или macvlan, фильтр анонсов, процессы FRR, чтение пакетов OSPF или IS-IS |
| BGP-LS | каталог состояния и TCP 179, если сессию открывает маршрутизатор |

Watcher и его FRR работают под root до остановки. Установке через Docker root нужен ещё для containerlab, службы systemd и, в режиме GRE, правил iptables.

При остановке watcher удаляет namespace, туннель или macvlan и добавленные им правила iptables. Токен остаётся на хосте для следующего запуска, прочитать его может только root. BMP Watcher работает без root.

## Статус watcher-а

Страница **Мониторинг** показывает список watcher-ов с типом, режимом, хостом,
статусом, последним событием и графом.

| Статус | Значение |
| --- | --- |
| **ожидает подключения** | watcher добавлен, но ещё не обращался к Topolograph |
| **данных пока нет** | watcher работает; граф ещё не поступил |
| **подключён** | watcher работает, и у него есть граф |
| **не подключён** | watcher перестал отвечать |

У каждого watcher-а свой токен. Watcher-ы одной учётной записи показываются вместе
на странице **Мониторинг**.

## Когда Topolograph недоступен

Watcher 4.x для запуска нужен Topolograph. Если связь пропадает позже, он хранит
до 500 MB изменений и отправляет их по порядку после восстановления связи.
Перезапуск отбрасывает их, и watcher отправляет новый снимок. Watcher не работает
дольше срока активации; после продления он снова запускается с новым снимком.

## Оповещения { #alerts }

Topolograph отправляет оповещения о событиях watcher-а через **Webhook**,
**Slack / Mattermost**, **Telegram** или **Email**: **Настройки** →
**Оповещения** → **Добавить канал**, затем **Добавить правило** (упало соседство,
пропал маршрут по умолчанию, узел в обслуживании, мало свободной полосы на линке
или своё правило).

На своём сервере их доставляет сервис `alert-sender`; см.
[Оповещения](../reference/deployment.md#alerts) на странице развёртывания.

## Экспорт событий { #exporting-events }

Свой экспорт читает локальный журнал событий watcher-а: watcher 3.x или
watcher 4.x, установленный как bundle с docker compose.

<div class="grid cards" markdown>

-   :simple-elasticsearch:{ .lg .middle } __ELK / Kibana__

    ---

    Индексация событий, поиск по ним и дашборды.

    [:octicons-arrow-right-24: ELK / Kibana](elk-kibana.md)

-   :material-bell-alert:{ .lg .middle } __Zabbix__

    ---

    Алармы по событиям соседства, метрики и сети.

    [:octicons-arrow-right-24: Zabbix](zabbix.md)

-   :material-webhook:{ .lg .middle } __Webhooks и Slack__

    ---

    Мгновенные уведомления в чате.

    [:octicons-arrow-right-24: Webhooks и Slack](webhooks.md)

</div>
