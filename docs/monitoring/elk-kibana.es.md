---
description: Envía eventos de los Watchers OSPF e IS-IS a Elasticsearch con Logstash o Fluent Bit y explora el historial de topología, búsquedas y paneles en Kibana.
---

# Integración con ELK / Kibana

!!! note "A qué watcher se aplica"
    OSPF e IS-IS Watcher **3.x** (Topolograph 2.x), y watcher **4.x** instalado como
    **paquete de Docker compose**, que escribe un registro local de eventos mientras
    está conectado a Topolograph. El watcher de un solo comando no escribe registro
    local.

Para búsqueda de texto completo, paneles y un historial de largo plazo de
los eventos de topología, envíe la salida del Watcher al **Elastic Stack
(ELK)**. **Logstash** (o **Fluent Bit**) reenvía cada evento;
**Elasticsearch** lo indexa; **Kibana** le permite explorarlo.

Los eventos también se pueden consultar en el propio Topolograph, sin ELK.

## Flujo

```mermaid
flowchart LR
    W[OSPF / IS-IS Watcher] --> LS[Logstash / Fluent Bit]
    LS --> ES[Elasticsearch]
    ES --> K[Kibana]
```

!!! info "Logstash vs Fluent Bit"
    Logstash indexa en Elasticsearch y alimenta Zabbix; Fluent Bit es un reenviador
    más ligero con salida HTTP/WebHook únicamente. Envían payloads HTTP con formas
    distintas. Los comandos para arrancar cada uno difieren entre los watchers,
    consulte las guías de
    [OSPF](https://github.com/Vadims06/ospfwatcher/blob/compose-v4.0.0/docs/exporters.md) e
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/main/docs/exporters.md)
    (3.x: [OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

## Conectar su ELK

Si ya ejecuta ELK, establezca `ELASTIC_IP` en el `.env` del Watcher y
descomente el bloque de Elastic en `logstash/pipeline/logstash.conf`. Para un ELK con
la seguridad habilitada, cree las plantillas de índice de `logstash/index_template/`
como describe la guía del repositorio.

¿Aún no tiene ELK? Levante uno desde
[docker-elk](https://github.com/deviantony/docker-elk). Para una demo,
configure la licencia como basic y deshabilite la seguridad en
`docker-elk/elasticsearch/config/elasticsearch.yml`:

```yaml
xpack.license.self_generated.type: basic
xpack.security.enabled: false
```

!!! tip "La salida de Elastic bloquea otras salidas ante un fallo"
    Si la salida de Elastic no puede alcanzar su host, bloquea las *otras*
    salidas y sigue reintentando sin importar `EXPORT_TO_ELASTICSEARCH_BOOL`.
    Habilite (descomente) la configuración de Elastic solo cuando realmente
    tenga ELK en ejecución.

## Configuración de Kibana

Las **plantillas de índice** las crea el contenedor creador de índices. En
**Management → Stack Management → Index Management → Index Templates**
debería ver entradas como:

- `ospf-watcher-costs-changes`
- `ospf-watcher-updown-events`

![Plantilla de índice de Kibana](../assets/kibana_index_template.png)

Luego cree una **data view** sobre los índices del watcher para empezar a
explorar:

![Data view de Kibana](../assets/kibana_data_view.png)

## Explorar eventos

Una vez que los datos fluyen, los eventos crudos son buscables en
**Discover**:

=== "Cambios de costo"

    ![Registros crudos de cambio de costo OSPF](../assets/cost-changes-raw-logs.png)

=== "Adyacencia arriba/abajo"

    ![Registros crudos de host arriba/abajo](../assets/host-updown-raw-logs.png)

=== "Registro de TE"

    ![Registro de TE de IS-IS en Kibana](../assets/kibana_te_log.png)

Para TE, puede filtrar por atributos como el grupo administrativo:

![Registro de TE en Kibana filtrado por grupo administrativo](../assets/kibana_te_log_admin_group.png)

---

**Relacionado:** [Zabbix](zabbix.md) · [Webhooks y Slack](webhooks.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md)
