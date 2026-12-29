---
description: Отправка событий OSPF и IS-IS watcher-ов в Elasticsearch через Logstash или Fluent Bit и работа с историей топологии, поиском и дашбордами в Kibana.
---

# Интеграция ELK / Kibana

!!! note "Для какого watcher-а это"
    OSPF и IS-IS Watcher **3.x** (Topolograph 2.x) и watcher **4.x**, установленный
    как **bundle с docker compose**, который ведёт локальный журнал событий, пока
    он подключён к Topolograph. Watcher, установленный одной командой, локальный
    журнал не пишет.

Для полнотекстового поиска, дашбордов и долгосрочной истории событий топологии
вывод Watcher-а отправляется в **Elastic Stack (ELK)**. **Logstash** (или
**Fluent Bit**) пересылает каждое событие; **Elasticsearch** индексирует его;
**Kibana** позволяет его исследовать.

События можно смотреть и в самом Topolograph, без ELK.

## Конвейер

```mermaid
flowchart LR
    W[OSPF / IS-IS Watcher] --> LS[Logstash / Fluent Bit]
    LS --> ES[Elasticsearch]
    ES --> K[Kibana]
```

!!! info "Logstash или Fluent Bit"
    Logstash индексирует в Elasticsearch и передаёт данные в Zabbix; Fluent Bit -
    более лёгкий shipper только с выводом HTTP/WebHook. HTTP-данные они отправляют
    в разных форматах. Команды запуска каждого из них различаются у watcher-ов,
    см. руководства
    [OSPF](https://github.com/Vadims06/ospfwatcher/blob/compose-v4.0.0/docs/exporters.md) и
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/main/docs/exporters.md)
    (3.x: [OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

## Подключение своего ELK

Если ELK уже есть, в `.env` Watcher-а задаётся `ELASTIC_IP` и раскомментируется
блок Elastic в `logstash/pipeline/logstash.conf`. Для ELK с включённой защитой
шаблоны индексов создаются из `logstash/index_template/`, как описано в
руководстве репозитория.

Ещё нет ELK? Его можно развернуть из
[docker-elk](https://github.com/deviantony/docker-elk). Для демонстрации
устанавливается лицензия basic и отключается безопасность в
`docker-elk/elasticsearch/config/elasticsearch.yml`:

```yaml
xpack.license.self_generated.type: basic
xpack.security.enabled: false
```

!!! tip "Вывод Elastic блокирует остальные при сбое"
    Если вывод Elastic не может достучаться до своего хоста, он блокирует
    *остальные* выводы и продолжает повторные попытки независимо от
    `EXPORT_TO_ELASTICSEARCH_BOOL`. Конфигурацию Elastic стоит включать
    (раскомментировать) только тогда, когда ELK реально запущен.

## Настройка Kibana

**Шаблоны индексов** создаются контейнером создания индексов. В разделе **Management → Stack Management → Index Management →
Index Templates** должны появиться записи вроде:

- `ospf-watcher-costs-changes`
- `ospf-watcher-updown-events`

![Шаблон индекса Kibana](../assets/kibana_index_template.png)

Затем для начала работы создаётся **data view** поверх индексов Watcher-а:

![Data view в Kibana](../assets/kibana_data_view.png)

## Исследование событий

Как только данные начинают поступать, сырые события становятся доступны
для поиска в **Discover**:

=== "Изменения метрики"

    ![Сырые логи изменения метрики OSPF](../assets/cost-changes-raw-logs.png)

=== "Подъём/разрыв соседства"

    ![Сырые логи подъёма/разрыва хоста](../assets/host-updown-raw-logs.png)

=== "Журнал TE"

    ![Журнал TE IS-IS в Kibana](../assets/kibana_te_log.png)

Для TE можно фильтровать по атрибутам, например по административной
группе:

![Журнал TE в Kibana, отфильтрованный по административной группе](../assets/kibana_te_log_admin_group.png)

---

**Связанные страницы:** [Zabbix](zabbix.md) · [Webhooks и Slack](webhooks.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md)
