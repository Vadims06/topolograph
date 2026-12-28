---
description: "Развёртывание self-hosted Topolograph: установка через Docker Compose, переменные окружения, учётные данные по умолчанию, сервисы стека и облачный вариант."
---

# Развёртывание и настройка

Эта страница собирает параметры развёртывания своего сервера Topolograph.
Пошаговый первый запуск описан в разделе
[Быстрый старт с Docker](../getting-started/quickstart-docker.md).

## Установка

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
# or: sudo ./install.sh
```

!!! info "Без сторонней аналитики"
    Docker-образ не загружает счётчики Google Analytics и Yandex Metrika, которые использует topolograph.com.

Адрес интерфейса: `http://localhost:8080/`.

## Переменные окружения

Конфигурация хранится в `.env` рядом с `docker-compose.yml`.

| Переменная | Назначение |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Порт веб-интерфейса (по умолчанию `8080`). |
| `MCP_PORT` | Порт [MCP-сервера](../automation/mcp-server.md) (по умолчанию `8000`). |
| `DNS` | IP DNS-сервера, используемого для преобразования router ID в имена устройств. |
| `DNS_LOOKUP_DEADLINE_SEC` | Максимальное время в секундах, которое загрузка ждёт ответа DNS (по умолчанию `5`). Узлы, не разрешённые вовремя, остаются подписаны IP-адресом. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Учётная запись администратора сервера: вход и [активация](../getting-started/activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Диапазоны исходных IP-адресов, из которых разрешены запросы к API с логином и паролем. Запросы с токеном по этому списку не проверяются. |

Скрипты выполняют вход по токену: он создаётся в разделе
**Настройки → API-токены**.

После изменения любого значения оно применяется заново командой
`docker-compose up -d`.

### Watcher-ы

[Watcher](../monitoring/index.md) 4.x не нужен `.env`: параметры подключения
вводятся на странице **Мониторинг**, а страница выдаёт команду запуска.

## Создание учётных данных по умолчанию

Учётные данные по умолчанию в Docker-версии задаются переменными окружения;
порядок описан в
[issue 26](https://github.com/Vadims06/topolograph/issues/26).

Запрос выполняется один раз, чтобы создать пользователя API из `.env` и загрузить
разрешённые сети:

```python
import requests
print(requests.post('http://localhost:8080/create-default-credentials').json())
# {'errors': '', 'status': 'ok'}
```

Проверка: вход на `http://localhost:8080/`, затем раздел
**Настройки → Разрешённые IP**.

## Активация

Для watcher-ов с событиями и для изменения TE-туннелей нужен активационный код:
[Активация своего сервера](../getting-started/activation.md). Ключ установки и
активационный код лежат в томе Docker `activation`; его нужно сохранять при
обновлениях.

## Оповещения { #alerts }

Оповещения о событиях watcher-ов доставляет сервис `alert-sender`. Его настраивает
`install.sh`. Если `.env` написан вручную, нужно заполнить `ALERT_SECRET_KEYS`,
как показывает комментарий в `env.example`, добавить `COMPOSE_PROFILES=alerts` и
выполнить `docker compose up -d`. Для оповещений по почте также нужны настройки
`MAIL_SMTP_*` почтового сервера.

## Обновление с Topolograph 2.x { #upgrading-from-2x }

1. Сделать дамп базы данных. После обновления версия 2.x не может читать данные;
   дамп - это путь назад.
2. Взять новый `docker-compose.yml`, перенести новые настройки из `env.example` в
   свой `.env`, затем выполнить `docker compose pull` и `docker compose up -d`.
3. Сервис `graph-conversion` один раз переводит сохранённые данные в новый
   формат, и веб-сервисы ждут его. Если они не запускаются, команда
   `docker logs graph-conversion` показывает строку, начинающуюся с `STOP`, с
   причиной и необходимыми действиями.
4. Заменить watcher-ы 3.x на 4.x: каждый добавляется на странице **Мониторинг**,
   после чего выполняется показанная команда. Watcher-ы 3.x работают только с
   Topolograph 2.x.

## Что входит в стек

Compose-файл `topolograph-docker` запускает:

- **Topolograph** - веб-приложение + база данных
- **MCP-сервер** (`/mcp` на `MCP_PORT`)

## Облачная альтернатива

Облачный экземпляр доступен на [topolograph.com](https://topolograph.com).
Свой сервер подходит, когда данные LSDB должны оставаться внутри своей
инфраструктуры.

---

**Связанные страницы:** [Быстрый старт](../getting-started/quickstart-docker.md) ·
[Мониторинг в реальном времени](../monitoring/index.md)
