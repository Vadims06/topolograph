---
description: "Aperçu des outils d'analyse de Topolograph sur un instantané : visualisation des chemins, comparaison d'états, topologies YAML, ingénierie de trafic et Segment Routing."
---

# Analyse et visualisation

Une fois une topologie dans Topolograph, elle devient un modèle interactif
que vous pouvez explorer et avec lequel expérimenter — en toute sécurité,
sur votre instantané, jamais sur le réseau en production.

<div class="grid cards" markdown>

-   :material-vector-polyline:{ .lg .middle } __Visualisation et analyse__

    ---

    Chemins les plus courts, chemins de secours principaux et secondaires,
    ECMP, simulation de pannes, planification des coûts et carte de chaleur
    du réseau.

    [:octicons-arrow-right-24: Explorer le graphe](visualizing.md)

-   :material-compare:{ .lg .middle } __Comparaison des états du réseau__

    ---

    Prenez un instantané du réseau, effectuez un changement, et voyez
    exactement ce qui diffère entre deux moments.

    [:octicons-arrow-right-24: Comparer deux instantanés](comparing-states.md)

-   :material-file-code-outline:{ .lg .middle } __Topologies basées sur YAML__

    ---

    Construisez et visualisez une topologie arbitraire à partir d'une
    définition YAML — aucun réseau en direct requis.

    [:octicons-arrow-right-24: Concevoir avec YAML](yaml-topologies.md)

-   :material-tune-variant:{ .lg .middle } __Ingénierie de trafic (TE)__

    ---

    Intégrez les données de bande passante, de métrique TE et de groupe
    administratif, et raisonnez sur des chemins tenant compte du TE.

    [:octicons-arrow-right-24: Travailler avec les attributs TE](traffic-engineering.md)

-   :material-sign-direction:{ .lg .middle } __Segment Routing (SR)__

    ---

    Locators SRv6, SID End et End.X, Prefix-SID et Adj-SID SR-MPLS, et liste de SID
    SRv6 d'un chemin.

    [:octicons-arrow-right-24: Lire le SR depuis la LSDB](segment-routing.md)

</div>
