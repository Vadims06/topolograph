---
description: "Segment Routing IS-IS leído de la LSDB: localizadores SRv6, SID End.X y End.DT4/DT6/DT46 (RFC 9352), SR-MPLS (RFC 8667) y la lista de SID SRv6 de una ruta."
---

# Segment Routing (SR)

Topolograph lee el Segment Routing de IS-IS a partir de una LSDB cargada:
**SRv6** (RFC 9352) y **SR-MPLS** (RFC 8667). Muestra qué SID anuncia cada
router y cada enlace, y construye la lista de SID SRv6 de una ruta. Requiere
Topolograph 3.0.23 o posterior.

!!! tip "Runbook práctico"
    [Runbook de SRv6](https://topolograph.com/es/docs/rb-srv6): un cambio cada vez en un laboratorio containerlab, comprobado en Topolograph.

!!! tip "Pruébelo en la demo"
    La demo que se abre en la primera visita incluye un grafo IS-IS con SRv6:
    locators, SID End.X y SID de servicio End.DT4/DT6/DT46.

## Qué lee Topolograph { #what-topolograph-reads }

| Elemento | Pertenece a | Nombre en la API | Definido en |
| --- | --- | --- | --- |
| Capacidades de SR: SRGB, SRLB, algoritmos, Node MSD | nodo, por nivel | `router_capabilities` | RFC 8667 §3, RFC 8491 |
| Capacidades de SRv6 (flag O) | nodo, por nivel | `router_capabilities` | RFC 9352 §2 |
| Locator SRv6 con sus SID End (End, End.DT4, End.DT6, End.DT46) | nodo, por nivel y topología | `srv6_locators` | RFC 9352 §7, RFC 8986 |
| SID SRv6 End.X y LAN End.X | enlace, por nivel | `srv6_end_x` | RFC 9352 §8 |
| Adj-SID y LAN Adj-SID | enlace, por nivel | `adj_sids` | RFC 8667 §2.2 |
| Prefix-SID | red | `prefix_sids` | RFC 8667 §2.1 |

Cada SID lleva la topología en la que se anunció (`mt_id`, RFC 5120).

## Por proveedor { #sr-by-vendor }

Basta el comando IS-IS habitual de cada proveedor, vea
[Proveedores compatibles](../reference/supported-vendors.md#is-is).

| Proveedor | SRv6 | SR-MPLS |
| --- | --- | --- |
| Cisco IOS XR | Locators (los SID End no se imprimen) | |
| Nokia SR OS | | SRGB, algoritmos, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| FRRouting | Capacidades, locators, SID End, End.X, LAN End.X; NEXT-CSID uN, uA, uDT4/DT6/DT46 (3.0.24) | SRGB, SRLB, algoritmos, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| Huawei | Capacidades, locators, SID End, End.X | Adj-SID |
| ZTE | Capacidades, locators, SID End, End.X | |

Una celda vacía significa que el parser aún no lee eso de esa salida.
Comparta una muestra de LSDB para añadirlo.

## En el grafo

- **Tarjeta del router**: las filas **SRv6** y **Locators** enumeran los
  locators y los SID End; los SID de servicio se agrupan por comportamiento
  (End.DT4, End.DT6, End.DT46).
- **Tarjeta del enlace**: la fila **End.X**.
- **Tablas**: la columna **Locator** de la tabla de routers y la columna
  **End.X SID** de la tabla de enlaces.
- La **búsqueda** por **SID** encuentra el router cuyo locator contiene el SID
  y el enlace del que es End.X.
- La **capa MT** muestra las topologías de cada enlace. Un enlace que solo está
  en la topología IPv6 queda fuera de las rutas de la topología estándar.

Los valores de SR-MPLS (SRGB, Prefix-SID, Adj-SID) están en la API.

## Lista de SID SRv6 de una ruta { #srv6-sid-list }

Cuando el grafo incluye SRv6, cada ruta más corta recibe una **Lista de SID
SRv6** en dos formas:

- **Mínima**: SID de nodo donde la ruta más corta del IGP sigue la ruta, SID
  End.X donde se saldría de ella.
- **Estricta**: el SID End.X de cada salto y, después, el SID de nodo del
  destino.

Las listas se construyen en la topología más baja en la que todos los routers
de la ruta tienen un locator. Una lista queda vacía (`null`) cuando no se
anuncia un SID necesario; la lista estricta también queda vacía cuando un salto
tiene varios enlaces paralelos de igual coste.

La API pública las devuelve como `sid_lists`, una entrada por ruta. Cada SID
lleva además su comportamiento y los routers a los que pertenece, omitidos a
continuación:

```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://topolograph.com/api/graph/<graph_time>/path/router1/router6
```

```json
{
  "spt_path_nodes_name_as_ll_in_ll": [["router1", "router3", "router6"]],
  "cost": 20,
  "sid_lists": [{
    "mt_id": 2,
    "minimal": [{"sid": "fc00:0:6::"}],
    "strict": [
      {"sid": "fc00:0:1:1::"},
      {"sid": "fc00:0:3:4::"},
      {"sid": "fc00:0:6::"}
    ]
  }]
}
```

Con el [Python SDK](../automation/python-sdk.md) (0.6.0 o posterior):

```python
path = graph.paths.shortest("router1", "router6")
for sid_list in path.sid_lists or []:
    print([sid["sid"] for sid in sid_list["minimal"] or []])
```

## Tipo de ruta SR { #sr-path-type }

Requiere Topolograph 3.0.24 o posterior. En un grafo con SRv6, **Rutas** ofrece
el tipo de ruta **SR**. **Desde** es el router de cabecera, el que añade la
cabecera.

- **Desde + Hasta**: la ruta más corta de IGP con sus listas de SID. La tarjeta
  de la ruta muestra el tamaño de la cabecera; la tabla **Cabecera SRv6** tiene
  una fila por SID: la dirección de la cabecera que lo lleva, su comportamiento
  y el segmento que dirige. La tabla cambia entre la lista mínima y la estricta,
  comprimida o no.
- **Desde + Lista de SID**: Topolograph recorre la lista como la reenvían los
  routers y dibuja adónde va el paquete. Con **Hasta** relleno, también
  comprueba que la lista termina allí.

![Tipo de ruta SR de r1 a r8 con la cabecera SRv6 comprimida en la tabla](../static/ui/sr-path-type.png)

### Listas de SID comprimidas (NEXT-CSID) { #compressed-sid-lists }

Con NEXT-CSID (RFC 9800, uSID: `uN`, `uA`), varios SID que comparten un bloque
de locator caben en una dirección de 128 bits: cada SID ocupa solo sus bits de
nodo y de función tras el bloque. Una lista estricta de 8 SID en 7 saltos cabe
en 4 direcciones:

| | Direcciones | SRH |
| --- | --- | --- |
| Sin comprimir | 8 | 136 B |
| Comprimida | 4 | 72 B |

El SRH cuesta 8 + 16 B por dirección; una sola dirección no necesita SRH. Un SID
de otro bloque, con bits de argumento o sin comportamiento NEXT-CSID conserva su
propia dirección.

En la API cada entrada de `sid_lists` tiene `compressed`, un elemento por
dirección con los SID que lleva:

```json
"compressed": {
  "strict": [
    {"sid": "fc00:0:1:e000:2:e001:3:e001",
     "sids": ["fc00:0:1:e000::", "fc00:0:2:e001::", "fc00:0:3:e001::"]}
  ]
}
```

### Recorrer una lista de SID { #walk-a-sid-list }

Pegue SID y direcciones comprimidas separados por espacios, comas o saltos de
línea (hasta 64). Cada dirección se asocia al SID End o End.X con la
coincidencia más larga de bits de locator, nodo y función; un SID NEXT-CSID
adelanta el siguiente. Entre SID el paquete sigue las rutas más cortas de IGP
de la topología del SID, y un SID End.X cruza después su enlace. Un SID de
desencapsulación (End.DT4/DT6/DT46) termina el recorrido en su router.

Una lista que se detiene antes muestra dónde y por qué:

| Motivo | Cuándo |
| --- | --- |
| `unknown_sid` | Ningún router anuncia el siguiente SID |
| `unreachable` | No se llega al router del siguiente SID desde donde está el paquete |
| `not_an_address` | Una entrada no es una dirección IPv6 |
| `ends_before_to` | La lista termina en otro router distinto de **Hasta** |

![Una lista de SID que se detiene en r3 en un SID que ningún router anuncia](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  https://topolograph.com/api/graph/<graph_time>/srv6-path \
  -d '{"head": "r1", "to": "r8", "sid_list": "fc00:0:1:e000:2:e001:3:e001 fc00:0:7::"}'
```

Con el [SDK de Python](../automation/python-sdk.md):

```python
walk = graph.paths.srv6("r1", ["fc00:0:1:e000:2:e001:3:e001", "fc00:0:7::"], to="r8")
print(walk.cost, walk.failure)
```

La herramienta de ruta más corta de MCP acepta la misma lista en `sid_list`.

### Comprobación de compresión { #compression-check }

En un grafo con SRv6, la puntuación de red añade la comprobación **Compresión
SRv6**. Falla cuando un router no anuncia un SID End comprimido, cuando routers
de un mismo bloque de locator anuncian estructuras de SID distintas o cuando se
mezclan routers NEXT-CSID y REPLACE-CSID.

![La comprobación Compresión SRv6 en la puntuación de red](../static/ui/sr-score.png)
