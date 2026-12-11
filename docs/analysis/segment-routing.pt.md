---
description: "Segment Routing IS-IS lido da LSDB: locators SRv6, SIDs End.X e End.DT4/DT6/DT46 (RFC 9352), SR-MPLS (RFC 8667) e a lista de SIDs SRv6 de um caminho."
---

# Segment Routing (SR)

O Topolograph lê o Segment Routing do IS-IS a partir de uma LSDB enviada:
**SRv6** (RFC 9352) e **SR-MPLS** (RFC 8667). Ele mostra quais SIDs cada
roteador e cada link anuncia e constrói a lista de SIDs SRv6 de um caminho.
Requer o Topolograph 3.0.23 ou posterior.

!!! tip "Runbook prático"
    [Runbook de SRv6](https://topolograph.com/pt/docs/rb-srv6): uma mudança por vez em um laboratório containerlab, verificada no Topolograph.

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
| FRRouting | Capacidades, locators, SIDs End, End.X, LAN End.X; NEXT-CSID uN, uA, uDT4/DT6/DT46 (3.0.24) | SRGB, SRLB, algoritmos, Node MSD, Prefix-SID, Adj-SID, LAN Adj-SID |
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

## Tipo de caminho SR { #sr-path-type }

Requer Topolograph 3.0.24 ou posterior. Num grafo com SRv6, **Caminhos** ganha
o tipo de caminho **SR**. **De** é o roteador de cabeça, o que coloca o
cabeçalho.

- **De + Para**: o caminho mais curto do IGP com as suas listas de SIDs. O
  cartão do caminho mostra o tamanho do cabeçalho; a tabela **Cabeçalho SRv6**
  tem uma linha por SID: o endereço do cabeçalho que o leva, o seu comportamento
  e o segmento que ele dirige. A tabela alterna entre a lista mínima e a
  estrita, comprimida ou não.
- **De + Lista de SIDs**: o Topolograph percorre a lista como os roteadores a
  encaminham e desenha para onde o pacote vai. Com **Para** preenchido, também
  verifica que a lista termina ali.

![Tipo de caminho SR de r1 a r8 com o cabeçalho SRv6 comprimido na tabela](../static/ui/sr-path-type.png)

### Listas de SIDs comprimidas (NEXT-CSID) { #compressed-sid-lists }

Com NEXT-CSID (RFC 9800, uSID: `uN`, `uA`), vários SIDs que partilham um bloco
de locator cabem num endereço de 128 bits: cada SID ocupa só os seus bits de nó
e de função depois do bloco. Uma lista estrita de 8 SIDs em 7 saltos cabe em
4 endereços:

| | Endereços | SRH |
| --- | --- | --- |
| Sem compressão | 8 | 136 B |
| Comprimida | 4 | 72 B |

O SRH custa 8 + 16 B por endereço; um único endereço não precisa de SRH. Um SID
de outro bloco, com bits de argumento ou sem comportamento NEXT-CSID mantém o
seu próprio endereço.

Na API cada entrada de `sid_lists` tem `compressed`, um item por endereço com
os SIDs que ele leva:

```json
"compressed": {
  "strict": [
    {"sid": "fc00:0:1:e000:2:e001:3:e001",
     "sids": ["fc00:0:1:e000::", "fc00:0:2:e001::", "fc00:0:3:e001::"]}
  ]
}
```

### Percorrer uma lista de SIDs { #walk-a-sid-list }

Cole SIDs e endereços comprimidos separados por espaços, vírgulas ou quebras de
linha (até 64). Cada endereço corresponde ao SID End ou End.X com a maior
concordância de bits de locator, nó e função; um SID NEXT-CSID adianta o
seguinte. Entre SIDs o pacote segue os caminhos mais curtos do IGP da topologia
do SID, e um SID End.X atravessa depois o seu enlace. Um SID de
desencapsulamento (End.DT4/DT6/DT46) termina o percurso no seu roteador.

Uma lista que para antes mostra onde e porquê:

| Motivo | Quando |
| --- | --- |
| `unknown_sid` | Nenhum roteador anuncia o SID seguinte |
| `unreachable` | O roteador do SID seguinte não é alcançável de onde está o pacote |
| `not_an_address` | Uma entrada não é um endereço IPv6 |
| `ends_before_to` | A lista termina noutro roteador que não **Para** |

![Uma lista de SIDs que para em r3 num SID que nenhum roteador anuncia](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  https://topolograph.com/api/graph/<graph_time>/srv6-path \
  -d '{"head": "r1", "to": "r8", "sid_list": "fc00:0:1:e000:2:e001:3:e001 fc00:0:7::"}'
```

Com o [SDK Python](../automation/python-sdk.md):

```python
walk = graph.paths.srv6("r1", ["fc00:0:1:e000:2:e001:3:e001", "fc00:0:7::"], to="r8")
print(walk.cost, walk.failure)
```

A ferramenta de caminho mais curto do MCP aceita a mesma lista em `sid_list`.

### Verificação de compressão { #compression-check }

Num grafo com SRv6, a pontuação da rede acrescenta a verificação **Compressão
SRv6**. Falha quando um roteador não anuncia um SID End comprimido, quando
roteadores de um mesmo bloco de locator anunciam estruturas de SID diferentes
ou quando se misturam roteadores NEXT-CSID e REPLACE-CSID.

![A verificação Compressão SRv6 na pontuação da rede](../static/ui/sr-score.png)
