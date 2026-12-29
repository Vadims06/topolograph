---
description: "Las cuatro formas de enviar la base de estado de enlace OSPF o IS-IS a Topolograph: un archivo de texto o un watcher por GRE, Pure L2 (macvlan) o BGP-LS, con comparativa."
---

# Cómo Obtener la Topología

Todo lo que hace Topolograph comienza con su base de datos de estado de
enlace. Hay cuatro formas de introducirla: elija la que se ajuste al nivel de
implicación que desee tener.

```mermaid
flowchart LR
    subgraph Network["Red"]
      R[Router<br/>OSPF / IS-IS]
    end
    R -->|copiar/pegar<br/>show ... database| F[Archivo de texto]
    R -->|adyacencia OSPF/IS-IS<br/>sobre GRE| W1[Watcher]
    R -->|adyacencia OSPF/IS-IS<br/>en el segmento L2| W3[Watcher]
    R -->|sesión BGP-LS| W2[Watcher]
    F --> T[Topolograph]
    W1 --> T
    W3 --> T
    W2 --> T
```

## Elegir un método

<div class="grid cards" markdown>

-   :material-file-document-outline:{ .lg .middle } __Carga de archivo de texto__

    ---

    Copie la salida de `show ... database` de **un** router y súbala. Nada
    que implementar; nada que toque la red.

    **Ideal para:** auditorías, análisis puntuales, planificación offline de
    escenarios hipotéticos.

    [:octicons-arrow-right-24: Carga de archivo de texto](text-file.md)

-   :material-tunnel:{ .lg .middle } __Sesión GRE__

    ---

    Un Watcher forma una adyacencia OSPF/IS-IS mediante un **túnel GRE** y
    reenvía los cambios de estado de enlace en vivo. Funciona con cualquier
    router que pueda construir un túnel GRE.

    **Ideal para:** monitoreo continuo de una red existente.

    [:octicons-arrow-right-24: Sesión GRE](gre.md)

-   :material-ethernet:{ .lg .middle } __Sesión Pure L2 (macvlan)__

    ---

    Un Watcher se une a una interfaz existente del host con una segunda dirección
    MAC y forma una adyacencia OSPF/IS-IS en ese segmento. **Sin túnel.**

    [:octicons-arrow-right-24: Pure L2 (macvlan)](#pure-l2-macvlan)

-   :material-transit-connection-variant:{ .lg .middle } __Sesión BGP-LS__

    ---

    El router exporta su topología OSPF/IS-IS al Watcher mediante **BGP-LS**.
    **Sin túnel y sin adyacencia de IGP.**

    **Ideal para:** routers que ya admiten BGP-LS.

    [:octicons-arrow-right-24: Sesión BGP-LS](bgp-ls.md)

</div>

## De un vistazo

| | Archivo de texto | Sesión GRE | Sesión Pure L2 | Sesión BGP-LS |
| --- | --- | --- | --- | --- |
| Actualizaciones en vivo | ❌ solo instantánea | ✅ | ✅ | ✅ |
| Implementar un Watcher | ❌ | ✅ | ✅ | ✅ |
| Túnel requerido | — | ✅ GRE | ❌ | ❌ |
| Configuración del router | ninguna | túnel GRE + OSPF/IS-IS | OSPF/IS-IS punto a punto en la interfaz | exportación BGP-LS |
| Transporta atributos de TE | ✅ (opaque LSA) | ✅ | ✅ | ✅ |
| Bueno para monitoreo/alertas | ❌ | ✅ | ✅ | ✅ |

!!! tip "Carga programática"
    Todos los métodos colocan una instantánea de topología en el mismo lugar.
    También puede enviar el texto de la LSDB mediante la
    [API REST y el SDK de Python](../automation/python-sdk.md), incluida la
    recolección automática desde dispositivos por SSH.

## Pure L2 (macvlan) { #pure-l2-macvlan }

- **Host del watcher:** una interfaz en el segmento L2 del router, por ejemplo
  `ens192` o la interfaz VLAN `ens192.100`, y el módulo del kernel `macvlan`. Un
  watcher por interfaz padre.
- **Switch o hipervisor:** el puerto debe aceptar la segunda dirección MAC del watcher
  (en VMware: modo promiscuo o transmisiones falsificadas).
- **Router:** tipo de red punto a punto en la interfaz de ese segmento
  ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)):
  `ip ospf network point-to-point` o `isis network point-to-point`, y la misma MTU
  que en el lado del watcher.

Añada un watcher en **Monitoreo**, elija **Pure L2 (macvlan)** y use el ejemplo de
router que muestra la página. El filtro de anuncios está siempre activo en este modo.

## ¿Y el monitoreo?

Las sesiones GRE, Pure L2 y BGP-LS las ejecutan **OSPF Watcher** e **IS-IS
Watcher**. Un Watcher alimenta el grafo y registra cada cambio como un evento que
puede buscar y sobre el que puede recibir alertas, consulte
[Monitoreo en Tiempo Real](../monitoring/index.md).
