---
description: 自托管 Topolograph 的部署：使用 Docker Compose 安装、环境变量、默认凭据、组成栈的各项服务以及托管版本选项。
---

# 部署与配置

本页汇总了自托管 Topolograph 的各项部署配置。想要循序渐进的初次运行指南，
请参见[使用 Docker 快速开始](../getting-started/quickstart-docker.md)。

## 安装

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
# 或者：sudo ./install.sh
```

!!! info "不含第三方统计"
    Docker 镜像不会加载 topolograph.com 使用的 Google Analytics 和 Yandex Metrika 计数器。

打开 `http://localhost:8080/`。

## 环境变量

配置存放在 `docker-compose.yml` 旁边的 `.env` 中。

| 变量 | 用途 |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Web UI 端口（默认 `8080`）。 |
| `MCP_PORT` | [MCP server](../automation/mcp-server.md) 端口（默认 `8000`）。 |
| `DNS` | 用于将路由器 ID 解析为设备名称的 DNS 服务器 IP。 |
| `DNS_LOOKUP_DEADLINE_SEC` | 上传时等待 DNS 名称的最长秒数（默认 `5`）。未及时解析的节点仍以 IP 作为标签。 |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`、`TOPOLOGRAPH_WEB_API_PASSWORD` | 服务器的管理员账户：用于登录和[激活](../getting-started/activation.md)。 |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | 允许使用登录名和密码调用 API 的源 IP 范围。带令牌的请求不按此列表检查。 |

脚本使用令牌登录：在**设置 → API 令牌**中创建。

更改任何值之后，使用 `docker-compose up -d` 重新应用。

### Watchers

[Watcher](../monitoring/index.md) 4.x 不需要 `.env`：它的连接设置在**监控**页面上
填写，页面会给出启动它的命令。

## 创建默认凭据

Docker 版本中的默认凭据通过环境变量设置；步骤见
[issue 26](https://github.com/Vadims06/topolograph/issues/26)。

运行一次，即可根据您的 `.env` 创建 API 用户并加载允许的网络：

```python
import requests
print(requests.post('http://localhost:8080/create-default-credentials').json())
# {'errors': '', 'status': 'ok'}
```

验证：在 `http://localhost:8080/` 登录，然后检查**设置 → 允许的 IP**。

## 激活

带事件的 Watcher 以及 TE 隧道的修改需要激活码：
[激活自托管服务器](../getting-started/activation.md)。安装密钥和激活码存放在
Docker 卷 `activation` 中；升级时请保留它。

## 告警 { #alerts }

Watcher 事件的告警由 `alert-sender` 服务发送。`install.sh` 会设置好它。如果您是
手动编写的 `.env`，请按 `env.example` 中注释的说明填写 `ALERT_SECRET_KEYS`，添加
`COMPOSE_PROFILES=alerts`，然后运行 `docker compose up -d`。通过电子邮件告警还
需要您邮件服务器的 `MAIL_SMTP_*` 设置。

## 从 Topolograph 2.x 升级 { #upgrading-from-2x }

1. 导出数据库备份。升级后 2.x 版本无法读取数据；该备份是回退的途径。
2. 获取新的 `docker-compose.yml`，将 `env.example` 中的新设置复制到您的 `.env`，
   然后运行 `docker compose pull` 和 `docker compose up -d`。
3. `graph-conversion` 服务会一次性将已存储的数据转换为新格式，Web 服务会等待它
   完成。如果 Web 服务没有启动，`docker logs graph-conversion` 会显示以 `STOP`
   开头的一行，说明原因和处理方法。
4. 将 Watcher 3.x 替换为 4.x：在**监控**页面逐一添加，并运行页面显示的命令。
   Watcher 3.x 只能配合 Topolograph 2.x 使用。

## 技术栈包含哪些内容

`topolograph-docker` 的 compose 运行以下内容：

- **Topolograph** Web 应用 + 数据库
- **MCP server**（`MCP_PORT` 上的 `/mcp`）

## 托管替代方案

可以在 [topolograph.com](https://topolograph.com) 上使用托管实例。当您的
LSDB 数据必须留在您自己的环境内时，请选择自托管。

---

**相关内容：** [快速开始](../getting-started/quickstart-docker.md) ·
[实时监控](../monitoring/index.md)
