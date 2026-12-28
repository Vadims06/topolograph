---
description: Le serveur MCP de Topolograph expose l'API Topolograph via Model Context Protocol pour que des agents LLM interrogent topologies, événements et chemins ; lancé avec Docker.
---

# Serveur MCP

Le **serveur MCP Topolograph** expose l'API Topolograph via le
[Model Context Protocol](https://modelcontextprotocol.io/), afin que les
agents LLM (Claude et autres) puissent interroger les topologies, surveiller
les événements et calculer des chemins en temps réel — en langage naturel,
sans code de liaison API sur mesure.

[:simple-github: vadims06/topolograph-mcp-server](https://github.com/Vadims06/topolograph-mcp-server){ .md-button }

## Le lancer

Le serveur MCP est **intégré à
[topolograph-docker](https://github.com/Vadims06/topolograph-docker)** — la
façon la plus simple de l'exécuter dans le cadre de la pile complète :

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
docker-compose pull
docker-compose up -d
```

Il démarre sur `http://localhost:8000/mcp` et se connecte automatiquement à
l'API Topolograph.

### Autonome

```bash
pip install -r requirements.txt
export TOPOLOGRAPH_API_BASE="https://your-topolograph-api-url"
export TOPOLOGRAPH_API_TOKEN="your-api-token"   # optional
python mcp-server.py
```

Point de terminaison par défaut : `http://0.0.0.0:8000/mcp`.

## Outils disponibles

Le serveur est en lecture seule par défaut. `TOPOLOGRAPH_MCP_READ_ONLY=false` ajoute les
outils qui modifient les données : `upload_graph`, `add_lsp`, `update_lsp` et `delete_lsp`.

La liste correspond à topolograph.com. L'image auto-hébergée 2.73 ne prend pas en charge tous les outils.

| Outil | Fonction |
| --- | --- |
| `get_all_graphs` | Lister les graphes disponibles avec filtrage |
| `get_graph_by_time` | Récupérer un graphe spécifique par horodatage |
| `get_network_by_graph_time` | Interroger les informations réseau (par IP, ID de nœud ou masque) |
| `get_graph_status` | Vérifier l'état de santé et la connectivité du graphe |
| `get_network_events` | Récupérer les événements de mise en service/hors service réseau |
| `get_adjacency_events` | Obtenir les événements de nœud/hôte et de lien |
| `get_events_summary` | Ce qui a changé sur une période, par lien ou préfixe |
| `get_nodes` | Interroger les nœuds du diagramme |
| `get_edges` | Interroger les liens du diagramme |
| `get_shortest_path` | Calculer les chemins les plus courts |
| `get_path_tree` | Arbre des plus courts chemins d'un routeur |
| `resolve_route` | Chemin vers une destination, une ligne par décision de routage |
| `get_what_if` | Prévoir l'effet de pannes de liens ou de routeurs et de changements de coût |
| `get_cspf_path` | Chemin filtré par contraintes (CSPF), sans créer de tunnel |
| `get_graph_analysis` | Rapports sur tout le graphe : liens les plus chargés, points de défaillance uniques, etc. |
| `get_vrf_inventory` | VRF par routeur |
| `list_vpns` | VNI et VRF de la fabric, ou les VPN qu'un routeur voit |
| `get_routes` | Où se trouve un MAC ou une IP et ce que contient une VRF ou un VNI (BGP, EVPN) |
| `get_route_events` | Historique des routes, y compris les déplacements de MAC entre VTEP |
| `list_bgp_graphs` | Lister les graphes BGP |
| `get_bgp_graph` | Récupérer un graphe BGP |
| `list_bgp_nodes` | Routeurs BGP d'un graphe |
| `list_bgp_sessions` | Sessions de peering BGP |
| `search_bgp_routes` | Rechercher des routes BGP |
| `get_bgp_node_route_summary` | Totaux des routes d'un routeur BGP |
| `get_bgp_route_state` | Routes BGP à un instant donné |
| `compare_bgp_routes` | Comparer les routes BGP entre deux instants |
| `get_bgp_events` | Événements BGP : sessions up/down et changements de routes |
| `list_bgp_bindings` | Graphes IGP liés à un graphe BGP |
| `get_bgp_binding` | Récupérer une liaison BGP-IGP |
| `get_lsps` | Lister les tunnels MPLS TE LSP et le résultat de leur placement CSPF |
| `add_lsp` | Ajouter un tunnel MPLS TE LSP à un graphe |
| `update_lsp` | Modifier ou renommer un tunnel MPLS TE LSP |
| `delete_lsp` | Supprimer un tunnel LSP ou tous ceux du graphe |
| `upload_graph` | Importer un nouveau graphe |

## Ce que cela permet

Avec ces outils connectés à un agent, vous pouvez poser des questions comme
*« quels graphes sont connectés en ce moment ? »*, *« quelle est la route
entre ces deux IP ? »*, ou *« qu'est-ce qui a changé après le dernier
événement de topologie ? »* et obtenir des réponses ancrées dans votre IGP
réel — c'est exactement sur cette base qu'est construit
l'[agent IA](ai-agent.md).

---

**Voir aussi :** [Agent IA](ai-agent.md) · [SDK Python](python-sdk.md) ·
[Démarrage rapide avec Docker](../getting-started/quickstart-docker.md)
