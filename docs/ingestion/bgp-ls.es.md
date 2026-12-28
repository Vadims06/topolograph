---
description: "Modo BGP-LS de los Watchers OSPF e IS-IS (RFC 9552): el router exporta su base de datos de estado de enlace al watcher, sin túnel GRE ni adyacencia de IGP."
---

# Sesión BGP-LS

**BGP-LS** (BGP Link-State, [RFC 9552](https://datatracker.ietf.org/doc/html/rfc9552))
permite que un router exporte su base de datos de estado de enlace OSPF o IS-IS a
BGP. En el **modo BGP-LS** el Watcher la recibe y alimenta Topolograph **sin un túnel
GRE ni una adyacencia de IGP**.

## Cómo funciona

```mermaid
flowchart LR
    R[Router<br/>OSPF / IS-IS] <-->|Sesión BGP-LS<br/>TCP 179| W[Watcher<br/>OSPF / IS-IS]
    W -->|snapshot + eventos| T[Topolograph]
```

El propio Watcher establece la sesión BGP con el router. Recibe lo que el router
exporta, envía la topología a Topolograph y después envía cada cambio como un evento.

## 1. Añadir el watcher

En **Monitoreo**, pulse **+ Añadir watcher**, elija **OSPF Watcher** o **IS-IS
Watcher**, después **BGP-LS**. Indique la dirección del router, los números de AS del
router y del watcher y el router-id del watcher, y ejecute el comando que muestra la
página. Consulte [cómo instalar un watcher](../monitoring/index.md#deployment-sizes).

Por defecto el watcher se conecta al puerto TCP 179 del router. Con **Passive mode**
(en Avanzado) es el router quien se conecta al puerto TCP 179 del host del watcher:
permítalo solo desde la dirección del router; un watcher pasivo por host.

## 2. Configurar BGP-LS en el router

Habilite la familia de direcciones de estado de enlace de BGP hacia el host del
watcher y exporte a ella la base de datos del IGP. La página **+ Añadir watcher**
muestra un ejemplo (Cisco IOS-XR para OSPF, Juniper Junos para IS-IS). En IOS-XR:

```text
router ospf 1
 distribute link-state
!
router bgp <router-as>
 address-family link-state link-state
 !
 neighbor <watcher-host-ip>
  remote-as <watcher-as>
  ! para eBGP: ebgp-multihop 255
  address-family link-state link-state
```

## 3. Verificar la sesión BGP-LS { #3-verify-the-bgp-ls-session }

El watcher imprime

```text
BGP-LS session with <router> established
```

La topología llega cuando se ha recogido la exportación del router, y en
**Monitoreo** el watcher pasa a **conectado**. Si la línea no aparece, compruebe en
el router que el vecino está arriba en la familia de direcciones de estado de enlace
y que el puerto TCP 179 está abierto.

## Traffic Engineering sobre BGP-LS

BGP-LS transporta los atributos TE de los enlaces: grupo administrativo/color, ancho
de banda máximo y reservable, ancho de banda no reservado y la métrica TE por defecto
([RFC 9552, sección 5.3.2](https://datatracker.ietf.org/doc/html/rfc9552#section-5.3.2)).
Consulte [Traffic Engineering](../analysis/traffic-engineering.md).

## BGP-LS frente a GRE

| | GRE | BGP-LS |
| --- | --- | --- |
| Requiere túnel | ✅ GRE | ❌ |
| Adyacencia de IGP | ✅ | ❌ |
| Función del router | GRE + OSPF/IS-IS | exportación BGP-LS |
| Qué ve el watcher | el área o nivel de su adyacencia | lo que exporta el router |

[:octicons-arrow-right-24: Comparar con GRE](gre.md)

Para Topolograph 2.x (watcher 3.x), siga el README de
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) o de
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Siguiente:** vea qué hace el Watcher con el flujo →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
