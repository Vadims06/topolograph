---
description: O IS-IS Watcher escuta o plano de controle IS-IS via GRE, Pure L2 ou BGP-LS e envia mudanças de adjacência, custo, rede e TE ao Topolograph.
---

# IS-IS Watcher

O **IS-IS Watcher** é a contraparte para IS-IS do [OSPF Watcher](ospf-watcher.md).
Ele escuta passivamente o plano de controle do IS-IS por uma
[adjacência GRE](../ingestion/gre.md), uma
[adjacência Pure L2](../ingestion/index.md#pure-l2-macvlan) ou
[BGP-LS](../ingestion/bgp-ls.md), e ele mesmo envia cada mudança ao Topolograph.

O Topolograph 3 funciona com o watcher 4.x. Para o Topolograph 2.x, use o watcher 3.x
([README](https://github.com/Vadims06/isiswatcher/blob/v3/README.md)). Veja
[onde os watchers funcionam](index.md#where-watchers-work).

!!! tip "Runbook prático"
    [Runbook de IS-IS Watcher](https://topolograph.com/pt/docs/rb-isis): uma mudança por vez em um laboratório containerlab, verificada no Topolograph.

[:simple-github: vadims06/isiswatcher](https://github.com/Vadims06/isiswatcher){ .md-button }

## Eventos detectados

- Adjacência de vizinho IS-IS **Up/Down**
- **Mudanças de custo** de enlace IS-IS
- Redes IS-IS **aparecendo/desaparecendo**
- **Atributos de TE** do IS-IS: administrative group, largura de banda
  máxima do enlace, largura de banda máxima reservável, largura de banda
  não reservada, métrica padrão de TE e shared risk link group (SRLG)
- **Flags de nó** do IS-IS: transições de **overload (OL)** e
  **attached (ATT)**

Tudo é agrupado por **nível do IS-IS (L1/L2)** na linha do tempo:

![A página Monitoramento com eventos do watcher](../static/ui/monitoring-histogram.png)

!!! example "Como os níveis aparecem"
    Uma captura típica pode mostrar: uma mudança de métrica em um enlace
    aparecendo como **logs duplicados tanto para L1 quanto para L2**; um
    roteador ficando **down apenas para L2** depois que
    `isis circuit-type level-1` é aplicado; uma mudança de métrica
    posterior vista **apenas em L1**; e uma nova rede stub aparecendo
    **em L2**.

## Conectando-o

Adicione o watcher em **Monitoramento** ([instalando um watcher](index.md#deployment-sizes))
e escolha o modo de conexão:

- [**GRE**](../ingestion/gre.md): uma adjacência IS-IS sobre um túnel GRE.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): uma adjacência
  IS-IS em um segmento do host do watcher. Configure `isis network point-to-point`
  no roteador ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)): em um
  segmento broadcast um dos lados se torna DIS, e a prioridade 0 não impede isso.
- [**BGP-LS**](../ingestion/bgp-ls.md): o roteador exporta seu banco de dados IS-IS
  ao watcher.

Nos modos GRE e Pure L2, um filtro de anúncios deixa sair apenas o LSP mínimo do
próprio watcher. Ele está sempre ligado no modo Pure L2 e ligado por padrão no modo
GRE.

!!! warning "Uma adjacência por escopo de inundação"
    O IS-IS inunda o Level 1 dentro de uma área e o Level 2 pelo backbone. No modo
    GRE ou Pure L2, um watcher vê apenas o que é inundado na sua adjacência, então
    adicione um watcher para cada área L1 que quiser monitorar. No modo BGP-LS ele
    vê o que o roteador exporta.

## Suporte a TLV e métricas

O IS-IS Watcher analisa tanto métricas no estilo antigo (narrow) quanto no
estilo novo (wide), e suporta alcançabilidade IPv6. As TLVs que ele
entende, e a matriz de suporte por fornecedor, são resumidas na página
[Fornecedores suportados](../reference/supported-vendors.md#is-is-tlv-support).

TLVs principais: IS Reachability (2), Extended IS Reachability (22), IPv4
Internal/Extended Reachability (128/135) e IPv6 Reachability (236).

## Laboratório rápido (containerlab)

Um laboratório em `containerlab/isis01` no
[repositório do watcher](https://github.com/Vadims06/isiswatcher) permite testar o
monitoramento de IS-IS de ponta a ponta. O
[runbook de IS-IS Watcher](https://topolograph.com/pt/docs/rb-isis) o percorre,
incluindo como adicionar o watcher dele em **Monitoramento**.

## Formato do log de eventos

O watcher 3.x, e o watcher 4.x instalado como pacote Docker compose, também gravam
um log local de eventos com os mesmos registros separados por vírgula do OSPF
Watcher, mais o **nível** do IS-IS. Veja o
[formato de log do OSPF Watcher](ospf-watcher.md#event-log-format) para exemplos, e
[exportando eventos](index.md#exporting-events). O watcher de um comando não grava
log local.

---

**Relacionado:** [OSPF Watcher](ospf-watcher.md) ·
[Traffic Engineering](../analysis/traffic-engineering.md) ·
[ELK / Kibana](elk-kibana.md)
