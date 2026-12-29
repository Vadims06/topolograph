---
description: "Supervision en temps réel avec les Watchers OSPF, IS-IS et BMP : événements détectés, modes GRE, Pure L2 et BGP-LS, installation, état des watchers et alertes."
---

# Surveillance en temps réel

Un instantané de fichier texte vous montre à quoi ressemble le réseau
*maintenant*. Les **Watchers** vous montrent ce qu'il *fait* (chaque adjacence
qui flappe, chaque coût qui change, chaque préfixe qui apparaît et disparaît) et
transforment chaque changement en un événement consultable et générateur
d'alertes.

Il existe trois Watchers, un par protocole, construits sur la même
architecture :

<div class="grid cards" markdown>

-   :material-router-network:{ .lg .middle } __OSPF Watcher__

    ---

    Surveille les changements de topologie OSPF en direct via GRE, Pure L2 ou
    BGP-LS.

    [:octicons-arrow-right-24: OSPF Watcher](ospf-watcher.md)

-   :material-router-network:{ .lg .middle } __IS-IS Watcher__

    ---

    La même chose pour IS-IS, y compris les niveaux L1/L2 et IPv6.

    [:octicons-arrow-right-24: IS-IS Watcher](isis-watcher.md)

-   :material-transit-connection-variant:{ .lg .middle } __BMP Watcher__

    ---

    Sessions BGP, routes et contexte VPN et EVPN via une station BMP passive.

    [:octicons-arrow-right-24: BMP Watcher](bmp-watcher.md)

</div>


## Où fonctionnent les watchers { #where-watchers-work }

