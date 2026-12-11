---
description: "Visão geral das ferramentas de análise do Topolograph sobre um snapshot: visualização de caminhos, comparação de estados, topologias YAML, engenharia de tráfego e Segment Routing."
---

# Análise e visualização

Uma vez que uma topologia está no Topolograph, ela se torna um modelo
interativo que você pode explorar e experimentar — com segurança, no seu
snapshot, nunca na rede em produção.

<div class="grid cards" markdown>

-   :material-vector-polyline:{ .lg .middle } __Visualizando e analisando__

    ---

    Caminhos mais curtos, caminhos de backup primário e secundário, ECMP,
    simulação de falhas, planejamento de custos e o mapa de calor da rede.

    [:octicons-arrow-right-24: Explore o grafo](visualizing.md)

-   :material-compare:{ .lg .middle } __Comparando estados da rede__

    ---

    Capture um snapshot da rede, faça uma mudança e veja exatamente o que
    difere entre dois pontos no tempo.

    [:octicons-arrow-right-24: Compare dois snapshots](comparing-states.md)

-   :material-file-code-outline:{ .lg .middle } __Topologias baseadas em YAML__

    ---

    Construa e visualize uma topologia arbitrária a partir de uma definição
    YAML — sem necessidade de rede ao vivo.

    [:octicons-arrow-right-24: Projete com YAML](yaml-topologies.md)

-   :material-tune-variant:{ .lg .middle } __Traffic Engineering (TE)__

    ---

    Traga dados de largura de banda, métrica de TE e admin-group, e
    raciocine sobre caminhos com reconhecimento de TE.

    [:octicons-arrow-right-24: Trabalhe com atributos de TE](traffic-engineering.md)

-   :material-sign-direction:{ .lg .middle } __Segment Routing (SR)__

    ---

    Locators SRv6, SIDs End e End.X, Prefix-SID e Adj-SID do SR-MPLS e a lista de
    SIDs SRv6 de um caminho.

    [:octicons-arrow-right-24: Leia o SR a partir da LSDB](segment-routing.md)

</div>
