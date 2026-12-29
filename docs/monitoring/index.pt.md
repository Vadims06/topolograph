---
description: "Monitoramento em tempo real com os Watchers OSPF, IS-IS e BMP: eventos detectados, modos GRE, Pure L2 e BGP-LS, instalação, status do watcher e alertas."
---

# Monitoramento em tempo real

Um snapshot de arquivo de texto mostra como a rede está *agora*. Os
**Watchers** mostram o que ela está *fazendo*: cada adjacência que oscila,
cada custo que muda, cada prefixo que aparece e desaparece. Cada um vira um
evento pesquisável e passível de alerta.

Existem três Watchers, um por protocolo, construídos sobre a mesma
arquitetura:

<div class="grid cards" markdown>

-   :material-router-network:{ .lg .middle } __OSPF Watcher__

    ---

    Monitora mudanças de topologia OSPF ao vivo via GRE, Pure L2 ou BGP-LS.

    [:octicons-arrow-right-24: OSPF Watcher](ospf-watcher.md)

-   :material-router-network:{ .lg .middle } __IS-IS Watcher__

    ---

    O mesmo para o IS-IS, incluindo os níveis L1/L2 e IPv6.

    [:octicons-arrow-right-24: IS-IS Watcher](isis-watcher.md)

-   :material-transit-connection-variant:{ .lg .middle } __BMP Watcher__

    ---

    Sessões BGP, rotas e contexto de VPN e EVPN por uma estação BMP passiva.

    [:octicons-arrow-right-24: BMP Watcher](bmp-watcher.md)

</div>


## Onde os watchers funcionam { #where-watchers-work }

O Topolograph 3 funciona com o OSPF e o IS-IS Watcher 4.x; o Topolograph 2.x com o
watcher 3.x ([OSPF](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md),
[IS-IS](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)).

- Os watchers funcionam no topolograph.com e em um servidor self-hosted que foi
  [ativado](../getting-started/activation.md).
- Em um servidor self-hosted sem código de ativação, apenas o
  [BMP Watcher](bmp-watcher.md) no modo **Topology only** funciona.
- Até 3 watchers por conta no topolograph.com, e por instalação em um servidor
  self-hosted. BMP Watchers no modo **Topology only** não são contados.
- No topolograph.com, o acesso aos watchers dura 1 ano a partir do primeiro watcher e
  é renovado com um botão. No fim do prazo os watchers param; 30 dias depois eles são
  excluídos com seus grafos e eventos. Um servidor self-hosted não apaga esses dados.

## O que se vê no Topolograph

Os eventos de um watcher aparecem no grafo e na sua linha do tempo, na página
Monitoramento e na aba Eventos de um grafo.

![Eventos no grafo e na linha do tempo](../static/ui/events-timeline.png)

![Monitoramento: eventos por categoria no período](../static/ui/monitoring-histogram.png)

![Busca de eventos: a tabela filtrada por roteador, tipo de evento e período](../static/ui/event-search.png)

![O grafo no momento de um evento](../static/ui/graph-at-event.png)

![Uma mudança de custo de enlace destacada no grafo](../static/ui/cost-change-on-graph.png)

## O que um Watcher faz

