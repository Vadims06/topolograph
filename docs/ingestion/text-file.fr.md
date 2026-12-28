---
description: "Import de la LSDB OSPF ou IS-IS en fichier texte : pourquoi un seul routeur suffit, quelles commandes de base lancer et comment un ABR expose plusieurs aires."
---

# Import de fichier texte

La façon la plus simple d'importer une topologie dans Topolograph : copiez la
base de données d'état de liens depuis **un seul** routeur dans un fichier texte
et importez-le. Aucun agent, aucun tunnel, rien qui touche au réseau en
production.

C'est la méthode d'import **manuelle**.

![Import d'un fichier texte LSDB et construction de chemins courts](../static/ui/upload-lsdb.png)

## Pourquoi un seul routeur suffit

OSPF et IS-IS sont des protocoles à état de liens : chaque routeur d'une
zone/niveau détient une copie **identique** de la base de données de la
zone. Topolograph reconstruit toute la topologie à partir de cette copie
unique — vous n'avez donc jamais besoin de la collecter plus d'une fois, sur
un seul équipement.

Pour voir le réseau sur plusieurs zones, collectez la sortie d'un **ABR**
(Area Border Router) : il détient la LSDB de toutes les zones auxquelles il est
connecté.

## 1. Collecter la base de données

Exécutez les commandes de base de données LSA/LSP pour votre plateforme et
enregistrez la sortie dans un fichier texte brut. Les commandes de chaque fournisseur, pour
OSPFv2, OSPFv3 et IS-IS, figurent dans
[Fournisseurs pris en charge](../reference/supported-vendors.md).

Vous pouvez placer les sections LSA 1 / 2 / 5 (OSPF) dans un seul fichier —
Topolograph les analyse ensemble.

!!! tip "Optionnel : liens plus riches avec les données TE"
    Pour FRRouting OSPF, ajoutez `show ip ospf database opaque-area` au même
    fichier pour inclure la bande passante du lien, la métrique TE et le
    groupe administratif. Le graphe se construit tout de même sans cela. Voir
    [Ingénierie de trafic](../analysis/traffic-engineering.md).

## 2. L'importer

1. Ouvrez Topolograph (`http://localhost:8080/` pour une
   [installation locale](../getting-started/quickstart-docker.md)).
2. Ouvrez **Graphes**, appuyez sur **+ Ajouter** et choisissez **Sortie LSDB**.
3. Sélectionnez le **fournisseur** et le **protocole** correspondants
   (OSPF / IS-IS).
4. Déposez votre fichier texte dans le formulaire.
5. Si vous le souhaitez, ajoutez une **Description** (par exemple
   `dc1-core, before R5 replacement`) pour retrouver l'instantané plus tard.
6. Appuyez sur **Charger**. Topolograph analyse la base de données et affiche le
   graphe.

![Import d'un fichier texte LSDB et construction de chemins courts](../static/ui/upload-lsdb.png)

Le résultat est un **instantané** — une image figée du réseau au moment de
la capture. Chaque analyse s'exécute sur cet instantané, donc rien de ce que
vous essayez n'affecte la production.

## 3. Comparer les états dans le temps

Importez une autre capture plus tard et Topolograph peut **comparer** les
deux instantanés, en mettant en évidence exactement ce qui a changé —
nœuds et liens ajoutés/supprimés, changements de coût, et réseaux
apparaissant/disparaissant. Voir
[Comparaison des états du réseau](../analysis/comparing-states.md).

## Importer via l'API à la place

Le même texte LSDB peut être envoyé avec une requête `POST`. Le
[SDK Python](../automation/python-sdk.md) encapsule cela — et peut même
collecter la LSDB depuis vos équipements via SSH et l'importer en une seule
étape :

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

**Vous voulez des mises à jour en direct plutôt que des instantanés ?**
Diffusez la topologie avec une session Watcher [GRE](gre.md) ou
[BGP-LS](bgp-ls.md).
