# Segment Routing (SR)

O Topolograph lê o Segment Routing do IS-IS a partir de uma LSDB enviada:
**SRv6** (RFC 9352) e **SR-MPLS** (RFC 8667). Ele mostra quais SIDs cada
roteador e cada link anuncia e constrói a lista de SIDs SRv6 de um caminho.
Requer o Topolograph 3.0.23 ou posterior.

!!! tip "Experimente na demo"
    A demo aberta na primeira visita inclui um grafo IS-IS com SRv6: locators,
    SIDs End.X e SIDs de serviço End.DT4/DT6/DT46.

## O que o Topolograph lê { #what-topolograph-reads }

| Elemento | Pertence a | Nome na API | Definido em |
| --- | --- | --- | --- |
| Capacidades de SR: SRGB, SRLB, algoritmos, Node MSD | nó, por nível | `router_capabilities` | RFC 8667 §3, RFC 8491 |
| Capacidades de SRv6 (flag O) | nó, por nível | `router_capabilities` | RFC 9352 §2 |
| Locator SRv6 com seus SIDs End (End, End.DT4, End.DT6, End.DT46) | nó, por nível e topologia | `srv6_locators` | RFC 9352 §7, RFC 8986 |
| SID SRv6 End.X e LAN End.X | link, por nível | `srv6_end_x` | RFC 9352 §8 |
| Adj-SID e LAN Adj-SID | link, por nível | `adj_sids` | RFC 8667 §2.2 |
| Prefix-SID | rede | `prefix_sids` | RFC 8667 §2.1 |

Cada SID carrega a topologia em que foi anunciado (`mt_id`, RFC 5120).

## Por fornecedor { #sr-by-vendor }

O comando IS-IS habitual de cada fornecedor é suficiente, veja
[Fornecedores suportados](../reference/supported-vendors.md#is-is).

| Fornecedor | SRv6 | SR-MPLS |
| --- | --- | --- |
| Cisco IOS XR | Locators (os SIDs End não são exibidos) | |
| Nokia SR OS | | SRGB, algoritmos, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| FRRouting | Capacidades, locators, SIDs End, End.X, LAN End.X | SRGB, SRLB, algoritmos, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
| Huawei | Capacidades, locators, SIDs End, End.X | Adj-SID |
| ZTE | Capacidades, locators, SIDs End, End.X | |

Uma célula vazia significa que o parser ainda não lê isso dessa saída.
Compartilhe uma amostra de LSDB para adicionar o suporte.

## No grafo

- **Cartão do roteador**: as linhas **SRv6** e **Locators** listam os locators
  e os SIDs End; os SIDs de serviço são agrupados por comportamento (End.DT4,
  End.DT6, End.DT46).
- **Cartão do link**: a linha **End.X**.
- **Tabelas**: a coluna **Locator** da tabela de roteadores e a coluna
  **End.X SID** da tabela de links.
- A **busca** por **SID** encontra o roteador cujo locator contém o SID e o
  link do qual ele é o End.X.
- A **camada MT** mostra as topologias de cada link. Um link que está apenas na
  topologia IPv6 fica fora dos caminhos da topologia padrão.

Os valores de SR-MPLS (SRGB, Prefix-SID, Adj-SID) estão na API.

## Lista de SIDs SRv6 de um caminho { #srv6-sid-list }

Quando o grafo contém SRv6, cada caminho mais curto recebe uma **Lista de SIDs
SRv6** em duas formas:

- **Mínima**: SIDs de nó onde o caminho mais curto do IGP segue o caminho, SIDs
  End.X onde ele sairia dele.
- **Estrita**: o SID End.X de cada salto, depois o SID de nó do destino.

As listas são construídas na menor topologia em que todos os roteadores do
caminho têm um locator. Uma lista fica vazia (`null`) quando um SID necessário
não é anunciado; a lista estrita também fica vazia quando um salto tem vários
links paralelos de mesmo custo.

A API pública os retorna como `sid_lists`, uma entrada por caminho. Cada SID
também carrega seu comportamento e os roteadores a que pertence, omitidos
abaixo:

```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://topolograph.com/api/graph/<graph_time>/path/router1/router6
```

```json
{
  "spt_path_nodes_name_as_ll_in_ll": [["router1", "router3", "router6"]],
  "cost": 20,
  "sid_lists": [{
    "mt_id": 2,
    "minimal": [{"sid": "fc00:0:6::"}],
    "strict": [
      {"sid": "fc00:0:1:1::"},
      {"sid": "fc00:0:3:4::"},
      {"sid": "fc00:0:6::"}
    ]
  }]
}
```

Com o [Python SDK](../automation/python-sdk.md) (0.6.0 ou posterior):

```python
path = graph.paths.shortest("router1", "router6")
for sid_list in path.sid_lists or []:
    print([sid["sid"] for sid in sid_list["minimal"] or []])
```