Um Watcher escuta passivamente o plano de controle do IGP, por uma
[adjacência GRE](../ingestion/gre.md), uma [adjacência Pure L2](../ingestion/index.md#pure-l2-macvlan)
ou uma [sessão BGP-LS](../ingestion/bgp-ls.md). Ele mesmo envia a topologia e cada
mudança ao Topolograph. O Topolograph armazena os eventos, mantém o grafo atualizado
e envia os seus alertas.

```mermaid
flowchart LR
    W[Watcher] -->|snapshot + eventos| T[Topolograph<br/>linha do tempo + grafo]
    T --> A[Alertas<br/>webhook, Slack / Mattermost,<br/>Telegram, e-mail]
    W -.->|log local de eventos,<br/>sua própria exportação| E[ELK / Zabbix / WebHook]
```

![O Watcher coleta as mudanças; o Topolograph mostra o passado, o presente e o futuro](../assets/functional-watcher-role.png)

O Watcher coleta cada mudança do plano de controle. O Topolograph as guarda como histórico: mostra a topologia em qualquer momento passado, seu estado atual e o resultado de uma falha ou de uma mudança de custo antes que aconteça.

## Eventos detectados

Ambos os Watchers detectam as mesmas classes de mudança:

- **Adjacência de vizinho** up / down
- Mudanças de **custo de enlace** (métrica antiga → nova)
- **Redes/prefixos** aparecendo ou desaparecendo
- **Atributos de TE** adicionados, alterados ou removidos: admin group, largura de
  banda máxima/reservável/não reservada, métrica de TE (veja
  [Traffic Engineering](../analysis/traffic-engineering.md))

O IS-IS adicionalmente agrupa tudo por **nível (L1/L2)**.

## Modos de conexão

A configuração da conexão está em [Obtendo a topologia](../ingestion/index.md):

- [**Sessão GRE**](../ingestion/gre.md): um túnel GRE e uma adjacência IGP.
- [**Sessão Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): uma
  adjacência IGP em um segmento do host do watcher, sem túnel.
- [**Sessão BGP-LS**](../ingestion/bgp-ls.md): sem túnel e sem adjacência; o
  watcher recebe o que o roteador exporta.

## Instalando um watcher { #deployment-sizes }

Abra **Monitoramento**, pressione **+ Adicionar watcher**, escolha o tipo de watcher e
o modo de conexão, preencha os parâmetros e escolha a instalação:

| Instalação | Disponível em | Host do watcher | Log local de eventos |
| --- | --- | --- | :---: |
| **Watcher de um comando** | topolograph.com | Linux x86_64 com sudo e iproute2; sem Docker | ❌ |
| **Pacote Docker compose** | topolograph.com e self-hosted | Linux com sudo, Docker, Docker Compose v2, containerlab, git, curl, systemd | ✅ |

Execute o comando que a página mostra e depois configure o roteador a partir do
exemplo na mesma página. O comando do watcher de um comando contém um código que
funciona uma única vez, em até 10 minutos.

## Por que o watcher precisa de root { #root }

O comando de instalação começa com `sudo`, porque o watcher cria a própria rede no host:

| Modo | Para que serve o root |
| --- | --- |
| GRE, macvlan | um network namespace com o túnel GRE ou macvlan, o filtro de anúncios, os processos do FRR e a leitura de pacotes OSPF ou IS-IS |
| BGP-LS | o diretório de estado, e TCP 179 quando o roteador abre a sessão |

O watcher e o seu FRR são executados como root até pararem. A instalação com Docker também precisa de root para o containerlab, o serviço systemd e, no modo GRE, as regras de iptables.

Ao parar, o watcher remove o namespace, o túnel ou macvlan e as regras de iptables que adicionou. O token fica no host para a próxima inicialização, legível apenas pelo root. O BMP Watcher não precisa de root.

## Status do watcher

A página **Monitoramento** lista os seus watchers com tipo, modo, host, estado,
último evento e grafo.

| Estado | Significado |
| --- | --- |
| **aguardando conexão** | adicionado, mas o watcher ainda não contatou o Topolograph |
| **sem dados ainda** | o watcher está em execução; nenhum grafo chegou |
| **conectado** | o watcher está em execução e tem um grafo |
| **não conectado** | o watcher parou de responder |

Cada watcher tem o seu próprio token. Os watchers de uma conta aparecem juntos em
**Monitoramento**.

## Quando o Topolograph está inacessível

Um watcher 4.x precisa do Topolograph para iniciar. Se a conexão se perder depois,
ele guarda até 500 MB de mudanças e as envia em ordem quando a conexão volta. Um
reinício as descarta e envia um novo snapshot. Um watcher nunca funciona além do fim
da ativação; após uma renovação, ele recomeça com um novo snapshot.

## Alertas { #alerts }

O Topolograph envia alertas sobre eventos de watcher por **Webhook**,
**Slack / Mattermost**, **Telegram** ou **Email**: **Configurações** → **Alertas** →
**Adicionar canal**, depois **Adicionar regra** (adjacência caiu, rota padrão
perdida, nó em manutenção, pouca largura de banda livre em um enlace ou uma regra
própria).

Em um servidor self-hosted, o serviço `alert-sender` os entrega; veja
[Alertas](../reference/deployment.md#alerts) em Implantação.

## Exportando eventos { #exporting-events }

A sua própria exportação lê o log local de eventos do watcher: watcher 3.x, ou
watcher 4.x instalado como pacote Docker compose.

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
