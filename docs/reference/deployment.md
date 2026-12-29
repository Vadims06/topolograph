---
description: "Deployment of a self-hosted Topolograph: install with Docker Compose, environment variables, default credentials, stack services and the hosted option."
---

# Deployment & Configuration

This page collects the deployment knobs for a self-hosted Topolograph. For a
step-by-step first run, see
[Quick Start with Docker](../getting-started/quickstart-docker.md).

## Install

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
# or: sudo ./install.sh
```

!!! info "No third-party analytics"
    The Docker image does not load the Google Analytics and Yandex Metrika counters that topolograph.com uses.

Open `http://localhost:8080/`.

## Environment variables

Configuration lives in `.env` next to `docker-compose.yml`.

| Variable | Purpose |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Web UI port (default `8080`). |
| `MCP_PORT` | [MCP server](../automation/mcp-server.md) port (default `8000`). |
| `DNS` | DNS server IP used to resolve router IDs into device names. |
| `DNS_LOOKUP_DEADLINE_SEC` | Max seconds an upload waits for DNS names (default `5`). Nodes not resolved in time keep their IP as a label. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Administrator account of the server: sign-in and [activation](../getting-started/activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Source IP ranges allowed to call the API with login and password. Requests with a token are not checked against it. |

Scripts sign in with a token: create one under **Settings → API tokens**.

After changing any value, re-apply with `docker-compose up -d`.

### Watchers

A [Watcher](../monitoring/index.md) 4.x needs no `.env`: its connection settings are entered
on the **Monitoring** page, and the page gives the command that starts it.

## Create default credentials

Default credentials are set through environment variables in the Docker version; the procedure is described in [issue 26](https://github.com/Vadims06/topolograph/issues/26).

Run once to create the API user from your `.env` and load the allowed networks:

```python
import requests
print(requests.post('http://localhost:8080/create-default-credentials').json())
# {'errors': '', 'status': 'ok'}
```

Verify: sign in at `http://localhost:8080/`, then check **Settings → Allowed IPs**.

## Activation

Watchers with events and changes of TE tunnels need an activation code:
[Activating a Self-Hosted Server](../getting-started/activation.md). The installation key
and the code lie in the Docker volume `activation`; keep it across upgrades.

## Alerts { #alerts }

Alerts on Watcher events are delivered by the `alert-sender` service. `install.sh` sets
it up. If you wrote `.env` by hand, fill `ALERT_SECRET_KEYS` as the comment in
`env.example` shows, add `COMPOSE_PROFILES=alerts` and run `docker compose up -d`. Alerts
by email also need the `MAIL_SMTP_*` settings of your mail server.

## Upgrading from Topolograph 2.x { #upgrading-from-2x }

1. Dump the database. Version 2.x cannot read the data after the upgrade; the dump is
   the way back.
2. Take the new `docker-compose.yml`, copy the new settings of `env.example` into your
   `.env`, then run `docker compose pull` and `docker compose up -d`.
3. The `graph-conversion` service brings the stored data to the new format once, and the
   web services wait for it. If they do not start, `docker logs graph-conversion` shows
   a line that begins with `STOP`, with the reason and what to do.
4. Replace Watchers 3.x with 4.x: add each one on the **Monitoring** page and run the
   command it shows. Watchers 3.x work with Topolograph 2.x only.

## What's in the stack

The `topolograph-docker` compose runs:

- **Topolograph** web app + database
- **MCP server** (`/mcp` on `MCP_PORT`)

## Hosted alternative

A hosted instance is available at [topolograph.com](https://topolograph.com). Pick
self-hosting when your LSDB data must stay inside your environment.

---

**Related:** [Quick Start](../getting-started/quickstart-docker.md) ·
[Real-time monitoring](../monitoring/index.md)
