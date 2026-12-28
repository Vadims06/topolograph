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
| Huawei | Capacidades, locators, SIDs End, End.X; End.X REPLACE-CSID (flavor COC) | Adj-SID |
| ZTE | Capacidades, locators, SIDs End, End.X; SIDs End NEXT-CSID | |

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

As listas são lidas somente na topologia IS-IS em que o caminho foi calculado
(`mt_id`, [RFC 5120](https://www.rfc-editor.org/rfc/rfc5120)); os locators e os
seus SIDs pertencem a uma topologia
([RFC 9352 §5](https://www.rfc-editor.org/rfc/rfc9352#section-5)). Quando o SRv6
de uma rede é anunciado na MT 2, a topologia IPv6
([RFC 5120 §7.5](https://www.rfc-editor.org/rfc/rfc5120#section-7.5)), um caminho
pedido sem `mt_id` é calculado na topologia 0 e as suas listas são `null`: é
preciso indicar `mt_id=2`. Uma lista também é `null` quando um SID necessário não
é anunciado; a lista estrita também é `null` quando um salto tem vários links
paralelos de mesmo custo. Antes da 3.2.2 as listas vinham da menor topologia em
que todos os roteadores do caminho tinham um locator.

A API pública as devolve como `sid_list` em cada item de `paths`. Cada SID
também traz o seu comportamento e os roteadores a que pertence, omitidos a
seguir:

```bash
curl -H "Authorization: Bearer <token>" \
  "https://topolograph.com/api/graph/<graph_time>/path/router1/router6?mt_id=2"
```

```json
{
  "cost": 20,
  "paths_count": 1,
  "paths": [{
    "cost": 20,
    "nodes": ["..."],
    "links": ["..."],
    "sid_list": {
      "mt_id": 2,
      "minimal": [{"sid": "fc00:0:6::"}],
      "strict": [
        {"sid": "fc00:0:1:1::"},
        {"sid": "fc00:0:3:4::"},
        {"sid": "fc00:0:6::"}
      ],
      "compressed": {"...": "see below"}
    }
  }],
  "...": "..."
}
```

Com o [Python SDK](../automation/python-sdk.md) (1.0.0 ou posterior, que aceita
`mt_id`):

```python
path = graph.paths.shortest("router1", "router6", mt_id=2)
for p in path.paths:
    sid_list = p.get("sid_list") or {}
    print([sid["sid"] for sid in sid_list.get("minimal") or []])
```

## Tipo de caminho SR { #sr-path-type }

Requer Topolograph 3.0.24 ou posterior. Num grafo com SRv6, **Caminhos** ganha
o tipo de caminho **SR**. **De** é o roteador de cabeça, o que coloca o
cabeçalho.

- **De + Para**: o caminho mais curto do IGP com as suas listas de SIDs. O
  cartão do caminho mostra o roteador de origem e o endereço de destino do
  cabeçalho; a tabela **Cabeçalho SRv6** tem uma linha por SID: o endereço do
  cabeçalho que o leva, o seu comportamento, a compressão, os flavors e o
  segmento que ele dirige. A tabela alterna entre a lista mínima e a estrita,
  comprimida ou não.
- **De + Lista de SIDs**: o Topolograph percorre a lista como os roteadores a
  encaminham e desenha para onde o pacote vai. Com **Para** preenchido, também
  verifica que a lista termina ali.

![Tipo de caminho SR de router1 a router6 com o cabeçalho SRv6 na tabela](../static/ui/sr-path-type.png)

### Seletor de compressão { #compression-selector }

Requer Topolograph 3.2.2 ou posterior. O formulário SR tem a escolha
**Compression** para as listas de SIDs do caminho:

- **Auto**: entre os formatos que algum SID do caminho oferece, o de menos
  entradas; em caso de empate vence o NEXT-CSID, e sem nenhum formato oferecido
  não há compressão. É a escolha inicial.
- **Sem compressão**, **NEXT-CSID**, **REPLACE-CSID**: esse formato.

A escolha fica desativada enquanto o campo da lista de SIDs está preenchido,
porque essa lista é percorrida como foi digitada. A escolha **Topologia IS-IS**
ao lado aparece num grafo com várias topologias e, no tipo SR, começa na menor
topologia em que todos os roteadores com locator a anunciam (MT 2 na demo). Na
tabela **Cabeçalho SRv6** um formato que nenhum SID do caminho oferece continua
visível, com uma dica que o nomeia. Na API a mesma escolha é `compression`
(`auto`, `none`, `next`, `replace`); o formato usado está em
`compressed.compression`.

### Compositor de listas de SIDs { #sid-list-composer }

Requer Topolograph 3.2.2 ou posterior. O botão **Compor** no fim do campo
**IPv6 Destination ou lista de SIDs** monta uma lista de SIDs com roteadores e
links em vez de digitá-la:

- Um **Roteador ou link** é escolhido pelo nome, ou com um clique num roteador ou
  link do grafo: um roteador adiciona o seu SID End, um link o seu SID End.X.
- Uma **CSID sequence** tem um só formato: **Sem compressão**, **NEXT-CSID** ou
  **REPLACE-CSID**, definido pelo seu primeiro SID. Outro formato vai numa nova
  sequência (**+ CSID sequence**) ou depois de limpar esta.
- O servidor empacota as sequências em endereços de 128 bits. O painel desenha
  cada endereço em grupos de 16 bits, colore a parte que cada SID ocupa e mostra
  **Source Address**, **Destination Address**, **Segments Left** e **Last Entry**
  do cabeçalho; a cruz de um SID o remove.
- O roteador de cabeça limita a lista: o número de SIDs que ele pode adicionar ao
  SRH (Maximum H.Encaps,
  [RFC 9352 §4.3](https://www.rfc-editor.org/rfc/rfc9352#section-4.3)) e os
  Segments Left que ele aceita (Maximum Segments Left,
  [RFC 9352 §4.1](https://www.rfc-editor.org/rfc/rfc9352#section-4.1)). Passar de
  um limite é indicado no painel. Um item que não anuncia SID, ou um SID
  REPLACE-CSID que não pode ficar antes da entrada seguinte, bloqueia **Construir
  caminho**.

A lista composta vai para o campo, e **Construir caminho** a percorre como
descrito abaixo.

![Compositor de listas de SIDs: três sequências CSID a partir do r2](../static/ui/sr-composer.png)

### Listas de SIDs comprimidas (NEXT-CSID e REPLACE-CSID) { #compressed-sid-lists }

Dois flavors da [RFC 9800](https://www.rfc-editor.org/rfc/rfc9800) empacotam vários
SIDs de um bloco de locator em menos endereços de 128 bits.

**NEXT-CSID** ([RFC 9800 §4.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.1),
uSID: `uN`, `uA`): vários SIDs que compartilham um bloco de locator cabem num
endereço: cada SID ocupa só os seus bits de nó e de função após o bloco. Uma
lista estrita de 8 SIDs em 7 saltos cabe em 4 endereços:

| | Endereços | SRH |
| --- | --- | --- |
| Sem compressão | 8 | 136 B |
| Comprimida | 4 | 72 B |

Os tamanhos supõem um SRH completo sem TLVs: 8 B de cabeçalho fixo e 16 B por
endereço ([RFC 8754 §2](https://www.rfc-editor.org/rfc/rfc8754#section-2)); um
único endereço dispensa o SRH
([RFC 8754 §4.1](https://www.rfc-editor.org/rfc/rfc8754#section-4.1)). Um SID de
outro bloco, com bits de argumento ou sem comportamento NEXT-CSID mantém o seu
próprio endereço.

**REPLACE-CSID** (3.2.2 ou posterior,
[RFC 9800 §4.2](https://www.rfc-editor.org/rfc/rfc9800#section-4.2)): o primeiro
endereço é um SID completo do primeiro CSID, cujo argumento leva o índice do CSID
atual. Os endereços seguintes são contêineres divididos em posições do tamanho do
CSID: o segundo CSID da sequência fica na última posição do primeiro contêiner, o
terceiro antes dele, e assim por diante. Todos os SIDs de uma sequência, menos o
último, têm o flavor REPLACE-CSID, e todos compartilham um bloco de locator e um
esquema de compressão
([RFC 9800 §6.4](https://www.rfc-editor.org/rfc/rfc9800#section-6.4)). O
Topolograph também empacota, compõe e percorre sequências REPLACE-CSID.

Na API cada `sid_list` tem `compressed`: o formato usado
(`compression`), os formatos em que este caminho pode ser escrito
(`offered_formats`) e, para cada lista, um item por endereço com os SIDs que ele
leva. Uma lista é `null` quando o formato não consegue expressá-la:

```json
"compressed": {
  "compression": "next",
  "offered_formats": ["none", "next"],
  "minimal": [
    {"sid": "fc00:0:6::", "sids": [{"sid": "fc00:0:6::", "...": "..."}]}
  ],
  "strict": [
    {"sid": "fc00:0:1:1:3:4:6:0",
     "sids": [{"sid": "fc00:0:1:1::"}, {"sid": "fc00:0:3:4::"}, {"sid": "fc00:0:6::"}]}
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

Um SID REPLACE-CSID toma o próximo CSID do contêiner seguinte
([RFC 9800 §4.2.1](https://www.rfc-editor.org/rfc/rfc9800#section-4.2.1)).
Um CSID de 0 dentro de um contêiner encerra ali a sequência de CSIDs. Um
contêiner novo é lido sem essa verificação (linha R20 da mesma seção), de modo
que uma primeira posição vazia dá um endereço de destino que nenhum roteador
possui, e o percurso para com `unknown_sid` (3.2.2 ou posterior).


Uma lista que para antes mostra onde e porquê:

| Motivo | Quando |
| --- | --- |
| `unknown_sid` | Nenhum roteador anuncia o SID seguinte |
| `unreachable` | O roteador do SID seguinte não é alcançável de onde está o pacote |
| `not_an_address` | Uma entrada não é um endereço IPv6 |
| `ends_before_to` | A lista termina noutro roteador que não **Para** |

![Uma lista de SIDs que para em r3 num SID que nenhum roteador anuncia](../static/ui/sr-sid-list-stop.png)

```bash
curl -X POST -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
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

## SRv6 nos cartões { #srv6-cards }

Requer Topolograph 3.2.2 ou posterior.

- **Cartão de roteador**: cada linha **SRv6** (uma por nível IS-IS) abre os
  locators com o seu algoritmo e depois a lista **End SID**.
- **Cartão de link**: a linha **SRv6 End.X SID** tem um grupo por sentido
  (`router1 → router3`) sobre todos os links paralelos, cada um com os seus SIDs
  End.X.
- Cada SID tem um botão de cópia e mostra o seu comportamento, **Flavors**,
  **Compression** (NEXT-CSID ou REPLACE-CSID) e **SID structure**: o tamanho em
  bits do bloco, do nó, da função e do argumento
  ([RFC 9352 §9](https://www.rfc-editor.org/rfc/rfc9352#section-9)). Um SID End.X
  acrescenta o que só um link tem: o nível quando o sentido tem vários, o endereço
  da interface quando há links paralelos, o vizinho da LAN e uma topologia
  diferente de 0.
- Uma lista maior do que cabe no cartão termina com **↓ mais N**, que abre a
  tabela com o resto.

![Cartão do roteador: localizadores SRv6 e End SIDs](../static/ui/sr-router-card.png)

![Cartão do link: End.X SIDs das duas direções](../static/ui/sr-link-card.png)

## Eventos SR { #sr-events }

Requer Topolograph 3.2.2 ou posterior. Os eventos de Segment Routing informados
por um watcher IS-IS formam a categoria **SR**, ao lado de Adjacência, Métrica,
Redes e Roteadores. O seu seletor aparece só enquanto o período escolhido tem
esses eventos. As mudanças de SR-MPLS (capacidades SR, Prefix-SID, Adj-SID)
também estão nela; os de SRv6 têm os subfiltros **Locator Up**, **Locator Down**
e **End.X**.

O cartão de um evento SR lista a **Hora**, o **Roteador** e o **Locator** de um
evento de locator, ou o **Link** (`router1 → router3`) e o **End.X SID** de um
evento End.X, os valores anterior e novo (**Era**, **Agora**) de uma mudança e o
**Nível IS-IS**. Um locator que aparece é mostrado como bom, um que cai como
ruim e qualquer outra mudança como aviso.

## Grupo de destaque SRv6 { #srv6-highlight }

Requer Topolograph 3.2.2 ou posterior. **Destacar** tem a seção **SRv6
Compression**. Ela colore **Roteadores · End SID** pelos formatos dos seus SIDs
End e **Links direcionados · End.X SID** pelos formatos dos SIDs End.X de cada
sentido. Um grupo é oferecido quando há um roteador ou link nele:

| Grupo | Significado |
| --- | --- |
| **Ambos os formatos** | SIDs de NEXT-CSID e de REPLACE-CSID |
| **Somente NEXT-CSID** | Somente SIDs de NEXT-CSID |
| **Somente REPLACE-CSID** | Somente SIDs de REPLACE-CSID |
| **Sem compressão** | SIDs sem flavor CSID |

**Nenhum formato comum entre os lados** marca os links cujos dois sentidos não
podem ser escritos num mesmo formato. A legenda nomeia o grupo de cada roteador e
link, e a dica de um roteador lista os formatos e flavors dos seus SIDs End.

![Destaque: roteadores e links por compressão SRv6](../static/ui/sr-highlight.png)
