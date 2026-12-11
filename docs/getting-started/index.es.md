---
description: "Punto de entrada para nuevos usuarios de Topolograph: visión general, instalación con Docker, topología de demostración y primer análisis desde un archivo LSDB."
---

# Primeros Pasos

¿Nuevo en Topolograph? Empiece aquí.

<div class="grid cards" markdown>

-   :material-help-circle-outline:{ .lg .middle } __¿Qué es Topolograph?__

    ---

    Entienda qué hace Topolograph, qué problema resuelve y cómo encajan entre sí
    las piezas de la suite.

    [:octicons-arrow-right-24: Leer la introducción](what-is-topolograph.md)

-   :material-docker:{ .lg .middle } __Inicio Rápido con Docker__

    ---

    Levante una instancia local autoalojada en pocos minutos con Docker Compose.

    [:octicons-arrow-right-24: Instalar con Docker](quickstart-docker.md)

-   :material-flag-checkered:{ .lg .middle } __Su Primera Topología__

    ---

    Suba una base de datos de estado de enlace de un router y construya su
    primera ruta más corta.

    [:octicons-arrow-right-24: Construya su primer grafo](first-topology.md)

</div>

## La versión de 60 segundos

1. **Ejecute Topolograph** localmente con [Docker](quickstart-docker.md).
2. **Introduzca su topología** — [pegue un archivo de texto LSDB](../ingestion/text-file.md),
   o transmítala en vivo mediante una sesión de Watcher por [GRE](../ingestion/gre.md) o
   [BGP-LS](../ingestion/bgp-ls.md).
3. **Analícela** — [construya rutas, simule fallos, encuentre puntos débiles](../analysis/index.md).
4. **Monitoréela** — active un [Watcher](../monitoring/index.md) para capturar cada
   cambio y recibir alertas.
