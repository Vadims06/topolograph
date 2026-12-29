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

-   :material-rocket-launch-outline:{ .lg .middle } __Use a topologia de demonstração__

    ---

    Uma topologia de demonstração com 13 roteadores é carregada automaticamente na
    primeira inicialização e fica disponível para todos: os caminhos podem ser
    construídos de imediato, sem enviar nada.

    [:octicons-arrow-right-24: Análise e visualização](../analysis/index.md)

-   :material-flag-checkered:{ .lg .middle } __Sua Primeira Topologia__

    ---

    Envie o banco de dados de estado de enlace de um roteador e construa seu
    primeiro caminho mais curto.

    [:octicons-arrow-right-24: Construa seu primeiro grafo](first-topology.md)

</div>

## Por onde começar

1. **Execute o Topolograph** localmente com [Docker](quickstart-docker.md).
2. **Abra Grafos** e clique no grafo de demonstração pré-carregado, marcado como **demo**.
3. **Analise o grafo de demonstração**: [construa caminhos, simule falhas, encontre
   pontos fracos](../analysis/index.md).

## Próximos passos

1. **Envie a sua própria topologia**: [envie um arquivo de texto LSDB](../ingestion/text-file.md),
   ou transmita-a ao vivo por uma sessão de Watcher via [GRE](../ingestion/gre.md) ou
   [BGP-LS](../ingestion/bgp-ls.md).
2. **Ative o monitoramento**: execute um [Watcher](../monitoring/index.md) para capturar
   cada mudança e alertar sobre ela.