Topolograph 3 fonctionne avec OSPF et IS-IS Watcher 4.x ; Topolograph 2.x avec
les watchers 3.x ([OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
[IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

- Les watchers fonctionnent sur topolograph.com et sur un serveur auto-hébergé
  qui a été [activé](../getting-started/activation.md).
- Sur un serveur auto-hébergé sans code d'activation, seul le
  [BMP Watcher](bmp-watcher.md) en mode **Topology only** fonctionne.
- Jusqu'à 3 watchers par compte sur topolograph.com, et par installation sur un
  serveur auto-hébergé. Les BMP Watchers en mode **Topology only** ne sont pas
  comptés.
- Sur topolograph.com, l'accès aux watchers dure 1 an à partir du premier watcher
  et se renouvelle avec un bouton. À son terme, les watchers s'arrêtent ; 30 jours
  plus tard, ils sont supprimés avec leurs graphes et leurs événements. Un serveur
  auto-hébergé ne supprime pas ces données.

## Ce que l'on voit dans Topolograph

Les événements d'un watcher apparaissent sur le graphe et sur sa chronologie, dans la page Supervision et dans l'onglet Événements d'un graphe.

![Événements sur le graphe et sur la chronologie](../static/ui/events-timeline.png)

![Supervision : événements par catégorie sur la période](../static/ui/monitoring-histogram.png)

![Recherche d'événements : le tableau filtré par routeur, type d'événement et période](../static/ui/event-search.png)

![Le graphe au moment d'un événement](../static/ui/graph-at-event.png)

![Un changement de coût de lien mis en évidence sur le graphe](../static/ui/cost-change-on-graph.png)

## Ce que fait un Watcher

Un Watcher écoute passivement le plan de contrôle de l'IGP, via une
[adjacence GRE](../ingestion/gre.md), une [adjacence Pure L2](../ingestion/index.md#pure-l2-macvlan)
ou une [session BGP-LS](../ingestion/bgp-ls.md). Il envoie lui-même la topologie
et chaque changement à Topolograph. Topolograph enregistre les événements, tient
le graphe à jour et envoie vos alertes.

```mermaid
flowchart LR
    W[Watcher] -->|instantané + événements| T[Topolograph<br/>chronologie + graphe]
    T --> A[Alertes<br/>webhook, Slack / Mattermost,<br/>Telegram, e-mail]
    W -.->|journal d'événements local,<br/>votre propre export| E[ELK / Zabbix / WebHook]
```

![Le Watcher collecte les changements ; Topolograph montre le passé, le présent et le futur](../assets/functional-watcher-role.png)

Le Watcher collecte chaque changement du plan de contrôle. Topolograph les conserve comme historique : il montre la topologie à tout moment passé, son état actuel et l'effet d'une panne ou d'un changement de coût avant qu'il ne se produise.

## Événements détectés

Les deux Watchers détectent les mêmes classes de changements :

- Adjacence de **voisin** en service / hors service
- Changements de **coût de lien** (ancienne → nouvelle métrique)
- **Réseaux/préfixes** apparaissant ou disparaissant
- **Attributs TE** ajoutés, modifiés ou supprimés : groupe administratif, bande
  passante maximale/réservable/non réservée, métrique TE
  (voir [Ingénierie de trafic](../analysis/traffic-engineering.md))

IS-IS regroupe en plus tout par **niveau (L1/L2)**.

## Modes de connexion

La mise en place de la connexion se trouve sous
[Importer la topologie](../ingestion/index.md) :

- [**Session GRE**](../ingestion/gre.md) : un tunnel GRE et une adjacence IGP.
- [**Session Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan) : une
  adjacence IGP sur un segment de l'hôte du watcher, sans tunnel.
- [**Session BGP-LS**](../ingestion/bgp-ls.md) : ni tunnel ni adjacence ; le
  watcher reçoit ce que le routeur exporte.

## Installer un watcher { #deployment-sizes }

Ouvrez **Supervision**, appuyez sur **+ Ajouter un watcher**, choisissez le type
de watcher et le mode de connexion, renseignez les paramètres et choisissez
l'installation :

| Installation | Disponible sur | Hôte du watcher | Journal d'événements local |
| --- | --- | --- | :---: |
| **Watcher en une commande** | topolograph.com | Linux x86_64 avec sudo et iproute2 ; sans Docker | ❌ |
| **Bundle docker compose** | topolograph.com et auto-hébergé | Linux avec sudo, Docker, Docker Compose v2, containerlab, git, curl, systemd | ✅ |

Exécutez la commande affichée par la page, puis configurez le routeur à partir de
l'exemple sur la même page. La commande du watcher en une commande contient un
code qui fonctionne une seule fois, pendant 10 minutes.

## Pourquoi le watcher a besoin de root { #root }

La commande d'installation commence par `sudo`, car le watcher crée son propre réseau sur l'hôte :

| Mode | Ce qui exige root |
| --- | --- |
| GRE, macvlan | un network namespace avec le tunnel GRE ou le macvlan, le filtre d'annonces, les processus FRR, la lecture des paquets OSPF ou IS-IS |
| BGP-LS | le répertoire d'état, et TCP 179 lorsque le routeur ouvre la session |

Le watcher et son FRR s'exécutent en root jusqu'à leur arrêt. L'installation avec Docker exige aussi root pour containerlab, le service systemd et, en mode GRE, les règles iptables.

À l'arrêt, le watcher supprime le namespace, le tunnel ou le macvlan et les règles iptables qu'il a ajoutées. Son jeton reste sur l'hôte pour le démarrage suivant, lisible par root uniquement. Le BMP Watcher n'a pas besoin de root.

## État des watchers

La page **Supervision** liste vos watchers avec le type, le mode, l'hôte, le
statut, le dernier événement et le graphe.

| Statut | Signification |
| --- | --- |
| **en attente de connexion** | ajouté, mais le watcher n'a pas encore contacté Topolograph |
| **pas encore de données** | le watcher tourne ; aucun graphe n'est arrivé |
| **connecté** | le watcher tourne et a un graphe |
| **non connecté** | le watcher ne répond plus |

Chaque watcher a son propre jeton. Les watchers d'un même compte apparaissent
ensemble sur **Supervision**.

## Quand Topolograph est injoignable

Un watcher 4.x a besoin de Topolograph pour démarrer. Si la connexion est perdue
ensuite, il conserve jusqu'à 500 Mo de changements et les envoie dans l'ordre au
retour de la connexion. Un redémarrage les supprime et envoie un nouvel
instantané. Un watcher ne tourne jamais au-delà de la fin de l'activation ; après
un renouvellement, il redémarre avec un nouvel instantané.

## Alertes { #alerts }

Topolograph envoie des alertes sur les événements des watchers par **Webhook**,
**Slack / Mattermost**, **Telegram** ou **E-mail** : **Paramètres** → **Alertes**
→ **Ajouter un canal**, puis **Ajouter une règle** (adjacence tombée, route par
défaut perdue, nœud passé en maintenance, peu de bande passante libre sur un
lien, ou une règle personnalisée).

Sur un serveur auto-hébergé, le service `alert-sender` les distribue ; voir
[Alertes](../reference/deployment.md#alerts) dans Déploiement.

## Exporter les événements { #exporting-events }

Votre propre export lit le journal d'événements local du watcher : watcher 3.x,
ou watcher 4.x installé en bundle docker compose.

<div class="grid cards" markdown>

-   :simple-elasticsearch:{ .lg .middle } __ELK / Kibana__

    ---

    Indexez les événements, recherchez-les, et construisez des tableaux de
    bord.

    [:octicons-arrow-right-24: ELK / Kibana](elk-kibana.md)

-   :material-bell-alert:{ .lg .middle } __Zabbix__

    ---

    Déclenchez des alarmes sur les événements d'adjacence, de coût et de
    réseau.

    [:octicons-arrow-right-24: Zabbix](zabbix.md)

-   :material-webhook:{ .lg .middle } __Webhooks et Slack__

    ---

    Recevez des notifications instantanées dans votre outil de discussion.

    [:octicons-arrow-right-24: Webhooks et Slack](webhooks.md)

</div>
