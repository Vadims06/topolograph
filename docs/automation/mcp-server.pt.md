---
description: O servidor MCP do Topolograph expõe a API do Topolograph via Model Context Protocol para que agentes LLM consultem topologias, eventos e caminhos; roda com Docker.
---

# Servidor MCP

O **Servidor MCP do Topolograph** expõe a API do Topolograph através do
[Model Context Protocol](https://modelcontextprotocol.io/), para que agentes de
LLM (Claude, entre outros) possam consultar topologias, monitorar eventos e
calcular caminhos em tempo real — em linguagem natural, sem integrações de API
sob medida.

[:simple-github: vadims06/topolograph-mcp-server](https://github.com/Vadims06/topolograph-mcp-server){ .md-button }

## Executando

O servidor MCP vem **embutido no
[topolograph-docker](https://github.com/Vadims06/topolograph-docker)** — a
forma mais simples de executá-lo como parte do stack completo:

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
docker-compose pull
docker-compose up -d
```

Ele sobe em `http://localhost:8000/mcp` e se conecta à API do Topolograph
automaticamente.

### Modo standalone

```bash
pip install -r requirements.txt
export TOPOLOGRAPH_API_BASE="https://your-topolograph-api-url"
export TOPOLOGRAPH_API_TOKEN="your-api-token"   # optional
python mcp-server.py
```

Endpoint padrão: `http://0.0.0.0:8000/mcp`.

## Ferramentas disponíveis

O servidor é somente leitura por padrão. Com `TOPOLOGRAPH_MCP_READ_ONLY=false` são adicionadas
as ferramentas que alteram dados: `upload_graph`, `add_lsp`, `update_lsp` e `delete_lsp`.

A lista corresponde ao topolograph.com. A imagem auto-hospedada 2.73 não oferece suporte a todas as ferramentas.

| Ferramenta | Finalidade |
| --- | --- |
| `get_all_graphs` | Lista os grafos disponíveis com filtros |
| `get_graph_by_time` | Busca um grafo específico por horário |
| `get_network_by_graph_time` | Consulta informações de rede (por IP, ID do nó ou máscara) |
| `get_graph_status` | Verifica a saúde e a conectividade do grafo |
| `get_network_events` | Recupera eventos de rede up/down |
| `get_adjacency_events` | Obtém eventos de nós/hosts e enlaces |
| `get_events_summary` | O que mudou em um intervalo, por enlace ou prefixo |
| `get_nodes` | Consulta os nós do diagrama |
| `get_edges` | Consulta os enlaces do diagrama |
| `get_shortest_path` | Calcula caminhos mais curtos |
| `get_path_tree` | Árvore de caminhos mais curtos de um roteador |
| `resolve_route` | Caminho até um destino, uma linha por decisão de roteamento |
| `get_what_if` | Prevê o impacto de falhas de enlaces ou roteadores e de mudanças de custo |
| `get_cspf_path` | Caminho filtrado por restrições (CSPF), sem criar um túnel |
| `get_graph_analysis` | Relatórios do grafo inteiro: enlaces mais carregados, pontos únicos de falha e outros |
| `get_vrf_inventory` | VRFs por roteador |
| `list_vpns` | VNIs e VRFs da fabric, ou as VPNs que um roteador vê |
| `get_routes` | Onde está um MAC ou IP e o que uma VRF ou VNI contém (BGP, EVPN) |
| `get_route_events` | Histórico de rotas, incluindo movimentos de MAC entre VTEPs |
| `list_bgp_graphs` | Lista os grafos BGP |
| `get_bgp_graph` | Busca um grafo BGP |
| `list_bgp_nodes` | Roteadores BGP de um grafo |
| `list_bgp_sessions` | Sessões de peering BGP |
| `search_bgp_routes` | Busca rotas BGP |
| `get_bgp_node_route_summary` | Totais de rotas de um roteador BGP |
| `get_bgp_route_state` | Rotas BGP em um dado momento |
| `compare_bgp_routes` | Compara rotas BGP entre dois momentos |
| `get_bgp_events` | Eventos BGP: sessões up/down e mudanças de rotas |
| `list_bgp_bindings` | Grafos IGP vinculados a um grafo BGP |
| `get_bgp_binding` | Busca um vínculo entre BGP e IGP |
| `get_lsps` | Lista os túneis MPLS TE LSP e o resultado do posicionamento CSPF |
| `add_lsp` | Adiciona um túnel MPLS TE LSP a um grafo |
| `update_lsp` | Atualiza ou renomeia um túnel MPLS TE LSP |
| `delete_lsp` | Remove um túnel LSP ou todos os do grafo |
| `upload_graph` | Envia um novo grafo |

## O que isso desbloqueia

Com essas ferramentas conectadas a um agente, você pode fazer perguntas como
*"quais grafos estão conectados agora?"*, *"qual é a rota entre esses dois
IPs?"* ou *"o que mudou depois do último evento de topologia?"* e obter
respostas baseadas no seu IGP real — que é exatamente sobre o que o
[Agente de IA](ai-agent.md) é construído.

---

**Relacionado:** [Agente de IA](ai-agent.md) · [SDK em Python](python-sdk.md) ·
[Início rápido com Docker](../getting-started/quickstart-docker.md)
