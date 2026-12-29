---
description: "Envio da LSDB OSPF ou IS-IS como arquivo de texto: por que um roteador basta, quais comandos de banco executar e como um ABR expõe várias áreas."
---

# Envio de arquivo de texto

A forma mais simples de trazer uma topologia para o Topolograph: copie o
banco de dados de estado de enlace de **um** roteador para um arquivo de texto e envie-o.
Sem agentes, sem túneis, nada que toque a rede em produção.

![Upload an LSDB text file and build short paths](../static/ui/upload-lsdb.png)

## Por que um roteador é suficiente

OSPF e IS-IS são protocolos de estado de enlace: todo roteador dentro de uma
área/nível mantém uma cópia **idêntica** do banco de dados da área. O
Topolograph reconstrói toda a topologia a partir dessa única cópia — então
você só precisa coletá-la uma vez, de um único dispositivo.

Para ver a rede em várias áreas, colete a saída de um **ABR** (Area Border
Router): ele contém a LSDB de todas as áreas às quais se conecta.

## 1. Colete o banco de dados

Execute os comandos de banco de dados de LSA/LSP para a sua plataforma e
salve a saída em um arquivo de texto simples. Os comandos de cada fornecedor, para
OSPFv2, OSPFv3 e IS-IS, estão em
[Fornecedores suportados](../reference/supported-vendors.md).

Você pode colocar as seções LSA 1 / 2 / 5 (OSPF) em um único arquivo — o
Topolograph as analisa em conjunto.

!!! tip "Opcional: enlaces mais ricos com dados de TE"
    Para o OSPF do FRRouting, anexe `show ip ospf database opaque-area` ao
    mesmo arquivo para incluir largura de banda do enlace, métrica de TE e
    administrative group. O grafo ainda é construído sem isso. Veja
    [Traffic Engineering](../analysis/traffic-engineering.md).

## 2. Envie o arquivo

1. Abra o Topolograph (`http://localhost:8080/` para uma
   [instalação local](../getting-started/quickstart-docker.md)).
2. Abra **Grafos**, pressione **+ Adicionar** e escolha **Saída de LSDB**.
3. Selecione o **fornecedor** e o **protocolo** correspondentes (OSPF / IS-IS).
4. Solte o arquivo de texto no formulário.
5. Opcionalmente, adicione uma **Descrição** (por exemplo, `dc1-core, before R5 replacement`)
   para encontrar o snapshot depois.
6. Pressione **Carregar**. O Topolograph analisa o banco de dados e renderiza o grafo.

![Uploading an LSDB text file and building short paths](../static/ui/upload-lsdb.png)

O resultado é um **snapshot** — uma imagem congelada da rede no momento da
captura. Toda análise é executada sobre o snapshot, então nada do que você
tentar afeta a produção.

## 3. Compare estados ao longo do tempo

Envie outra captura mais tarde e o Topolograph pode **comparar** os dois
snapshots, destacando exatamente o que mudou — nós e enlaces
adicionados/removidos, mudanças de custo e redes que aparecem/desaparecem.
Veja [Comparando estados da rede](../analysis/comparing-states.md).

## Enviando via API em vez disso

O mesmo texto de LSDB pode ser enviado com uma requisição `POST`. O
[SDK em Python](../automation/python-sdk.md) encapsula isso — e pode até
coletar a LSDB dos seus dispositivos via SSH e enviá-la em uma única etapa:

```bash
topo ingest inventory.yaml --upload --url http://localhost:8080
```

```python
graph = topo.uploader.upload_raw(
    lsdb_text=raw_text,
    vendor="FRR",
    protocol="isis",
)
```

---

**Quer atualizações ao vivo em vez de snapshots?** Transmita a topologia com
uma sessão do Watcher via [GRE](gre.md) ou [BGP-LS](bgp-ls.md).
