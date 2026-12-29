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
| Huawei | Capacidades, locators, SID End, End.X; End.X REPLACE-CSID (flavor COC) | Adj-SID |
| ZTE | Capacidades, locators, SID End, End.X; SID End NEXT-CSID | |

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

Las listas se leen solo en la topología IS-IS en la que se calculó la ruta
(`mt_id`, [RFC 5120](https://www.rfc-editor.org/rfc/rfc5120)); los locators y sus
SID pertenecen a una topología
([RFC 9352 §5](https://www.rfc-editor.org/rfc/rfc9352#section-5)). Cuando el SRv6
de una red se anuncia en MT 2, la topología IPv6
([RFC 5120 §7.5](https://www.rfc-editor.org/rfc/rfc5120#section-7.5)), una ruta
pedida sin `mt_id` se calcula en la topología 0 y sus listas son `null`: hay que
indicar `mt_id=2`. Una lista también es `null` cuando no se anuncia un SID
necesario; la lista estricta también es `null` cuando un salto tiene varios
enlaces paralelos de igual coste. Antes de 3.2.2 las listas salían de la
topología más baja en la que todos los routers de la ruta tenían un locator.

La API pública las devuelve como `sid_list` en cada elemento de `paths`. Cada SID
lleva además su comportamiento y los routers a los que pertenece, omitidos a
continuación:

```bash
curl -H "Authorization: Bearer <token>" \
  "https://topolograph.com/api/graph/<graph_time>/path/router1/router6?mt_id=2"
```

```json
{
  "cost": 20,
  "paths_count": 1,
  "paths": [{
    "cost": 20,
    "nodes": ["..."],
    "links": ["..."],
    "sid_list": {
      "mt_id": 2,
      "minimal": [{"sid": "fc00:0:6::"}],
      "strict": [
        {"sid": "fc00:0:1:1::"},
        {"sid": "fc00:0:3:4::"},
        {"sid": "fc00:0:6::"}
      ],
      "compressed": {"...": "see below"}
    }
  }],
  "...": "..."
}
```

Con el [Python SDK](../automation/python-sdk.md) (1.0.0 o posterior, que admite
`mt_id`):

```python
path = graph.paths.shortest("router1", "router6", mt_id=2)
for p in path.paths:
    sid_list = p.get("sid_list") or {}
    print([sid["sid"] for sid in sid_list.get("minimal") or []])
```

## Tipo de ruta SR { #sr-path-type }

Requiere Topolograph 3.0.24 o posterior. En un grafo con SRv6, **Rutas** ofrece
el tipo de ruta **SR**. **Desde** es el router de cabecera, el que añade la
cabecera.

- **Desde + Hasta**: la ruta más corta de IGP con sus listas de SID. La tarjeta
  de la ruta muestra el router de origen y la dirección de destino de la
  cabecera; la tabla **Cabecera SRv6** tiene una fila por SID: la dirección de
  la cabecera que lo lleva, su comportamiento, la compresión, los flavors y el
  segmento que dirige. La tabla cambia entre la lista mínima y la estricta,
  comprimida o no.
- **Desde + Lista de SID**: Topolograph recorre la lista como la reenvían los
  routers y dibuja adónde va el paquete. Con **Hasta** relleno, también
  comprueba que la lista termina allí.

![Tipo de ruta SR de router1 a router6 con la cabecera SRv6 en la tabla](../static/ui/sr-path-type.png)

### Selector de compresión { #compression-selector }

Requiere Topolograph 3.2.2 o posterior. El formulario SR tiene la opción
**Compression** para las listas de SID de la ruta:

- **Auto**: entre los formatos que ofrece algún SID de la ruta, el de menos
  entradas; en caso de empate gana NEXT-CSID, y si ningún formato se ofrece no
  hay compresión. Es la opción inicial.
- **Sin compresión**, **NEXT-CSID**, **REPLACE-CSID**: ese formato.

La opción queda desactivada mientras el campo de la lista de SID está relleno,
porque esa lista se recorre tal como está escrita. La opción **Topología IS-IS**
de al lado aparece en un grafo con varias topologías y, en el tipo SR, empieza
en la topología más baja en la que la anuncian todos los routers con locator
(MT 2 en la demo). En la tabla **Cabecera SRv6** un formato que ningún SID de la
ruta ofrece sigue visible, con una sugerencia que lo nombra. En la API la misma
opción es `compression` (`auto`, `none`, `next`, `replace`); el formato aplicado
está en `compressed.compression`.

### Compositor de listas de SID { #sid-list-composer }

Requiere Topolograph 3.2.2 o posterior. El botón **Componer** al final del campo
**IPv6 Destination o lista de SID** arma una lista de SID con routers y enlaces
en lugar de escribirla:

- Un **Router o enlace** se elige por su nombre, o con un clic en un router o un
  enlace del grafo: un router añade su SID End, un enlace su SID End.X.
- Una **CSID sequence** tiene un solo formato: **Sin compresión**, **NEXT-CSID** o
  **REPLACE-CSID**, fijado por su primer SID. Otro formato va en una secuencia
  nueva (**+ CSID sequence**) o tras vaciar esta.
- El servidor empaqueta las secuencias en direcciones de 128 bits. El panel dibuja
  cada dirección en grupos de 16 bits, colorea la parte que ocupa cada SID y
  muestra **Source Address**, **Destination Address**, **Segments Left** y
  **Last Entry** de la cabecera; la cruz de un SID lo quita.
- El router de cabecera limita la lista: el número de SID que puede añadir al SRH
  (Maximum H.Encaps,
  [RFC 9352 §4.3](https://www.rfc-editor.org/rfc/rfc9352#section-4.3)) y los
  Segments Left que acepta (Maximum Segments Left,
  [RFC 9352 §4.1](https://www.rfc-editor.org/rfc/rfc9352#section-4.1)). Superar un
  límite se indica en el panel. Un elemento que no anuncia ningún SID, o un SID
  REPLACE-CSID que no puede ir antes de la entrada siguiente, bloquea **Calcular
  ruta**.

La lista compuesta pasa al campo, y **Calcular ruta** la recorre como se
describe más abajo.

![Compositor de listas de SID: tres secuencias CSID desde r2](../static/ui/sr-composer.png)

### Listas de SID comprimidas (NEXT-CSID y REPLACE-CSID) { #compressed-sid-lists }

Dos flavors de [RFC 9800](https://www.rfc-editor.org/rfc/rfc9800) empaquetan varios
SID de un bloque de locator en menos direcciones de 128 bits.

**NEXT-CSID** ([RFC 9800 §4.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.1),
uSID: `uN`, `uA`): varios SID que comparten un bloque de locator caben en una
dirección: cada SID ocupa solo sus bits de nodo y de función tras el bloque. Una
lista estricta de 8 SID en 7 saltos cabe en 4 direcciones:

| | Direcciones | SRH |
| --- | --- | --- |
| Sin comprimir | 8 | 136 B |
| Comprimida | 4 | 72 B |

Los tamaños suponen un SRH completo sin TLV: 8 B de cabecera fija y 16 B por
dirección ([RFC 8754 §2](https://www.rfc-editor.org/rfc/rfc8754#section-2)); una
sola dirección no necesita SRH
([RFC 8754 §4.1](https://www.rfc-editor.org/rfc/rfc8754#section-4.1)). Un SID de
otro bloque, con bits de argumento o sin comportamiento NEXT-CSID conserva su
propia dirección.

**REPLACE-CSID** (3.2.2 o posterior,
[RFC 9800 §4.2](https://www.rfc-editor.org/rfc/rfc9800#section-4.2)): la primera
dirección es un SID completo del primer CSID, cuyo argumento lleva el índice del
CSID actual. Las siguientes direcciones son contenedores divididos en posiciones
de la longitud del CSID: el segundo CSID de la secuencia está en la última
posición del primer contenedor, el tercero antes de él, y así sucesivamente.
Todos los SID de una secuencia menos el último tienen el flavor REPLACE-CSID, y
todos comparten un bloque de locator y un esquema de compresión
([RFC 9800 §6.4](https://www.rfc-editor.org/rfc/rfc9800#section-6.4)). Topolograph
también empaqueta, compone y recorre secuencias REPLACE-CSID.

En la API cada `sid_list` tiene `compressed`: el formato aplicado
(`compression`), los formatos en los que se puede escribir esta ruta
(`offered_formats`) y, por cada lista, un elemento por dirección con los SID que
lleva. Una lista es `null` cuando el formato no puede expresarla:

```json
"compressed": {
  "compression": "next",
  "offered_formats": ["none", "next"],
  "minimal": [
    {"sid": "fc00:0:6::", "sids": [{"sid": "fc00:0:6::", "...": "..."}]}
  ],
  "strict": [
    {"sid": "fc00:0:1:1:3:4:6:0",
     "sids": [{"sid": "fc00:0:1:1::"}, {"sid": "fc00:0:3:4::"}, {"sid": "fc00:0:6::"}]}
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

Un SID REPLACE-CSID toma el siguiente CSID del contenedor siguiente
([RFC 9800 §4.2.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.2.1)).
Un CSID de 0 dentro de un contenedor termina ahí la secuencia de CSID. Un
contenedor nuevo se lee sin esa comprobación (línea R20 de la misma sección), de
modo que una primera posición vacía da una dirección de destino que ningún router
posee, y el recorrido se detiene con `unknown_sid` (3.2.2 o posterior).


Una lista que se detiene antes muestra dónde y por qué:

| Motivo | Cuándo |
| --- | --- |
| `unknown_sid` | Ningún router anuncia el siguiente SID |
| `unreachable` | No se llega al router del siguiente SID desde donde está el paquete |
| `not_an_address` | Una entrada no es una dirección IPv6 |
| `ends_before_to` | La lista termina en otro router distinto de **Hasta** |

![Una lista de SID que se detiene en r3 en un SID que ningún router anuncia](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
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

## SRv6 en las tarjetas { #srv6-cards }

Requiere Topolograph 3.2.2 o posterior.

- **Tarjeta de router**: cada fila **SRv6** (una por nivel IS-IS) despliega los
  locators con su algoritmo y después la lista **End SID**.
- **Tarjeta de enlace**: la fila **SRv6 End.X SID** tiene un grupo por sentido
  (`router1 → router3`) sobre todos los enlaces paralelos, cada uno con sus SID
  End.X.
- Cada SID tiene un botón de copia y muestra su comportamiento, **Flavors**,
  **Compression** (NEXT-CSID o REPLACE-CSID) y **SID structure**: la longitud en
  bits del bloque, el nodo, la función y el argumento
  ([RFC 9352 §9](https://www.rfc-editor.org/rfc/rfc9352#section-9)). Un SID End.X
  añade lo que solo tiene un enlace: su nivel cuando el sentido tiene varios, la
  dirección de la interfaz cuando hay enlaces paralelos, el vecino de la LAN y una
  topología distinta de 0.
- Una lista más larga de lo que cabe en la tarjeta termina con **↓ N más**, que
  abre la tabla con el resto.

![Tarjeta del router: localizadores SRv6 y End SID](../static/ui/sr-router-card.png)

![Tarjeta del enlace: End.X SID de ambas direcciones](../static/ui/sr-link-card.png)

## Eventos SR { #sr-events }

Requiere Topolograph 3.2.2 o posterior. Los eventos de Segment Routing que
comunica un watcher IS-IS forman la categoría **SR**, junto a Adyacencia,
Métrica, Redes y Routers. Su selector aparece solo mientras el período elegido
tiene esos eventos. Los cambios de SR-MPLS (capacidades SR, Prefix-SID, Adj-SID)
también están en ella; los de SRv6 tienen los subfiltros **Locator Up**,
**Locator Down** y **End.X**.

La tarjeta de un evento SR lista la **Hora**, el **Router** y el **Locator** de un
evento de locator, o el **Enlace** (`router1 → router3`) y el **End.X SID** de un
evento End.X, los valores anterior y nuevo (**Era**, **Ahora**) de un cambio y el
**Nivel IS-IS**. Un locator que aparece se muestra como bueno, uno que cae como
malo y cualquier otro cambio como aviso.

## Grupo de resaltado SRv6 { #srv6-highlight }

Requiere Topolograph 3.2.2 o posterior. **Resaltar** tiene la sección **SRv6
Compression**. Colorea **Routers · End SID** según los formatos de sus SID End y
**Enlaces dirigidos · End.X SID** según los formatos de los SID End.X de cada
sentido. Un grupo se ofrece cuando hay un router o un enlace en él:

| Grupo | Significado |
| --- | --- |
| **Ambos formatos** | SID de NEXT-CSID y de REPLACE-CSID |
| **Solo NEXT-CSID** | Solo SID de NEXT-CSID |
| **Solo REPLACE-CSID** | Solo SID de REPLACE-CSID |
| **Sin compresión** | SID sin flavor CSID |

**Sin formato común entre los dos lados** marca los enlaces cuyos dos sentidos no
se pueden escribir en un mismo formato. La leyenda nombra el grupo de cada router
y enlace, y la sugerencia de un router lista los formatos y flavors de sus SID End.

![Resaltado: routers y enlaces por compresión SRv6](../static/ui/sr-highlight.png)
