---
description: "Monitoreo en tiempo real con los Watchers OSPF, IS-IS y BMP: eventos detectados, modos GRE, Pure L2 y BGP-LS, instalación, estado del watcher y alertas."
---

# Monitoreo en Tiempo Real

Una instantánea de archivo de texto le dice cómo se ve la red *ahora*. Los
**Watchers** le dicen qué está *haciendo*: cada adyacencia que oscila, cada costo que
cambia, cada prefijo que aparece y desaparece, y convierten cada uno en un evento
que se puede buscar y sobre el que se puede alertar.

Hay tres Watchers, uno por protocolo, construidos sobre la misma arquitectura:

<div class="grid cards" markdown>

-   :material-router-network:{ .lg .middle } __OSPF Watcher__

    ---

    Monitorea los cambios de topología OSPF en vivo mediante GRE, Pure L2 o BGP-LS.

    [:octicons-arrow-right-24: OSPF Watcher](ospf-watcher.md)

-   :material-router-network:{ .lg .middle } __IS-IS Watcher__

    ---

    Lo mismo para IS-IS, incluidos los niveles L1/L2 e IPv6.

    [:octicons-arrow-right-24: IS-IS Watcher](isis-watcher.md)

-   :material-transit-connection-variant:{ .lg .middle } __BMP Watcher__

    ---

    Sesiones BGP, rutas y contexto de VPN y EVPN mediante una estación BMP pasiva.

    [:octicons-arrow-right-24: BMP Watcher](bmp-watcher.md)

</div>


## Dónde funcionan los watchers { #where-watchers-work }

