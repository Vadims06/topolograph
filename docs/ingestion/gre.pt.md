---
description: "Modo GRE dos Watchers OSPF e IS-IS: uma adjacência sobre um túnel GRE envia mudanças de estado de enlace ao Topolograph ao vivo, com um filtro de anúncios."
---

# Sessão GRE

No **modo GRE**, um Watcher forma uma adjacência OSPF/IS-IS real com um dos
seus roteadores por um **túnel GRE** ([RFC 2784](https://datatracker.ietf.org/doc/html/rfc2784))
e envia cada mudança de estado de enlace ao Topolograph. Ao contrário de um arquivo
de texto, este é um feed *ao vivo*: o grafo e a linha do tempo de eventos são
atualizados conforme a rede muda.

```mermaid
flowchart LR
    R[Roteador] <-->|Túnel GRE<br/>adjacência OSPF / IS-IS| W[Watcher<br/>FRR + filtro de anúncios]
    W -->|snapshot + eventos| T[Topolograph]
```

## Como funciona

- O Watcher executa o FRR em seu próprio namespace de rede, então não altera o
  roteamento do host nem outros watchers.
- O FRR forma uma adjacência OSPF ou IS-IS com o seu roteador pelo túnel, e o
  roteador inunda o banco de dados de estado de enlace para ele como para qualquer
  vizinho.
- O Watcher transforma cada mudança em um evento para o Topolograph.

!!! warning "O Watcher é passivo"
    Um filtro de anúncios no túnel do watcher descarta tudo o que o FRR anunciaria
    além da própria rede do túnel do watcher. Veja
    [Modo somente-escuta](../monitoring/ospf-watcher.md#listen-only-mode-xdp).

## 1. Adicione o watcher

Em **Monitoramento**, pressione **+ Adicionar watcher**, escolha **OSPF Watcher** ou
**IS-IS Watcher**, depois **GRE**, e preencha os endereços. Execute no host do watcher
o comando que a página mostra. Veja
[instalando um watcher](../monitoring/index.md#deployment-sizes).

O host precisa do módulo de kernel `ip_gre`, e o firewall dele deve permitir GRE
(protocolo IP 47) vindo do roteador. O pacote Docker compose também precisa de
`iptables` e `conntrack`.

## 2. Configure o túnel no roteador

A página mostra a configuração com os seus endereços preenchidos. Um exemplo Cisco
IOS para OSPF:

```text
interface Tunnel0
 ip address <tunnel-ip-on-router> 255.255.255.252
 tunnel mode gre ip
 tunnel source <router-ip>
 tunnel destination <watcher-host-ip>
 ip ospf <process-id> area <area>
 ip ospf network point-to-point
```

Para IS-IS, use `ip router isis <name>` e `isis network point-to-point` no túnel.

## 3. Verifique a adjacência

No roteador:

```text
show ip ospf neighbor      # OSPF
show isis neighbor         # IS-IS
```

O watcher aparece como vizinho, e em **Monitoramento** o estado dele passa a
**conectado**. Caso contrário, veja Solução de problemas na página do
[OSPF Watcher](../monitoring/ospf-watcher.md#troubleshooting).

## GRE vs BGP-LS

O modo GRE precisa de um túnel e de uma adjacência IGP por área OSPF ou área L1 do
IS-IS. Se os seus roteadores conseguem exportar a topologia via **BGP-LS**, esse modo
não precisa de nenhum dos dois. Se o host do watcher tem uma interface no segmento L2
do roteador, o [Pure L2 (macvlan)](index.md#pure-l2-macvlan) não precisa de túnel.

[:octicons-arrow-right-24: Compare com o BGP-LS](bgp-ls.md)

Para o Topolograph 2.x (watcher 3.x), siga o README do
[OSPF Watcher](https://github.com/Vadims06/ospfwatcher/blob/v3.3.0/README.md) ou do
[IS-IS Watcher](https://github.com/Vadims06/isiswatcher/blob/v3/README.md).

---

**Próximo:** veja o que o Watcher faz com o feed →
[OSPF Watcher](../monitoring/ospf-watcher.md) ·
[IS-IS Watcher](../monitoring/isis-watcher.md)
