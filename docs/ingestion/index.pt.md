---
description: "As quatro formas de enviar o banco de estado de enlace OSPF ou IS-IS ao Topolograph: arquivo de texto ou um watcher via GRE, Pure L2 (macvlan) ou BGP-LS, com comparação."
---

# Obtendo a topologia

Tudo o que o Topolograph faz começa com o seu banco de dados de estado de
enlace (LSDB). Existem quatro formas de importá-lo: escolha a que combina com o
quanto você quer se envolver na operação.

```mermaid
flowchart LR
    subgraph Rede
      R[Roteador<br/>OSPF / IS-IS]
    end
    R -->|copiar/colar<br/>show ... database| F[Arquivo de texto]
    R -->|adjacência OSPF/IS-IS<br/>via GRE| W1[Watcher]
    R -->|adjacência OSPF/IS-IS<br/>no segmento L2| W3[Watcher]
    R -->|sessão BGP-LS| W2[Watcher]
    F --> T[Topolograph]
    W1 --> T
    W3 --> T
    W2 --> T
```

## Escolhendo um método

<div class="grid cards" markdown>

-   :material-file-document-outline:{ .lg .middle } __Envio de arquivo de texto__

    ---

    Copie a saída de `show ... database` de **um** roteador e envie-a. Nada
    para implantar; nada toca a rede.

    **Ideal para:** auditorias, análises pontuais, planejamento offline de cenários hipotéticos.

    [:octicons-arrow-right-24: Envio de arquivo de texto](text-file.md)

-   :material-tunnel:{ .lg .middle } __Sessão GRE__

    ---

    Um Watcher forma uma adjacência OSPF/IS-IS via **túnel GRE** e encaminha
    as mudanças de estado de enlace em tempo real. Funciona com qualquer
    roteador capaz de construir um túnel GRE.

    **Ideal para:** monitoramento contínuo de uma rede existente.

    [:octicons-arrow-right-24: Sessão GRE](gre.md)

-   :material-ethernet:{ .lg .middle } __Sessão Pure L2 (macvlan)__

    ---

    Um Watcher entra em uma interface existente do host com um segundo endereço
    MAC e forma uma adjacência OSPF/IS-IS nesse segmento. **Sem túnel.**

    [:octicons-arrow-right-24: Pure L2 (macvlan)](#pure-l2-macvlan)

-   :material-transit-connection-variant:{ .lg .middle } __Sessão BGP-LS__

    ---

    O roteador exporta sua topologia OSPF/IS-IS via **BGP-LS** ao Watcher.
    **Sem túnel, sem adjacência IGP.**

    **Ideal para:** roteadores que já suportam BGP-LS.

    [:octicons-arrow-right-24: Sessão BGP-LS](bgp-ls.md)

</div>

## Em resumo

| | Arquivo de texto | Sessão GRE | Sessão Pure L2 | Sessão BGP-LS |
| --- | --- | --- | --- | --- |
| Atualizações ao vivo | ❌ apenas snapshot | ✅ | ✅ | ✅ |
| Implantar um Watcher | ❌ | ✅ | ✅ | ✅ |
| Túnel necessário | — | ✅ GRE | ❌ | ❌ |
| Configuração do roteador | nenhuma | túnel GRE + OSPF/IS-IS | OSPF/IS-IS ponto a ponto na interface | exportação BGP-LS |
| Carrega atributos de TE | ✅ (LSA opaca) | ✅ | ✅ | ✅ |
| Bom para monitoramento/alertas | ❌ | ✅ | ✅ | ✅ |

!!! tip "Envio programático"
    Todos os métodos colocam um snapshot da topologia no mesmo lugar. Também é
    possível enviar texto de LSDB pela [API REST e pelo SDK Python](../automation/python-sdk.md),
    incluindo a coleta automática a partir dos dispositivos via SSH.

## Pure L2 (macvlan) { #pure-l2-macvlan }

- **Host do watcher:** uma interface no segmento L2 do roteador, por exemplo `ens192`
  ou a interface VLAN `ens192.100`, e o módulo de kernel `macvlan`. Um watcher por
  interface pai.
- **Switch ou hipervisor:** a porta precisa aceitar o segundo endereço MAC do watcher
  (no VMware: modo promíscuo ou forged transmits).
- **Roteador:** tipo de rede point-to-point na interface desse segmento
  ([RFC 5309](https://datatracker.ietf.org/doc/html/rfc5309)):
  `ip ospf network point-to-point` ou `isis network point-to-point`, e o mesmo MTU
  do lado do watcher.

Adicione um watcher em **Monitoramento**, escolha **Pure L2 (macvlan)** e use o
exemplo de configuração do roteador que a página mostra. O filtro de anúncios está
sempre ligado neste modo.

## E o monitoramento?

As sessões GRE, Pure L2 e BGP-LS são mantidas pelo **OSPF Watcher** e pelo **IS-IS
Watcher**. Um Watcher alimenta o grafo e registra cada mudança como um evento que
pode ser pesquisado e gerar alertas, veja
[Monitoramento em tempo real](../monitoring/index.md).
