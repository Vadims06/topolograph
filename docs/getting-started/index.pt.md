---
description: "Ponto de partida para novos usuários do Topolograph: visão geral, instalação com Docker, topologia de demonstração e primeira análise a partir de um arquivo LSDB."
---

# Primeiros Passos

Novo no Topolograph? Comece por aqui.

<div class="grid cards" markdown>

-   :material-help-circle-outline:{ .lg .middle } __O que é o Topolograph?__

    ---

    Entenda o que o Topolograph faz, qual problema ele resolve e como as partes
    do conjunto de produtos se encaixam.

    [:octicons-arrow-right-24: Leia a visão geral](what-is-topolograph.md)

-   :material-docker:{ .lg .middle } __Início Rápido com Docker__

    ---

    Suba uma instância local e auto-hospedada em poucos minutos com o Docker Compose.

    [:octicons-arrow-right-24: Instalar com Docker](quickstart-docker.md)

-   :material-flag-checkered:{ .lg .middle } __Sua Primeira Topologia__

    ---

    Envie o banco de dados de estado de enlace de um roteador e construa seu
    primeiro caminho mais curto.

    [:octicons-arrow-right-24: Construa seu primeiro grafo](first-topology.md)

</div>

## Em 60 segundos

1. **Execute o Topolograph** localmente com [Docker](quickstart-docker.md).
2. **Alimente sua topologia** — [cole um arquivo de texto LSDB](../ingestion/text-file.md),
   ou transmita-a ao vivo por meio de uma sessão de Watcher via [GRE](../ingestion/gre.md) ou
   [BGP-LS](../ingestion/bgp-ls.md).
3. **Analise-a** — [construa caminhos, simule falhas, encontre pontos fracos](../analysis/index.md).
4. **Monitore-a** — ative um [Watcher](../monitoring/index.md) para capturar cada
   mudança e alertar sobre ela.
