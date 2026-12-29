---
description: "Modo BGP-LS dos Watchers OSPF e IS-IS (RFC 9552): o roteador exporta seu banco de dados de estado de enlace ao watcher, sem túnel GRE nem adjacência IGP."
---

# Sessão BGP-LS

O **BGP-LS** (BGP Link-State, [RFC 9552](https://datatracker.ietf.org/doc/html/rfc9552))
permite que um roteador exporte seu banco de dados de estado de enlace do
OSPF ou IS-IS para o BGP. No **modo BGP-LS**, o Watcher o recebe e alimenta o
Topolograph **sem túnel GRE nem adjacência IGP**.

## Como funciona

```mermaid
flowchart LR
    R[Roteador<br/>OSPF / IS-IS] <-->|Sessão BGP-LS<br/>TCP 179| W[Watcher<br/>OSPF / IS-IS]
    W -->|snapshot + eventos| T[Topolograph]
```

O próprio Watcher faz peering com o roteador. Ele recebe o que o roteador exporta,
envia a topologia ao Topolograph e depois envia cada mudança como um evento.

## 1. Adicione o watcher

Em **Monitoramento**, pressione **+ Adicionar watcher**, escolha **OSPF Watcher** ou
**IS-IS Watcher**, depois **BGP-LS**. Informe o endereço do roteador, os números de AS
do roteador e do watcher e o router-id do watcher, e execute o comando que a página
mostra. Veja [instalando um watcher](../monitoring/index.md#deployment-sizes).

Por padrão, o watcher conecta à porta TCP 179 do roteador. Com o **Passive mode**
(em Avançado), o roteador conecta à porta TCP 179 do host do watcher: libere-a apenas
para o endereço do roteador; um watcher passivo por host.

## 2. Configure o BGP-LS no roteador

Habilite a address family BGP link-state em direção ao host do watcher e exporte o
banco de dados do IGP para ela. A página **+ Adicionar watcher** mostra um exemplo
(Cisco IOS-XR para OSPF, Juniper Junos para IS-IS). No IOS-XR:

```text
router ospf 1
 distribute link-state
!
router bgp <router-as>
 address-family link-state link-state
 !
 neighbor <watcher-host-ip>
  remote-as <watcher-as>
  ! for eBGP: ebgp-multihop 255
  address-family link-state link-state
```

## 3. Verifique a sessão BGP-LS { #3-verify-the-bgp-ls-session }

O watcher imprime

```text
BGP-LS session with <router> established
```

A topologia chega assim que a exportação do roteador é coletada, e em
**Monitoramento** o watcher passa a **conectado**. Se a linha não aparecer, verifique
no roteador se o vizinho está ativo na address family link-state e se a porta TCP 179
está aberta.

## Traffic Engineering via BGP-LS

O BGP-LS carrega atributos de enlace de TE: administrative group/color, largura de
banda máxima e reservável, largura de banda não reservada e a métrica padrão de TE
([RFC 9552, seção 5.3.2](https://datatracker.ietf.org/doc/html/rfc9552#section-5.3.2)).
Veja [Traffic Engineering](../analysis/traffic-engineering.md).

## BGP-LS vs GRE

| | GRE | BGP-LS |
| --- | --- | --- |
| Túnel necessário | ✅ GRE | ❌ |
| Adjacência IGP | ✅ | ❌ |
| Recurso do roteador | GRE + OSPF/IS-IS | Exportação BGP-LS |
| O que o watcher vê | a área ou o nível da sua adjacência | o que o roteador exporta |

[:octicons-arrow-right-24: Compare com o GRE](gre.md)

Para o Topolograph 2.x (watcher 3.x), siga o README do
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) ou do
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Próximo:** veja o que o Watcher faz com o feed →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
