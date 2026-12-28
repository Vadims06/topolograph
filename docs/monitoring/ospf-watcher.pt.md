---
description: O OSPF Watcher escuta o plano de controle OSPF via GRE, Pure L2 ou BGP-LS e envia mudanças de adjacência, custo e rede ao Topolograph.
---

# OSPF Watcher

O **OSPF Watcher** é uma ferramenta de monitoramento para mudanças de
topologia OSPF. Ele escuta passivamente o plano de controle do OSPF por uma
[adjacência GRE](../ingestion/gre.md), uma
[adjacência Pure L2](../ingestion/index.md#pure-l2-macvlan) ou
[BGP-LS](../ingestion/bgp-ls.md), e ele mesmo envia cada mudança ao Topolograph.

O Topolograph 3 funciona com o watcher 4.x. Para o Topolograph 2.x, use o watcher 3.x
([README](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md)). Veja
[onde os watchers funcionam](index.md#where-watchers-work).

!!! tip "Runbook prático"
    [Runbook de OSPF Watcher](https://topolograph.com/pt/docs/rb-ospf): uma mudança por vez em um laboratório containerlab, verificada no Topolograph.

[:simple-github: vadims06/ospfwatcher](https://github.com/Vadims06/ospfwatcher){ .md-button }

## Eventos detectados

- Adjacência de vizinho OSPF **Up/Down**
- **Mudanças de custo** de enlace OSPF
- Redes OSPF **aparecendo/desaparecendo**
- **Atributos de TE** do OSPF (via LSA opaca ou BGP-LS): administrative
  group, largura de banda máxima do enlace, largura de banda máxima
  reservável, largura de banda não reservada, métrica padrão de TE e
  shared risk link group (SRLG)
- **Mudanças de papel de nó** do OSPF: um roteador se tornando (ou deixando
  de ser) um **ABR** (Area Border Router), um **ASBR** (AS Boundary
  Router), ou entrando/saindo do **max-metric** (stub router da
  [RFC 6987](https://datatracker.ietf.org/doc/html/rfc6987): todos os enlaces de
  trânsito anunciados com a métrica máxima para desviar o tráfego de trânsito; o
  equivalente do OSPF ao overload bit do IS-IS)

![Eventos no grafo e na linha do tempo](../static/ui/events-timeline.png)

![Uma mudança de custo de enlace destacada no grafo](../static/ui/cost-change-on-graph.png)

![Eventos agrupados por roteador na linha do tempo](../static/ui/events-by-router.png)

## Conectando-o

Adicione o watcher em **Monitoramento** ([instalando um watcher](index.md#deployment-sizes))
e escolha o modo de conexão:

- [**GRE**](../ingestion/gre.md): uma adjacência OSPF sobre um túnel GRE.
- [**Pure L2 (macvlan)**](../ingestion/index.md#pure-l2-macvlan): uma adjacência
  OSPF em um segmento do host do watcher.
- [**BGP-LS**](../ingestion/bgp-ls.md): o roteador exporta seu banco de dados OSPF
  ao watcher.

## Laboratório rápido (containerlab) { #quick-lab-containerlab }

Um laboratório de roteadores FRR em `containerlab/ospf01` no
[repositório do watcher](https://github.com/Vadims06/ospfwatcher) permite observar
mudanças de OSPF sem hardware real. O
[runbook de OSPF Watcher](https://topolograph.com/pt/docs/rb-ospf) o percorre,
incluindo como adicionar o watcher dele em **Monitoramento**.

## Formato do log de eventos { #event-log-format }

O watcher 3.x, e o watcher 4.x instalado como pacote Docker compose, também gravam
cada evento em um log local como uma linha separada por vírgulas. O watcher de um
comando não grava log local. Um evento de host (adjacência):

```text
2023-01-01T00:00:00Z,demo-watcher,host,10.10.10.4,down,10.10.10.5,01Jan2023_00h00m00s_7_hosts,0,1234,192.168.145.5
```

> `10.10.10.5` detectou que o host `10.10.10.4`, na interface com
> `192.168.145.5`, na área `0` / AS `1234`, ficou **down** no timestamp.

Um evento de mudança de métrica:

```text
2023-01-01T00:00:00Z,demo-watcher,network,192.168.13.0/24,changed,old_cost:10,new_cost:12,10.10.10.1,01Jan2023_00h00m00s_7_hosts,0.0.0.0,1234,internal,0
```

> `10.10.10.1` detectou que a métrica da rede stub interna
> `192.168.13.0/24` mudou de `10` para `12`.

Um evento de mudança de flag de nó:

```text
2023-01-01T00:00:00Z,demo-watcher,node,10.1.1.3,changed,attr:abr,old:0,new:1,10.1.1.3,01Jan2023_00h00m00s_7_hosts,0,1234
```

> `10.1.1.3` se anunciou como um **ABR** (`abr` `0` → `1`). Um evento é
> emitido para cada flag alterada (`abr`, `asbr`, `maxmetric` para o OSPF;
> `overload`, `attached` para o IS-IS). Entrar em max-metric também emite
> um evento `metric` por enlace, já que o custo de todo enlace de trânsito
> salta para o máximo.

Essas linhas são o que se [exporta](index.md#exporting-events) para o
[ELK](elk-kibana.md), o [Zabbix](zabbix.md) e os [Webhooks](webhooks.md).

## Modo somente-escuta (filtro de anúncios) { #listen-only-mode-xdp }

Nos modos GRE e Pure L2, o Watcher executa uma instância real do FRR, então ele
nunca pode injetar prefixos no seu domínio OSPF. Um filtro eBPF na interface do
watcher deixa sair apenas a Router LSA mínima do próprio watcher: um LS Update que
anuncie mais, por exemplo um `8.8.8.8/32` redistribuído como LSA 5 ou uma rede stub
extra na LSA 1, é descartado antes de sair. Hello, Database Description, LS Request
e LS Ack passam sem alteração.

O filtro está sempre ligado no modo Pure L2. No modo GRE ele vem ligado por padrão,
em **Avançado** ao adicionar o watcher. Ao iniciar, o watcher imprime uma destas
linhas:

```text
Announcement filter is attached to <interface>: only the watcher's own minimal Router LSA can leave
Announcement filter is off for this watcher
```

O modo BGP-LS não tem FRR nem filtro.

## Solução de problemas { #troubleshooting }

O watcher imprime o que está esperando.

- `FRR does not have any neighbors, please set up the GRE tunnel or the L2 segment and build OSPF adjacency first.`
  Verifique o túnel ou o segmento e `show ip ospf neighbor` no roteador. No modo GRE,
  verifique se o firewall do host permite GRE (protocolo IP 47).
- `FRR does not report an OSPF area yet, please enable OSPF on the GRE or L2 interface.`
  Habilite o OSPF no lado do roteador do túnel ou do segmento.
- BGP-LS: não há a linha `BGP-LS session with <router> established`. Veja
  [verificando a sessão](../ingestion/bgp-ls.md#3-verify-the-bgp-ls-session).

---

**Relacionado:** [IS-IS Watcher](isis-watcher.md) ·
[ELK / Kibana](elk-kibana.md) · [Zabbix](zabbix.md) · [Webhooks](webhooks.md)
