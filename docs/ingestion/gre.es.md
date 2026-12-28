---
description: "Modo GRE de los Watchers OSPF e IS-IS: una adyacencia sobre un túnel GRE transmite los cambios de estado de enlace a Topolograph en vivo, con un filtro de anuncios."
---

# Sesión GRE

En el **modo GRE**, un Watcher forma una adyacencia OSPF/IS-IS real con uno de sus
routers a través de un **túnel GRE** ([RFC 2784](https://datatracker.ietf.org/doc/html/rfc2784))
y envía cada cambio de estado de enlace a Topolograph. A diferencia de un archivo de
texto, es un flujo *en vivo*: el grafo y la línea de tiempo de eventos se actualizan
a medida que cambia la red.

```mermaid
flowchart LR
    R[Router] <-->|Túnel GRE<br/>adyacencia OSPF / IS-IS| W[Watcher<br/>FRR + filtro de anuncios]
    W -->|snapshot + eventos| T[Topolograph]
```

## Cómo funciona

- El Watcher ejecuta FRR en su propio espacio de nombres de red, así que no cambia el
  enrutamiento del host ni el de otros watchers.
- FRR forma una adyacencia OSPF o IS-IS con su router a través del túnel, y el router
  le inunda su base de datos de estado de enlace como a cualquier vecino.
- El Watcher convierte cada cambio en un evento para Topolograph.

!!! warning "El Watcher es pasivo"
    Un filtro de anuncios en el túnel del watcher descarta todo lo que FRR anunciaría
    más allá de la propia red del túnel del watcher. Consulte
    [Modo de solo escucha](../monitoring/ospf-watcher.md#listen-only-mode-xdp).

## 1. Añadir el watcher

En **Monitoreo**, pulse **+ Añadir watcher**, elija **OSPF Watcher** o **IS-IS
Watcher**, después **GRE**, y rellene las direcciones. Ejecute en el host del watcher
el comando que muestra la página. Consulte
[cómo instalar un watcher](../monitoring/index.md#deployment-sizes).

El host necesita el módulo del kernel `ip_gre`, y su firewall debe permitir GRE
(protocolo IP 47) desde el router. El paquete de Docker compose necesita además
`iptables` y `conntrack`.

## 2. Configurar el túnel en el router

La página muestra la configuración con sus direcciones ya rellenadas. Un ejemplo de
Cisco IOS para OSPF:

```text
interface Tunnel0
 ip address <tunnel-ip-on-router> 255.255.255.252
 tunnel mode gre ip
 tunnel source <router-ip>
 tunnel destination <watcher-host-ip>
 ip ospf <process-id> area <area>
 ip ospf network point-to-point
```

Para IS-IS use `ip router isis <name>` e `isis network point-to-point` en el túnel.

## 3. Verificar la adyacencia

En el router:

```text
show ip ospf neighbor      # OSPF
show isis neighbor         # IS-IS
```

El watcher aparece como vecino, y en **Monitoreo** su estado pasa a **conectado**. Si
no es así, consulte Solución de problemas en la página de
[OSPF Watcher](../monitoring/ospf-watcher.md#troubleshooting).

## GRE frente a BGP-LS

El modo GRE necesita un túnel y una adyacencia de IGP por cada área OSPF o área L1 de
IS-IS. Si sus routers pueden exportar la topología por **BGP-LS**, ese modo no
necesita ninguno de los dos. Si el host del watcher tiene una interfaz en el segmento
L2 del router, [Pure L2 (macvlan)](index.md#pure-l2-macvlan) no necesita túnel.

[:octicons-arrow-right-24: Comparar con BGP-LS](bgp-ls.md)

Para Topolograph 2.x (watcher 3.x), siga el README de
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) o de
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Siguiente:** vea qué hace el Watcher con el flujo →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
