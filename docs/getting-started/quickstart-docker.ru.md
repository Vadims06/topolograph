---
description: "Запуск self-hosted Topolograph через Docker Compose: клонирование topolograph-docker, старт веб-приложения и базы данных, вход, создание API-токена и подключение MCP-сервера."
---

# Быстрый старт с Docker

Самый быстрый способ запустить Topolograph - использовать self-hosted образ
Docker. В нём собраны веб-приложение, база данных и MCP-сервер.

!!! tip "Предварительные требования"
    Нужны **Docker** и **Docker Compose**. В Windows/macOS Docker Desktop
    включает и то, и другое.

## 1. Клонирование и запуск

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
```

Можно использовать скрипт `install.sh`:

```bash
sudo ./install.sh
```

…или запустить его прямо из GitHub:

```bash
curl -O https://raw.githubusercontent.com/Vadims06/topolograph-docker/master/install.sh
chmod +x install.sh
sudo ./install.sh
```

Запуск занимает минуту-другую, после этого открывается адрес:

```
http://localhost:8080/
```

## 2. Настройка через `.env`

Конфигурация хранится в файле `.env` рядом с `docker-compose.yml`. Самые
полезные переменные:

| Переменная | Назначение |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Порт веб-интерфейса (по умолчанию `8080`). После перезапуска адрес - `http://localhost:<port>/`. |
| `DNS` | IP DNS-сервера, используемого для преобразования router ID в имена устройств на графе. |
| `DNS_LOOKUP_DEADLINE_SEC` | Максимальное время в секундах, которое загрузка ждёт ответа DNS (по умолчанию `5`). Узлы, не разрешённые вовремя, остаются подписаны IP-адресом. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Учётная запись администратора сервера: вход и [активация](activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Диапазоны исходных IP-адресов, из которых разрешены запросы к API с логином и паролем. Запросы с токеном по этому списку не проверяются. |
| `MCP_PORT` | Порт для встроенного [MCP-сервера](../automation/mcp-server.md) (по умолчанию `8000`). |

Скрипты выполняют вход по токену: он создаётся в разделе
**Настройки → API-токены**.

После изменения порта или другого значения оно применяется заново:

```bash
docker-compose up -d
```

## 3. Создание учётных данных по умолчанию

Чтобы создать пользователя API из значений вашего `.env` и загрузить
разрешённые сети в список доступа, один раз отправляется этот запрос:

```python
import requests
res = requests.post('http://localhost:8080/create-default-credentials')
print(res.json())
# {'errors': '', 'status': 'ok'}
```

Проверка результата:

1. Открыть `http://localhost:8080/` в браузере.
2. Нажать **Вход** и войти с помощью
   `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` / `TOPOLOGRAPH_WEB_API_PASSWORD`.
   Эта учётная запись - администратор сервера.
3. В разделе **Настройки → Разрешённые IP** должны отображаться диапазоны из `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS`.

## Что входит в комплект

`docker-compose.yml` в `topolograph-docker` запускает не только
веб-приложение:

- **Topolograph** - веб-приложение + база данных.
- **MCP-сервер** по адресу `http://localhost:8000/mcp` для
  [доступа LLM/агентов](../automation/mcp-server.md).

[Watcher-ы](../monitoring/index.md) работают на своих Linux-хостах и добавляются на
странице **Мониторинг** после [активации](activation.md) сервера.

!!! note "Облачный вариант"
    Если разворачивать самостоятельно не нужно, есть облачный экземпляр на
    [topolograph.com](https://topolograph.com). Версия для Docker идеальна,
    когда ваши LSDB не должны покидать вашу инфраструктуру.

---

**Далее:** [Первая топология →](first-topology.md)
