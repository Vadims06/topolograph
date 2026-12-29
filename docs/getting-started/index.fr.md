---
description: "Point d'entrée des nouveaux utilisateurs de Topolograph : présentation, installation Docker, topologie de démonstration et première analyse depuis un fichier LSDB."
---

# Bien démarrer

Nouveau sur Topolograph ? Commencez ici.

<div class="grid cards" markdown>

-   :material-help-circle-outline:{ .lg .middle } __Qu'est-ce que Topolograph ?__

    ---

    Comprenez ce que fait Topolograph, le problème qu'il résout et comment les
    différentes briques de la suite s'articulent entre elles.

    [:octicons-arrow-right-24: Lire la présentation](what-is-topolograph.md)

-   :material-docker:{ .lg .middle } __Démarrage rapide avec Docker__

    ---

    Lancez une instance locale auto-hébergée en quelques minutes avec Docker Compose.

    [:octicons-arrow-right-24: Installer avec Docker](quickstart-docker.md)

-   :material-rocket-launch-outline:{ .lg .middle } __Utiliser la topologie de démonstration__

    ---

    Une topologie de démonstration de 13 routeurs est chargée automatiquement au
    premier démarrage et disponible pour tous : construisez des chemins tout de
    suite, sans rien importer.

    [:octicons-arrow-right-24: Analyse et visualisation](../analysis/index.md)

-   :material-flag-checkered:{ .lg .middle } __Votre première topologie__

    ---

    Importez la sortie LSDB d'un routeur et construisez votre premier chemin.

    [:octicons-arrow-right-24: Construisez votre premier graphe](first-topology.md)

</div>

## Par où commencer

1. **Exécutez Topolograph** localement avec [Docker](quickstart-docker.md).
2. **Ouvrez Graphes** et cliquez sur le graphe de démonstration préchargé, marqué **demo**.
3. **Analysez le graphe de démonstration** : [construisez des chemins, simulez
   des pannes, repérez les points faibles](../analysis/index.md).

## Étapes suivantes

1. **Importez votre propre topologie** : [importez un fichier texte LSDB](../ingestion/text-file.md),
   ou diffusez-la en direct via une session Watcher par [GRE](../ingestion/gre.md) ou
   [BGP-LS](../ingestion/bgp-ls.md).
2. **Activez la surveillance** : lancez un [Watcher](../monitoring/index.md) pour
   capturer chaque changement et être alerté.
