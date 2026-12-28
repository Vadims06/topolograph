---
description: "Carga de la LSDB OSPF o IS-IS como archivo de texto: por qué basta un router, qué comandos de base ejecutar y cómo un ABR muestra varias áreas."
---

# Carga de Archivo de Texto

La forma más simple de introducir una topología en Topolograph: copie la
Base de Datos de Estado de Enlace de **un** router y péguela (o súbala). Sin
agentes, sin túneles, nada que toque la red en vivo.

![Suba un archivo de texto LSDB y construya rutas cortas](../static/ui/upload-lsdb.png)

## Por qué basta con un router

OSPF e IS-IS son protocolos de estado de enlace: cada router dentro de un
área/nivel mantiene una copia **idéntica** de la base de datos del área.
Topolograph reconstruye toda la topología a partir de esa única copia — así
que solo necesita recolectarla una vez, desde un dispositivo.

Para ver la red a través de varias áreas, recolecte la salida de un **ABR**
(Area Border Router): contiene la LSDB de todas las áreas a las que se conecta.

## 1. Recolecte la base de datos

Ejecute los comandos de base de datos de LSA/LSP para su plataforma y guarde
la salida en un archivo de texto plano. Los comandos de cada fabricante, para OSPFv2, OSPFv3 e
IS-IS, están en [Proveedores compatibles](../reference/supported-vendors.md).

Puede colocar las secciones LSA 1 / 2 / 5 (OSPF) en un único archivo —
Topolograph las analiza en conjunto.

!!! tip "Opcional: enlaces más completos con datos de TE"
    Para OSPF en FRRouting, agregue `show ip ospf database opaque-area` al
    mismo archivo para incluir el ancho de banda del enlace, la métrica de TE
    y el grupo administrativo. El grafo se sigue construyendo sin esto.
    Consulte [Traffic Engineering](../analysis/traffic-engineering.md).

## 2. Súbala

1. Abra Topolograph (`http://localhost:8080/` para una
   [instalación local](../getting-started/quickstart-docker.md)).
2. Inicie una carga de topología y pegue o adjunte su archivo de texto.
3. Seleccione el **proveedor** y el **protocolo** (OSPF / IS-IS)
   correspondientes.
4. Envíe. Topolograph analiza la base de datos y renderiza el grafo.

![Subir un archivo de texto LSDB y construir rutas cortas](../static/ui/upload-lsdb.png)

El resultado es una **instantánea** — una imagen congelada de la red en el
momento de la captura. Todo análisis se ejecuta contra la instantánea, así
que nada de lo que pruebe afecta a la producción.

## 3. Compare estados a lo largo del tiempo

Suba otra captura más tarde y Topolograph puede **comparar** las dos
instantáneas, resaltando exactamente qué cambió — nodos y enlaces
nuevos/eliminados, cambios de costo y redes que aparecen/desaparecen.
Consulte [Comparación de Estados de Red](../analysis/comparing-states.md).

## Cargar mediante la API en su lugar

Todo lo que puede pegar, también puede `POST`. El
[SDK de Python](../automation/python-sdk.md) envuelve esto — e incluso puede
recolectar la LSDB de sus dispositivos por SSH y subirla en un solo paso:

```bash
topo ingest inventory.yaml --upload --url http://localhost:8080
```

```python
graph = topo.uploader.upload_raw(
    lsdb_text=raw_text,
    vendor="FRR",
    protocol="isis",
)
```

---

**¿Quiere actualizaciones en vivo en lugar de instantáneas?** Transmita la
topología con una sesión de Watcher por [GRE](gre.md) o [BGP-LS](bgp-ls.md).
