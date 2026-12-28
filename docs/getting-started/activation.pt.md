---
description: "Ative um Topolograph 3 self-hosted: copie a solicitação de ativação, obtenha um código de ativação no topolograph.com e cole-o, renove-o e preserve-o nas atualizações."
---

# Ativando um servidor self-hosted

Um Topolograph 3 self-hosted funciona logo após a instalação. Um código de
ativação libera as funções que precisam dele:

| Função | Sem código | Com código |
| --- | --- | --- |
| Envio de LSDB e YAML, grafo, caminhos, simulação de falhas, relatórios | ✅ | ✅ |
| Topologia BGP de um BMP Watcher no modo **Topology only** | ✅ | ✅ |
| Watchers OSPF, IS-IS e BMP com eventos, histórico de eventos | ❌ | ✅, até 3 watchers por instalação, sem contar BMP no modo **Topology only** |
| Adicionar ou alterar [túneis TE](../analysis/mpls-te-tunnels.md), também em um diagrama YAML | ❌, os túneis armazenados continuam legíveis | ✅ |
| Entrada pelo provedor da organização (OpenID Connect) | ❌ | ✅ |

O servidor não contata o topolograph.com para isso: duas strings são levadas entre
os dois sites por copiar e colar. Assim, um servidor sem acesso à Internet também
pode ser ativado.

## Obter e instalar um código

1. No seu servidor, entre como administrador, a conta de
   `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` no `.env`, e abra **Configurações** →
   **Ativação**. Outras contas não veem essa aba.
2. Copie a **Solicitação de ativação**. Ela é aceita por uma hora e apenas uma vez;
   recarregue a página para obter uma nova.
3. No [topolograph.com](https://topolograph.com), entre com um e-mail confirmado, abra
   **Configurações** → **Códigos de ativação**, cole a solicitação e pressione
   **Obter código de ativação**.
4. Copie o código, cole-o em **Código de ativação** no seu servidor e pressione
   **Ativar**.

A aba então mostra **Ativo até** com a data final e a lista de funções.
Agora [adicione um watcher](../monitoring/index.md) na página Monitoramento.

## Renovar

Repita os mesmos passos antes da data final. O novo código substitui o antigo, e os
watchers em execução passam a usá-lo sozinhos.

Quando um código termina, os watchers param e os túneis não podem mais ser
alterados. Grafos, eventos e túneis já armazenados permanecem no servidor e podem
ser visualizados. Os watchers continuam depois que um novo código é instalado; as
mudanças na rede durante a pausa não estão no histórico de eventos.

## Preserve a chave da instalação

Um código pertence a uma única instalação. A chave dela é criada na primeira
inicialização e fica, junto com o código, no volume Docker `activation`. O volume
sobrevive a `docker compose pull` e `docker compose up -d`. `docker compose down -v`
o apaga: o servidor passa a ter um novo **ID da instalação**, precisa de um novo
código, e seus watchers precisam ser adicionados de novo. Faça backup do volume
junto com o banco de dados e mantenha a cópia em local privado.

## Se o código for recusado

| Mensagem | O que fazer |
| --- | --- |
| O código de ativação está danificado ou foi emitido para outra versão | Copie novamente a string inteira |
| Este código de ativação foi emitido para outra instalação | Obtenha um código com a solicitação mostrada neste servidor |
| O relógio do servidor está atrasado em relação ao código de ativação | Ajuste a hora do servidor, por exemplo com NTP |
| A solicitação de ativação expirou | Recarregue a página de ativação e copie a nova solicitação |

---

**Próximo:** [Monitoramento em tempo real →](../monitoring/index.md)
