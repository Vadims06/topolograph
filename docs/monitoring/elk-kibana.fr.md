---
description: Envoyer les événements des Watchers OSPF et IS-IS vers Elasticsearch via Logstash ou Fluent Bit et explorer historique, recherches et tableaux de bord dans Kibana.
---

# Intégration ELK / Kibana

!!! note "Watchers concernés"
    OSPF et IS-IS Watcher **3.x** (Topolograph 2.x), et watcher **4.x** installé
    en **bundle docker compose**, qui écrit un journal d'événements local tant
    qu'il est connecté à Topolograph. Le watcher en une commande n'écrit pas de
    journal local.

Pour la recherche full-text, les tableaux de bord et l'historique de long
terme des événements de topologie, envoyez la sortie du Watcher vers
l'**Elastic Stack (ELK)**. **Logstash** (ou **Fluent Bit**) transmet
chaque événement ; **Elasticsearch** l'indexe ; **Kibana** vous permet de
l'explorer.

Les événements se consultent aussi dans Topolograph lui-même, sans ELK.

## Pipeline

```mermaid
flowchart LR
    W[OSPF / IS-IS Watcher] --> LS[Logstash / Fluent Bit]
    LS --> ES[Elasticsearch]
    ES --> K[Kibana]
```

!!! info "Logstash vs Fluent Bit"
    Logstash indexe dans Elasticsearch et alimente Zabbix ; Fluent Bit est un
    expéditeur plus léger avec une sortie HTTP/WebHook uniquement. Ils envoient
    des payloads HTTP dans des formats différents. Les commandes qui les
    démarrent diffèrent selon le watcher, voir les guides
    [OSPF](https://github.com/Vadims06/ospfwatcher/blob/compose-v4.0.0/docs/exporters.md) et
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/main/docs/exporters.md)
    (3.x : [OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
    [IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

## Connecter votre ELK

Si vous exploitez déjà ELK, définissez `ELASTIC_IP` dans le `.env` du
Watcher et décommentez le bloc Elastic dans
`logstash/pipeline/logstash.conf`. Pour un ELK avec la sécurité activée, créez
les index templates depuis `logstash/index_template/` comme le décrit le guide du
dépôt.

Pas encore d'ELK ? Lancez-en un à partir de
[docker-elk](https://github.com/deviantony/docker-elk). Pour une démo,
réglez la licence sur basic et désactivez la sécurité dans
`docker-elk/elasticsearch/config/elasticsearch.yml` :

```yaml
xpack.license.self_generated.type: basic
xpack.security.enabled: false
```

!!! tip "La sortie Elastic bloque les autres sorties en cas d'échec"
    Si la sortie Elastic ne peut pas atteindre son hôte, elle bloque les
    *autres* sorties et continue de réessayer, indépendamment de
    `EXPORT_TO_ELASTICSEARCH_BOOL`. N'activez (ne décommentez) la
    configuration Elastic que lorsque vous avez réellement ELK en cours
    d'exécution.

## Configuration de Kibana

Les **index templates** sont créés par le conteneur
index-creator. Sous **Management → Stack Management → Index Management →
Index Templates**, vous devriez voir des entrées telles que :

- `ospf-watcher-costs-changes`
- `ospf-watcher-updown-events`

![Kibana index template](../assets/kibana_index_template.png)

Créez ensuite une **data view** sur les index du watcher pour commencer à
explorer :

![Kibana data view](../assets/kibana_data_view.png)

## Explorer les événements

Une fois les données en train de circuler, les événements bruts sont
consultables dans **Discover** :

=== "Changements de coût"

    ![OSPF cost change raw logs](../assets/cost-changes-raw-logs.png)

=== "Adjacence up/down"

    ![Host up/down raw logs](../assets/host-updown-raw-logs.png)

=== "Log TE"

    ![Kibana IS-IS TE log](../assets/kibana_te_log.png)

Pour le TE, vous pouvez filtrer par attributs tels que le groupe
administratif :

![Kibana TE log filtered by admin group](../assets/kibana_te_log_admin_group.png)

---

**Voir aussi :** [Zabbix](zabbix.md) · [Webhooks et Slack](webhooks.md) ·
[Ingénierie de trafic](../analysis/traffic-engineering.md)
