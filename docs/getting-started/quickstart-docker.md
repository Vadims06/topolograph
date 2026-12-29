---
description: "Run a self-hosted Topolograph with Docker Compose: clone topolograph-docker, start the web app and database, sign in, create an API token and connect the MCP server."
---

# Quick Start with Docker

The fastest way to run Topolograph is the self-hosted Docker image. It bundles
the web app, its database and the MCP server.

!!! tip "Prerequisites"
    Install **Docker** and **Docker Compose**. On Windows/macOS, Docker Desktop
    includes both.

## 1. Clone and start

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
```

Or use the `install.sh` script:

```bash
sudo ./install.sh
```

…or run it straight from GitHub:

```bash
curl -O https://raw.githubusercontent.com/Vadims06/topolograph-docker/master/install.sh
chmod +x install.sh
sudo ./install.sh
```

Give it a minute or two to come up, then open:

```
http://localhost:8080/
```

## 2. Configure with `.env`

Configuration lives in a `.env` file next to `docker-compose.yml`. The most
useful variables:

| Variable | Purpose |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Web UI port (default `8080`). Open `http://localhost:<port>/` after restarting. |
| `DNS` | IP of a DNS server, used to resolve router IDs into device names on the graph. |
| `DNS_LOOKUP_DEADLINE_SEC` | Max seconds an upload waits for DNS names (default `5`). Nodes not resolved in time keep their IP as a label. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Administrator account of the server: sign-in and [activation](activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Source IP ranges allowed to call the API with login and password. Requests with a token are not checked against it. |
| `MCP_PORT` | Port for the bundled [MCP server](../automation/mcp-server.md) (default `8000`). |

Scripts sign in with a token: create one under **Settings → API tokens**.

After changing a port or other value, re-apply it:

```bash
docker-compose up -d
```

## 3. Create the default credentials

To create the API user from your `.env` values and load your allowed networks
into the allow-list, send this request once:

```python
import requests
res = requests.post('http://localhost:8080/create-default-credentials')
print(res.json())
# {'errors': '', 'status': 'ok'}
```

Verify it worked:

1. Open `http://localhost:8080/` in a browser.
2. Press **Login** and sign in with
   `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` / `TOPOLOGRAPH_WEB_API_PASSWORD`.
   This account is the administrator of the server.
3. **Settings → Allowed IPs** should list the ranges from
   `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS`.

## What's included

The `docker-compose.yml` in `topolograph-docker` runs more than just the web
app:

- **Topolograph** web application + database.
- **MCP server** at `http://localhost:8000/mcp` for
  [LLM/agent access](../automation/mcp-server.md).

[Watchers](../monitoring/index.md) run on their own Linux hosts and are added on the
**Monitoring** page after the server is [activated](activation.md).

!!! note "Hosted option"
    Don't want to self-host? A hosted instance is available at
    [topolograph.com](https://topolograph.com). The Docker version is ideal when
    your LSDBs shouldn't leave your environment.

---

**Next:** [Build your first topology →](first-topology.md)
