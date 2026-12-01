# Segment Routing (SR)

Topolograph lee el Segment Routing de IS-IS a partir de una LSDB cargada:
**SRv6** (RFC 9352) y **SR-MPLS** (RFC 8667). Muestra qué SID anuncia cada
router y cada enlace, y construye la lista de SID SRv6 de una ruta. Requiere
Topolograph 3.0.23 o posterior.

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
| FRRouting | Capacidades, locators, SID End, End.X, LAN End.X | SRGB, SRLB, algoritmos, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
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
