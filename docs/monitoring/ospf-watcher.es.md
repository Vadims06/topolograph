---
description: OSPF Watcher escucha el plano de control OSPF por GRE, Pure L2 o BGP-LS y envía a Topolograph los cambios de adyacencia, costo y red.
---

# OSPF Watcher

**OSPF Watcher** es una herramienta de monitoreo para cambios de topología OSPF.
Escucha de forma pasiva el plano de control de OSPF mediante una
[adyacencia GRE](../ingestion/gre.md), una
[adyacencia Pure L2](../ingestion/index.md#pure-l2-macvlan) o
[BGP-LS](../ingestion/bgp-ls.md), y él mismo envía cada cambio a Topolograph.

Topolograph 3 funciona con watcher 4.x. Para Topolograph 2.x use watcher 3.x
([README](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md)). Consulte
[dónde funcionan los watchers](index.md#where-watchers-work).

!!! tip "Runbook práctico"
    [Runbook de OSPF Watcher](https://topolograph.com/es/docs/rb-ospf): un cambio cada vez en un laboratorio containerlab, comprobado en Topolograph.

[:simple-github: vadims06/ospfwatcher](https://github.com/Vadims06/ospfwatcher){ .md-button }

## Eventos detectados

- Adyacencia de vecino OSPF **arriba/abajo**
- **Cambios de costo** de enlace OSPF
- Redes OSPF que **aparecen/desaparecen**
- **Atributos de TE** de OSPF (mediante opaque LSA o BGP-LS): grupo administrativo,
  ancho de banda máximo del enlace, ancho de banda máximo reservable, ancho de banda
  no reservado, métrica de TE por defecto y shared risk link group (SRLG)
- **Cambios de rol de nodo** en OSPF: un router que pasa a ser (o deja de ser) **ABR**
  (Area Border Router) o **ASBR** (AS Boundary Router), o que entra o sale de
  **max-metric** (stub router de [RFC 6987](https://datatracker.ietf.org/doc/html/rfc6987):
  todos los enlaces de tránsito se anuncian con la métrica máxima para desviar el
  tráfico de tránsito; el equivalente en OSPF del overload bit de IS-IS)

![Eventos en el grafo y en la línea de tiempo](../static/ui/events-timeline.png)

![Un cambio de costo de enlace resaltado en el grafo](../static/ui/cost-change-on-graph.png)

![Eventos agrupados por router en la línea de tiempo](../static/ui/events-by-router.png)

## Conectarlo

Añada el watcher en **Monitoreo** ([cómo instalar un watcher](index.md#deployment-sizes))
y elija el modo de conexión:

- [**GRE**](../ingestion/gre.md): una adyacencia OSPF sobre un túnel GRE.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): una adyacencia OSPF
  en un segmento del host del watcher.
- [**BGP-LS**](../ingestion/bgp-ls.md): el router exporta su base de datos OSPF al
  watcher.

## Laboratorio rápido (containerlab) { #quick-lab-containerlab }

Un laboratorio de routers FRR en `containerlab/ospf01` del
[repositorio del watcher](https://github.com/Vadims06/ospfwatcher) permite observar
cambios de OSPF sin hardware real. El
[runbook de OSPF Watcher](https://topolograph.com/es/docs/rb-ospf) lo recorre,
incluido cómo añadir su watcher en **Monitoreo**.

## Formato del registro de eventos { #event-log-format }

Watcher 3.x, y watcher 4.x instalado como paquete de Docker compose, también escriben
cada evento en un registro local como una línea separada por comas. El watcher de un
solo comando no escribe registro local. Un evento de host (adyacencia):

```text
2023-01-01T00:00:00Z,demo-watcher,host,10.10.10.4,down,10.10.10.5,01Jan2023_00h00m00s_7_hosts,0,1234,192.168.145.5
```

> `10.10.10.5` detectó que el host `10.10.10.4`, en la interfaz con
> `192.168.145.5`, en el área `0` / AS `1234`, quedó **abajo** en la marca
> de tiempo indicada.

Un evento de cambio de métrica:

```text
2023-01-01T00:00:00Z,demo-watcher,network,192.168.13.0/24,changed,old_cost:10,new_cost:12,10.10.10.1,01Jan2023_00h00m00s_7_hosts,0.0.0.0,1234,internal,0
```

> `10.10.10.1` detectó que la métrica de la red stub interna
> `192.168.13.0/24` cambió de `10` a `12`.

Un evento de cambio de flag de nodo:

```text
2023-01-01T00:00:00Z,demo-watcher,node,10.1.1.3,changed,attr:abr,old:0,new:1,10.1.1.3,01Jan2023_00h00m00s_7_hosts,0,1234
```

> `10.1.1.3` se anunció a sí mismo como **ABR** (`abr` `0` → `1`). Se emite
> un evento por cada flag cambiado (`abr`, `asbr`, `maxmetric` para OSPF;
> `overload`, `attached` para IS-IS). Entrar en max-metric también emite un
> evento `metric` por enlace, ya que el costo de cada enlace de tránsito
> salta a su máximo.

Estas líneas son las que se [exportan](index.md#exporting-events) a
[ELK](elk-kibana.md), [Zabbix](zabbix.md) y [Webhooks](webhooks.md).

## Modo de solo escucha (filtro de anuncios) { #listen-only-mode-xdp }

En los modos GRE y Pure L2 el Watcher ejecuta una instancia real de FRR, así que nunca
debe inyectar prefijos en su dominio OSPF. Un filtro eBPF en la interfaz del watcher
solo deja salir el Router LSA mínimo del propio watcher: un LS Update que anuncie más,
por ejemplo un `8.8.8.8/32` redistribuido como LSA 5 o una red stub adicional en LSA 1,
se descarta antes de salir. Hello, Database Description, LS Request y LS Ack pasan sin
cambios.

El filtro está siempre activo en el modo Pure L2. En el modo GRE está activo por
defecto, en **Avanzado** al añadir el watcher. Al arrancar, el watcher imprime una de
estas líneas:

```text
Announcement filter is attached to <interface>: only the watcher's own minimal Router LSA can leave
Announcement filter is off for this watcher
```

El modo BGP-LS no tiene FRR ni filtro.

## Solución de problemas { #troubleshooting }

El watcher imprime qué está esperando.

- `FRR does not have any neighbors, please set up the GRE tunnel or the L2 segment and build OSPF adjacency first.`
  Compruebe el túnel o el segmento y `show ip ospf neighbor` en el router. En el modo
  GRE, compruebe que el firewall del host permite GRE (protocolo IP 47).
- `FRR does not report an OSPF area yet, please enable OSPF on the GRE or L2 interface.`
  Habilite OSPF en el lado del router del túnel o del segmento.
- BGP-LS: no aparece la línea `BGP-LS session with <router> established`. Consulte
  [verificar la sesión](../ingestion/bgp-ls.md#3-verify-the-bgp-ls-session).

---

**Relacionado:** [IS-IS Watcher](isis-watcher.md) ·
[ELK / Kibana](elk-kibana.md) · [Zabbix](zabbix.md) · [Webhooks](webhooks.md)
