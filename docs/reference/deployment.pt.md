---
description: "Implantação do Topolograph self-hosted: instalação com Docker Compose, variáveis de ambiente, credenciais padrão, serviços da stack e a opção hospedada."
---

# Implantação e configuração

Esta página reúne os parâmetros de implantação de um Topolograph
self-hosted. Para uma primeira execução passo a passo, veja o
[Início Rápido com Docker](../getting-started/quickstart-docker.md).

## Instalar

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
# ou: sudo ./install.sh
```

!!! info "Sem análise de terceiros"
    A imagem Docker não carrega os contadores do Google Analytics e do Yandex Metrika que o topolograph.com usa.

Abra `http://localhost:8080/`.

## Variáveis de ambiente

A configuração fica em `.env`, ao lado de `docker-compose.yml`.

| Variável | Finalidade |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Porta da interface web (padrão `8080`). |
| `MCP_PORT` | Porta do [servidor MCP](../automation/mcp-server.md) (padrão `8000`). |
| `DNS` | IP do servidor DNS usado para resolver router IDs em nomes de dispositivo. |
| `DNS_LOOKUP_DEADLINE_SEC` | Tempo máximo em segundos que um upload aguarda os nomes DNS (padrão `5`). Nós não resolvidos a tempo mantêm o IP como rótulo. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Conta de administrador do servidor: login e [ativação](../getting-started/activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Faixas de IP de origem autorizadas a chamar a API com login e senha. Requisições com token não são verificadas contra essa lista. |

Scripts se autenticam com um token: crie-o em **Configurações → Tokens de API**.

Depois de alterar qualquer valor, reaplique com `docker-compose up -d`.

### Watchers

Um [Watcher](../monitoring/index.md) 4.x não precisa de `.env`: os parâmetros de conexão
são informados na página **Monitoramento**, e a página fornece o comando que o inicia.

## Criar credenciais padrão

Na versão Docker, as credenciais padrão são definidas por variáveis de ambiente; o
procedimento está descrito na [issue 26](https://github.com/Vadims06/topolograph/issues/26).

Execute uma vez para criar o usuário de API a partir do seu `.env` e
carregar as redes permitidas:

```python
import requests
print(requests.post('http://localhost:8080/create-default-credentials').json())
# {'errors': '', 'status': 'ok'}
```

Verifique: entre em `http://localhost:8080/` e confira
**Configurações → IPs permitidos**.

## Ativação

Watchers com eventos e mudanças em túneis TE exigem um código de ativação:
[Ativando um servidor self-hosted](../getting-started/activation.md). A chave da
instalação e o código ficam no volume Docker `activation`; preserve-o nas
atualizações.

## Alertas { #alerts }

Os alertas sobre eventos de Watcher são entregues pelo serviço `alert-sender`. O
`install.sh` o configura. Se o `.env` foi escrito à mão, preencha `ALERT_SECRET_KEYS`
como mostra o comentário em `env.example`, acrescente `COMPOSE_PROFILES=alerts` e
execute `docker compose up -d`. Alertas por e-mail também precisam das configurações
`MAIL_SMTP_*` do seu servidor de e-mail.

## Atualizando a partir do Topolograph 2.x { #upgrading-from-2x }

1. Faça um dump do banco de dados. A versão 2.x não consegue ler os dados depois da
   atualização; o dump é o caminho de volta.
2. Pegue o novo `docker-compose.yml`, copie as novas configurações de `env.example`
   para o seu `.env` e execute `docker compose pull` e `docker compose up -d`.
3. O serviço `graph-conversion` converte os dados armazenados para o novo formato uma
   vez, e os serviços web aguardam por ele. Se eles não iniciarem,
   `docker logs graph-conversion` mostra uma linha que começa com `STOP`, com o motivo
   e o que fazer.
4. Substitua os Watchers 3.x pelos 4.x: adicione cada um na página **Monitoramento** e
   execute o comando que ela mostra. Watchers 3.x funcionam apenas com o
   Topolograph 2.x.

## O que está na stack

O compose do `topolograph-docker` roda:

- **Topolograph**: aplicação web + banco de dados
- **Servidor MCP** (`/mcp` na `MCP_PORT`)

## Alternativa hospedada

Uma instância hospedada está disponível em [topolograph.com](https://topolograph.com).
Escolha a auto-hospedagem quando seus dados de LSDB precisarem permanecer
dentro do seu ambiente.

---

**Relacionado:** [Início Rápido](../getting-started/quickstart-docker.md) ·
[Monitoramento em tempo real](../monitoring/index.md)
