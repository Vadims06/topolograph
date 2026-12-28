---
description: IS-IS Watcher escucha el plano de control IS-IS por GRE, Pure L2 o BGP-LS y envía a Topolograph los cambios de adyacencia, costo, red y TE.
---

# IS-IS Watcher

**IS-IS Watcher** es la contraparte de [OSPF Watcher](ospf-watcher.md) para IS-IS.
Escucha de forma pasiva el plano de control de IS-IS mediante una
[adyacencia GRE](../ingestion/gre.md), una
[adyacencia Pure L2](../ingestion/index.md#pure-l2-macvlan) o
[BGP-LS](../ingestion/bgp-ls.md), y él mismo envía cada cambio a Topolograph.

Topolograph 3 funciona con watcher 4.x. Para Topolograph 2.x use watcher 3.x
([README](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)). Consulte
[dónde funcionan los watchers](index.md#where-watchers-work).

!!! tip "Runbook práctico"
    [Runbook de IS-IS Watcher](https://topolograph.com/es/docs/rb-isis): un cambio cada vez en un laboratorio containerlab, comprobado en Topolograph.

[:simple-github: vadims06/isiswatcher](https://github.com/Vadims06/isiswatcher){ .md-button }

## Eventos detectados

- Adyacencia de vecino IS-IS **arriba/abajo**
- **Cambios de costo** de enlace IS-IS
- Redes IS-IS que **aparecen/desaparecen**
- **Atributos de TE** de IS-IS: grupo administrativo, ancho de banda máximo del
  enlace, ancho de banda máximo reservable, ancho de banda no reservado, métrica de
  TE por defecto y shared risk link group (SRLG)
- **Flags de nodo** de IS-IS: transiciones de **overload (OL)** y **attached (ATT)**

Todo se agrupa por **nivel de IS-IS (L1/L2)** en la línea de tiempo:

![La página Monitoreo con eventos del watcher](../static/ui/monitoring-histogram.png)

!!! example "Cómo se ven los niveles"
    Una captura típica podría mostrar: un cambio de métrica en un enlace que
    aparece como **registros duplicados tanto para L1 como para L2**; un
    router que cae **solo para L2** después de aplicar
    `isis circuit-type level-1`; un cambio de métrica posterior visto
    **solo en L1**; y una nueva red stub que aparece **en L2**.

## Conectarlo

Añada el watcher en **Monitoreo** ([cómo instalar un watcher](index.md#deployment-sizes))
y elija el modo de conexión:

- [**GRE**](../ingestion/gre.md): una adyacencia IS-IS sobre un túnel GRE.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): una adyacencia IS-IS
  en un segmento del host del watcher. Configure `isis network point-to-point` en el
  router ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)): en un segmento
  de difusión uno de los lados pasa a ser DIS, y la prioridad 0 no lo impide.
- [**BGP-LS**](../ingestion/bgp-ls.md): el router exporta su base de datos IS-IS al
  watcher.

En los modos GRE y Pure L2 un filtro de anuncios solo deja salir el LSP mínimo del
propio watcher. Está siempre activo en el modo Pure L2 y activo por defecto en el modo
GRE.

!!! warning "Una adyacencia por cada ámbito de inundación"
    IS-IS inunda Level 1 dentro de un área y Level 2 por el backbone. En el modo GRE o
    Pure L2 un watcher solo ve lo que se inunda en su adyacencia, así que añada un
    watcher por cada área L1 que quiera monitorear. En el modo BGP-LS ve lo que
    exporta el router.

## Soporte de TLV y métricas

IS-IS Watcher analiza tanto las métricas de estilo antiguo (narrow) como las de estilo
nuevo (wide) y admite alcanzabilidad IPv6. Los TLV que entiende, y la matriz de
compatibilidad por proveedor, se resumen en la página
[Proveedores compatibles](../reference/supported-vendors.md#is-is-tlv-support).

TLV clave: IS Reachability (2), Extended IS Reachability (22), IPv4 Internal/
Extended Reachability (128/135) e IPv6 Reachability (236).

## Laboratorio rápido (containerlab)

Un laboratorio en `containerlab/isis01` del
[repositorio del watcher](https://github.com/Vadims06/isiswatcher) permite probar el
monitoreo de IS-IS de extremo a extremo. El
[runbook de IS-IS Watcher](https://topolograph.com/es/docs/rb-isis) lo recorre,
incluido cómo añadir su watcher en **Monitoreo**.

## Formato del registro de eventos

Watcher 3.x, y watcher 4.x instalado como paquete de Docker compose, también escriben
un registro local de eventos con los mismos registros separados por comas que OSPF
Watcher, más el **nivel** de IS-IS. Consulte el
[formato de registro de OSPF Watcher](ospf-watcher.md#event-log-format) para ver
ejemplos, y la [exportación de eventos](index.md#exporting-events). El watcher de un
solo comando no escribe registro local.

---

**Relacionado:** [OSPF Watcher](ospf-watcher.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md) ·
[ELK / Kibana](elk-kibana.md)
