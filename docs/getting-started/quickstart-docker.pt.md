---
description: "Execute o Topolograph self-hosted com Docker Compose: clone o topolograph-docker, inicie a aplicação web e o banco de dados, entre, crie um token de API e conecte o servidor MCP."
---

# Início Rápido com Docker

A forma mais rápida de executar o Topolograph é a imagem Docker auto-hospedada.
Ela empacota o aplicativo web, seu banco de dados e o servidor
MCP.

!!! tip "Pré-requisitos"
    Instale o **Docker** e o **Docker Compose**. No Windows/macOS, o Docker
    Desktop inclui ambos.

## 1. Clone e inicie

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
```

Em vez disso, também é possível usar o
script `install.sh`:

```bash
sudo ./install.sh
```

…ou execute-o diretamente do GitHub:

```bash
curl -O https://raw.githubusercontent.com/Vadims06/topolograph-docker/master/install.sh
chmod +x install.sh
sudo ./install.sh
```

Dê um ou dois minutos para ele subir e depois abra:

```
http://localhost:8080/
```

## 2. Configure com `.env`

A configuração fica em um arquivo `.env` ao lado do `docker-compose.yml`. As
variáveis mais úteis:

| Variável | Finalidade |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Porta da interface web (padrão `8080`). Abra `http://localhost:<port>/` após reiniciar. |
| `DNS` | IP de um servidor DNS, usado para resolver router IDs em nomes de dispositivos no grafo. |
| `DNS_LOOKUP_DEADLINE_SEC` | Tempo máximo em segundos que um upload aguarda os nomes DNS (padrão `5`). Nós não resolvidos a tempo mantêm o IP como rótulo. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Conta de administrador do servidor: login e [ativação](activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Intervalos de IP de origem autorizados a chamar a API com login e senha. Requisições com token não são verificadas contra essa lista. |
| `MCP_PORT` | Porta do [servidor MCP](../automation/mcp-server.md) empacotado (padrão `8000`). |

Scripts se autenticam com um token: crie-o em **Configurações → Tokens de API**.

Depois de alterar uma porta ou outro valor, reaplique-o:

```bash
docker-compose up -d
```

## 3. Crie as credenciais padrão

Para criar o usuário da API a partir dos seus valores em `.env` e carregar
suas redes permitidas na lista de permissão, envie esta requisição uma vez:

```python
import requests
res = requests.post('http://localhost:8080/create-default-credentials')
print(res.json())
# {'errors': '', 'status': 'ok'}
```

Verifique se funcionou:

1. Abra `http://localhost:8080/` em um navegador.
2. Pressione **Entrar** e entre com
   `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` / `TOPOLOGRAPH_WEB_API_PASSWORD`.
   Essa conta é o administrador do servidor.
3. **Configurações → IPs permitidos** deve listar os intervalos de
   `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS`.

## O que está incluído

O `docker-compose.yml` em `topolograph-docker` executa mais do que
apenas o aplicativo web:

- **Topolograph** aplicativo web + banco de dados.
- **Servidor MCP** em `http://localhost:8000/mcp` para
  [acesso de LLM/agente](../automation/mcp-server.md).

Os [Watchers](../monitoring/index.md) rodam em hosts Linux próprios e são adicionados na
página **Monitoramento** depois que o servidor é [ativado](activation.md).

!!! note "Opção hospedada"
    Não quer auto-hospedar? Uma instância hospedada está disponível em
    [topolograph.com](https://topolograph.com). A versão Docker é ideal quando
    suas LSDBs não devem sair do seu ambiente.

---

**Próximo:** [Construa sua primeira topologia →](first-topology.md)