Topolograph 3 funciona con OSPF e IS-IS Watcher 4.x; Topolograph 2.x con watcher 3.x
([OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
[IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

- Los watchers funcionan en topolograph.com y en un servidor autoalojado que esté
  [activado](../getting-started/activation.md).
- En un servidor autoalojado sin código de activación solo funciona el
  [BMP Watcher](bmp-watcher.md) en modo **Topology only**.
- Hasta 3 watchers por cuenta en topolograph.com, y por instalación en un servidor
  autoalojado. Los BMP Watchers en modo **Topology only** no cuentan.
- En topolograph.com el acceso a los watchers dura 1 año desde el primer watcher y se
  renueva con un botón. Al final los watchers se detienen; 30 días después se eliminan
  con sus grafos y eventos. Un servidor autoalojado no borra estos datos.

## Qué se ve en Topolograph

Los eventos de un watcher aparecen en el grafo y en su línea de tiempo, en la página
Monitoreo y en la pestaña Eventos de un grafo.

![Eventos en el grafo y en la línea de tiempo](../static/ui/events-timeline.png)

![Monitoreo: eventos por categoría en el periodo](../static/ui/monitoring-histogram.png)

![Búsqueda de eventos: la tabla filtrada por router, tipo de evento y periodo](../static/ui/event-search.png)

![El grafo en el momento de un evento](../static/ui/graph-at-event.png)

![Un cambio de costo de enlace resaltado en el grafo](../static/ui/cost-change-on-graph.png)

## Qué hace un Watcher

Un Watcher escucha de forma pasiva el plano de control del IGP, mediante una
[adyacencia GRE](../ingestion/gre.md), una
[adyacencia Pure L2](../ingestion/index.md#pure-l2-macvlan) o una
[sesión BGP-LS](../ingestion/bgp-ls.md). Él mismo envía la topología y cada cambio a
Topolograph. Topolograph almacena los eventos, mantiene el grafo actualizado y envía
sus alertas.

```mermaid
flowchart LR
    W[Watcher] -->|snapshot + eventos| T[Topolograph<br/>línea de tiempo + grafo]
    T --> A[Alertas<br/>webhook, Slack / Mattermost,<br/>Telegram, correo]
    W -.->|registro local de eventos,<br/>su propia exportación| E[ELK / Zabbix / WebHook]
```

![El Watcher recoge los cambios; Topolograph muestra el pasado, el presente y el futuro](../assets/functional-watcher-role.png)

El Watcher recoge cada cambio del plano de control. Topolograph los guarda como historial: muestra la topología en cualquier momento pasado, su estado actual y el resultado de un fallo o de un cambio de costo antes de que ocurra.

## Eventos detectados

Ambos Watchers detectan las mismas clases de cambio:

- **Adyacencia de vecino** arriba / abajo
- Cambios de **costo de enlace** (métrica anterior → nueva)
- **Redes/prefijos** que aparecen o desaparecen
- **Atributos de TE** añadidos, cambiados o eliminados: grupo administrativo, ancho
  de banda máximo/reservable/no reservado, métrica de TE
  (consulte [Traffic Engineering](../analysis/traffic-engineering.md))

IS-IS además agrupa todo por **nivel (L1/L2)**.

## Modos de conexión

La configuración de la conexión está en
[Cómo Obtener la Topología](../ingestion/index.md):

- [**Sesión GRE**](../ingestion/gre.md): un túnel GRE y una adyacencia de IGP.
- [**Sesión Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): una
  adyacencia de IGP en un segmento del host del watcher, sin túnel.
- [**Sesión BGP-LS**](../ingestion/bgp-ls.md): sin túnel y sin adyacencia; el watcher
  recibe lo que exporta el router.

## Instalar un watcher { #deployment-sizes }

Abra **Monitoreo**, pulse **+ Añadir watcher**, elija el tipo de watcher y el modo de
conexión, rellene los parámetros y elija la instalación:

| Instalación | Disponible en | Host del watcher | Registro local de eventos |
| --- | --- | --- | :---: |
| **Watcher de un solo comando** | topolograph.com | Linux x86_64 con sudo e iproute2; sin Docker | ❌ |
| **Paquete de Docker compose** | topolograph.com y autoalojado | Linux con sudo, Docker, Docker Compose v2, containerlab, git, curl, systemd | ✅ |

Ejecute el comando que muestra la página y después configure el router según el
ejemplo de la misma página. El comando del watcher de un solo comando contiene un
código que funciona una vez, durante 10 minutos.

## Por qué el watcher necesita root { #root }

El comando de instalación empieza por `sudo`, porque el watcher crea su propia red en el host:

| Modo | Para qué se necesita root |
| --- | --- |
| GRE, macvlan | un network namespace con el túnel GRE o macvlan, el filtro de anuncios, los procesos de FRR y la lectura de paquetes OSPF o IS-IS |
| BGP-LS | el directorio de estado, y TCP 179 cuando el router abre la sesión |

El watcher y su FRR se ejecutan como root hasta que se detienen. La instalación con Docker también necesita root para containerlab, el servicio systemd y, en modo GRE, las reglas de iptables.

Al detenerse, el watcher elimina el namespace, el túnel o macvlan y las reglas de iptables que añadió. Su token queda en el host para el siguiente arranque y solo root puede leerlo. El BMP Watcher no necesita root.

## Estado del watcher

La página **Monitoreo** lista sus watchers con tipo, modo, host, estado, último evento
y grafo.

| Estado | Significado |
| --- | --- |
| **esperando la conexión** | añadido, pero el watcher aún no ha contactado con Topolograph |
| **aún sin datos** | el watcher está en ejecución; no ha llegado ningún grafo |
| **conectado** | el watcher está en ejecución y tiene un grafo |
| **no conectado** | el watcher dejó de responder |

Cada watcher tiene su propio token. Los watchers de una cuenta aparecen juntos en
**Monitoreo**.

## Cuando Topolograph no es accesible

Un watcher 4.x necesita Topolograph para arrancar. Si la conexión se pierde más
tarde, guarda hasta 500 MB de cambios y los envía en orden cuando la conexión vuelve.
Un reinicio los descarta y envía un snapshot nuevo. Un watcher nunca se ejecuta más
allá del final de la activación; tras una renovación arranca de nuevo con un snapshot
nuevo.

## Alertas { #alerts }

Topolograph envía alertas sobre los eventos de los watchers por **Webhook**,
**Slack / Mattermost**, **Telegram** o **Correo electrónico**: **Ajustes** →
**Alertas** → **Añadir canal**, después **Añadir regla** (adyacencia caída, se perdió
la ruta por defecto, nodo en mantenimiento, poco ancho de banda libre en un enlace, o
una regla propia).

En un servidor autoalojado las entrega el servicio `alert-sender`; consulte
[Alertas](../reference/deployment.md#alerts) en Implementación.

## Exportación de eventos { #exporting-events }

Su propia exportación lee el registro local de eventos del watcher: watcher 3.x, o
watcher 4.x instalado como paquete de Docker compose.

<div class="grid cards" markdown>

-   :simple-elasticsearch:{ .lg .middle } __ELK / Kibana__

    ---

    Indexe eventos, búsquelos y construya paneles.

    [:octicons-arrow-right-24: ELK / Kibana](elk-kibana.md)

-   :material-bell-alert:{ .lg .middle } __Zabbix__

    ---

    Genere alarmas por eventos de adyacencia, costo y red.

    [:octicons-arrow-right-24: Zabbix](zabbix.md)

-   :material-webhook:{ .lg .middle } __Webhooks y Slack__

    ---

    Reciba notificaciones instantáneas en su herramienta de chat.

    [:octicons-arrow-right-24: Webhooks y Slack](webhooks.md)

</div>
