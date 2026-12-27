---
description: "Monitoramento em tempo real com os Watchers OSPF, IS-IS e BMP: eventos detectados, modos GRE e BGP-LS, tamanhos de implantação, heartbeats e exportação de eventos."
---

# Monitoramento em tempo real

Um snapshot de arquivo de texto mostra como a rede está *agora*. Os
**Watchers** mostram o que ela está *fazendo* — cada adjacência que oscila,
cada custo que muda, cada prefixo que aparece e desaparece — e transformam
cada um em um evento pesquisável e passível de alerta.

Existem três Watchers, um por protocolo, construídos sobre a mesma
arquitetura:

<div class="grid cards" markdown>

-   :material-router-network:{ .lg .middle } __OSPF Watcher__

    ---

    Monitora mudanças de topologia OSPF ao vivo via GRE ou BGP-LS.

    [:octicons-arrow-right-24: OSPF Watcher](ospf-watcher.md)

-   :material-router-network:{ .lg .middle } __IS-IS Watcher__

    ---

    O mesmo para o IS-IS — incluindo os níveis L1/L2 e IPv6.

    [:octicons-arrow-right-24: IS-IS Watcher](isis-watcher.md)

-   :material-transit-connection-variant:{ .lg .middle } __BMP Watcher__

    ---

    Sessões BGP, rotas e contexto de VPN e EVPN por uma estação BMP passiva.

    [:octicons-arrow-right-24: BMP Watcher](bmp-watcher.md)

</div>


## O que se vê no Topolograph

Os eventos de um watcher aparecem no grafo e na sua linha do tempo, na página Monitoring e na aba Events de um grafo.

Na página do grafo de uma rede monitorada, a faixa **Momento** fica entre a barra de modos e o canvas. Ela empilha o histograma de eventos, marca em vermelho os intervalos em que adjacências estiveram down e desenha uma linha tracejada em cada reinício do watcher. Ao arrastar o cursor, o grafo é redesenhado no navegador; ao soltá-lo, esse momento é aberto, e um link que estava down aparece como estava. Os botões passam ao evento anterior ou ao próximo e afastam o período, **Voltar ao vivo** retorna ao estado atual e a seta à direita recolhe a faixa em uma trilha fina. A aba Events mantém seus filtros, o período e a tabela. A faixa exige a edição Enterprise.

![A faixa Momento acima do grafo: histograma de eventos com o cursor no estado atual](../static/ui/moment-strip.png)

![Monitoring: eventos por categoria no período](../static/ui/monitoring-histogram.png)

![Busca de eventos: a tabela filtrada por roteador, tipo de evento e período](../static/ui/event-search.png)

![O grafo em um momento dentro de um intervalo down: a adjacência que estava down é uma linha vermelha tracejada](../static/ui/moment-down.png)

![A faixa Momento recolhida em uma trilha fina, com o trecho vermelho do intervalo down](../static/ui/moment-collapsed.png)

![Uma mudança de custo de enlace destacada no grafo](../static/ui/cost-change-on-graph.png)

## O que um Watcher faz

Um Watcher escuta passivamente o plano de controle do IGP — via
[adjacência GRE](../ingestion/gre.md) ou [sessão BGP-LS](../ingestion/bgp-ls.md) —
e, para cada mudança, ele:

1. **alimenta a topologia** no Topolograph (para que o grafo permaneça
   atualizado), e
2. **emite um evento** que pode ser enviado a um ou mais destinos:

```mermaid
flowchart LR
    W[Watcher] --> T[Topolograph<br/>timeline + graph]
    W --> L[Logstash / Fluent Bit]
    L --> E[ELK / Kibana<br/>search & dashboards]
    L --> Z[Zabbix<br/>alarms]
    L --> H[WebHook / Slack<br/>instant notifications]
```

![O Watcher coleta as mudanças; o Topolograph mostra o passado, o presente e o futuro](../assets/functional-watcher-role.png)

O Watcher coleta cada mudança do plano de controle. O Topolograph as guarda como histórico: mostra a topologia em qualquer momento passado, seu estado atual e o resultado de uma falha ou de uma mudança de custo antes que aconteça.

## Eventos detectados

Ambos os Watchers detectam as mesmas classes de mudança:

- **Adjacência de vizinho** up / down
- Mudanças de **custo de enlace** (métrica antiga → nova)
- **Redes/prefixos** aparecendo ou desaparecendo
- **Atributos de TE** — admin group, largura de banda máxima/reservável/não
  reservada, métrica de TE (veja
  [Traffic Engineering](../analysis/traffic-engineering.md))

O IS-IS adicionalmente agrupa tudo por **nível (L1/L2)**.

## Modos de conexão

A configuração da conexão está em [Obtendo a topologia](../ingestion/index.md):

- [**Sessão GRE**](../ingestion/gre.md) — amplamente compatível; precisa de
  um túnel GRE e de uma adjacência IGP por área/nível.
- [**Sessão BGP-LS**](../ingestion/bgp-ls.md) — sem túnel; uma única sessão
  carrega todo o domínio. Requer imagem do Watcher `v3.1.0`+.

## Tamanhos de implantação { #deployment-sizes }

Você pode começar tão pequeno quanto uma demonstração em containerlab e
crescer para uma pilha completa de Watcher + Topolograph + ELK. Uma
progressão típica:

| # | Implantação | Logs de texto | Ver no mapa | Zabbix / Slack | Pesquisar eventos |
| --- | --- | :---: | :---: | :---: | :---: |
| 1 | Mínimo absoluto (containerlab) | ✅ | ❌ | ❌ | ❌ |
| 2 | Topolograph local + Watcher (ELK desligado) | ✅ | ✅ | ✅ | ❌ |
| 3 | Topolograph local + Watcher + ELK | ✅ | ✅ | ✅ | ✅ |
| 4 | Como #2, mas com **Fluent Bit** em vez de Logstash | ✅ | ✅ | Apenas HTTP/Webhook | ❌ |

O script `install.sh` do
[topolograph-docker](https://github.com/Vadims06/topolograph-docker) pode
subir o Topolograph e um Watcher juntos.

## Heartbeats do Watcher

Cada Watcher pode enviar periodicamente um **heartbeat** via POST para o
Topolograph, para que a interface liste cada Watcher registrado com um
status de atividade (`up` / `stale` / `down`) — independentemente de a
rede estar ou não produzindo eventos no momento.

!!! note "Organizações com múltiplos watchers"
    Watchers que devem aparecer juntos na interface precisam compartilhar
    **um único usuário/token de API do Topolograph**. Requer Topolograph
    v3.x ou posterior.

## Exportando eventos

<div class="grid cards" markdown>

-   :simple-elasticsearch:{ .lg .middle } __ELK / Kibana__

    ---

    Indexe eventos, pesquise-os e construa painéis.

    [:octicons-arrow-right-24: ELK / Kibana](elk-kibana.md)

-   :material-bell-alert:{ .lg .middle } __Zabbix__

    ---

    Gere alarmes sobre eventos de adjacência, custo e rede.

    [:octicons-arrow-right-24: Zabbix](zabbix.md)

-   :material-webhook:{ .lg .middle } __Webhooks e Slack__

    ---

    Receba notificações instantâneas na sua ferramenta de chat.

    [:octicons-arrow-right-24: Webhooks e Slack](webhooks.md)

</div>
