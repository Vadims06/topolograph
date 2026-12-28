---
description: Envie eventos dos Watchers OSPF e IS-IS ao Elasticsearch via Logstash ou Fluent Bit e explore histórico de topologia, buscas e painéis no Kibana.
---

# Integração com ELK / Kibana

!!! note "A qual watcher isto se aplica"
    OSPF e IS-IS Watcher **3.x** (Topolograph 2.x), e watcher **4.x**
    instalado como **pacote Docker compose**, que grava um log local de eventos
    enquanto está conectado ao Topolograph. O watcher de um comando não grava log
    local.

Para busca full-text, dashboards e histórico de longo prazo dos eventos de
topologia, envie a saída do Watcher para a **Elastic Stack (ELK)**. O
**Logstash** (ou o **Fluent Bit**) encaminha cada evento; o
**Elasticsearch** o indexa; o **Kibana** permite explorá-lo.

Os eventos também podem ser consultados no próprio Topolograph, sem ELK.

## Pipeline

```mermaid
flowchart LR
    W[OSPF / IS-IS Watcher] --> LS[Logstash / Fluent Bit]
    LS --> ES[Elasticsearch]
    ES --> K[Kibana]
```

!!! info "Logstash vs Fluent Bit"
    O Logstash indexa no Elasticsearch e alimenta o Zabbix; o Fluent Bit é um
    encaminhador mais leve, com saída apenas HTTP/WebHook. Eles enviam payloads HTTP em
    formatos diferentes. Os comandos que iniciam cada um diferem entre os watchers, veja
    os guias de
    [OSPF](https://github.com/Vadims06/ospfwatcher/blob/compose-v4.0.0/docs/exporters.md) e
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/main/docs/exporters.md)
    (3.x: [OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

## Conectando seu ELK

Se você já roda o ELK, defina `ELASTIC_IP` no `.env` do Watcher e
descomente o bloco Elastic em `logstash/pipeline/logstash.conf`. Para um ELK com
segurança habilitada, crie os index templates a partir de `logstash/index_template/`
como o guia do repositório descreve.

Ainda não tem ELK? Suba um a partir do
[docker-elk](https://github.com/deviantony/docker-elk). Para uma demo,
defina a licença como basic e desabilite a segurança em
`docker-elk/elasticsearch/config/elasticsearch.yml`:

```yaml
xpack.license.self_generated.type: basic
xpack.security.enabled: false
```

!!! tip "A saída Elastic bloqueia outras saídas em caso de falha"
    Se a saída Elastic não conseguir alcançar seu host, ela bloqueia as
    *outras* saídas e continua tentando de novo, independentemente de
    `EXPORT_TO_ELASTICSEARCH_BOOL`. Só habilite (descomente) a configuração
    Elastic quando você realmente tiver o ELK rodando.

## Configuração do Kibana

**Index templates** são criados pelo container index-creator. Em **Management → Stack Management → Index Management →
Index Templates** você deve ver entradas como:

- `ospf-watcher-costs-changes`
- `ospf-watcher-updown-events`

![Kibana index template](../assets/kibana_index_template.png)

Em seguida, crie uma **data view** sobre os índices do watcher para
começar a explorar:

![Kibana data view](../assets/kibana_data_view.png)

## Explorando eventos

Depois que os dados começarem a fluir, os eventos brutos ficam
pesquisáveis no **Discover**:

=== "Mudanças de custo"

    ![OSPF cost change raw logs](../assets/cost-changes-raw-logs.png)

=== "Adjacência up/down"

    ![Host up/down raw logs](../assets/host-updown-raw-logs.png)

=== "Log de TE"

    ![Kibana IS-IS TE log](../assets/kibana_te_log.png)

Para TE, você pode filtrar por atributos como administrative group:

![Kibana TE log filtered by admin group](../assets/kibana_te_log_admin_group.png)

---

**Relacionado:** [Zabbix](zabbix.md) · [Webhooks e Slack](webhooks.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md)
