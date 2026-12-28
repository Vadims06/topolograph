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

-   :material-rocket-launch-outline:{ .lg .middle } __Use la topología de demostración__

    ---

    Una topología de demostración de 13 routers se carga automáticamente en el
    primer arranque y está disponible para todos: construya rutas de inmediato sin
    subir nada.

    [:octicons-arrow-right-24: Análisis y visualización](../analysis/index.md)

-   :material-flag-checkered:{ .lg .middle } __Su Primera Topología__

    ---

    Suba la salida de LSDB de un router y construya su primera ruta.

    [:octicons-arrow-right-24: Construya su primer grafo](first-topology.md)

</div>

## Por dónde empezar

1. **Ejecute Topolograph** localmente con [Docker](quickstart-docker.md).
2. **Abra Grafos** y haga clic en el grafo de demostración precargado, marcado como
   **demo**.
3. **Analice el grafo de demostración**: [construya rutas, simule fallos, encuentre
   puntos débiles](../analysis/index.md).

## Siguientes pasos

1. **Suba su propia topología**: [suba un archivo de texto LSDB](../ingestion/text-file.md),
   o transmítala en vivo mediante una sesión de Watcher por
   [GRE](../ingestion/gre.md) o [BGP-LS](../ingestion/bgp-ls.md).
2. **Active el monitoreo**: ejecute un [Watcher](../monitoring/index.md) para capturar
   cada cambio y recibir alertas.
