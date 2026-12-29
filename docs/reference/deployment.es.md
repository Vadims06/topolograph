---
description: "Despliegue de Topolograph autoalojado: instalación con Docker Compose, variables de entorno, credenciales por defecto, servicios de la pila y la opción alojada."
---

# Implementación y configuración

Esta página reúne los parámetros de implementación de un Topolograph
autoalojado. Para una primera ejecución paso a paso, consulte el
[Inicio Rápido con Docker](../getting-started/quickstart-docker.md).

## Instalación

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
# o: sudo ./install.sh
```

!!! info "Sin analítica de terceros"
    La imagen Docker no carga los contadores de Google Analytics y Yandex Metrika que usa topolograph.com.

Abra `http://localhost:8080/`.

## Variables de entorno

La configuración vive en `.env`, junto a `docker-compose.yml`.

| Variable | Propósito |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Puerto de la interfaz web (por defecto `8080`). |
| `MCP_PORT` | Puerto del [servidor MCP](../automation/mcp-server.md) (por defecto `8000`). |
| `DNS` | IP del servidor DNS usado para resolver router IDs a nombres de dispositivo. |
| `DNS_LOOKUP_DEADLINE_SEC` | Segundos máximos que una carga espera los nombres DNS (por defecto `5`). Los nodos no resueltos a tiempo conservan su IP como etiqueta. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Cuenta de administrador del servidor: inicio de sesión y [activación](../getting-started/activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Rangos de IP de origen autorizados a llamar a la API con usuario y contraseña. Las solicitudes con token no se comprueban contra ellos. |

Los scripts inician sesión con un token: créelo en **Ajustes → Tokens de API**.

Después de cambiar cualquier valor, vuelva a aplicar con `docker-compose up -d`.

### Watchers

Un [Watcher](../monitoring/index.md) 4.x no necesita `.env`: sus parámetros de
conexión se introducen en la página **Monitoreo**, y la página da el comando que lo
arranca.

## Crear credenciales por defecto

En la versión Docker las credenciales por defecto se definen mediante variables de entorno; el procedimiento está descrito en la [issue 26](https://github.com/Vadims06/topolograph/issues/26).

Ejecute una vez para crear el usuario de API a partir de su `.env` y cargar
las redes permitidas:

```python
import requests
print(requests.post('http://localhost:8080/create-default-credentials').json())
# {'errors': '', 'status': 'ok'}
```

Verifique: inicie sesión en `http://localhost:8080/` y revise
**Ajustes → IP permitidas**.

## Activación

Los Watchers con eventos y los cambios de túneles TE necesitan un código de
activación: [Activación de un servidor autoalojado](../getting-started/activation.md).
La clave de la instalación y el código están en el volumen de Docker `activation`;
consérvelo al actualizar.

## Alertas { #alerts }

Las alertas sobre eventos de Watchers las entrega el servicio `alert-sender`.
`install.sh` lo configura. Si escribió `.env` a mano, rellene `ALERT_SECRET_KEYS`
como indica el comentario de `env.example`, añada `COMPOSE_PROFILES=alerts` y ejecute
`docker compose up -d`. Las alertas por correo necesitan además los parámetros
`MAIL_SMTP_*` de su servidor de correo.

## Actualizar desde Topolograph 2.x { #upgrading-from-2x }

1. Haga un volcado de la base de datos. La versión 2.x no puede leer los datos después
   de la actualización; el volcado es el camino de vuelta.
2. Tome el nuevo `docker-compose.yml`, copie los ajustes nuevos de `env.example` en su
   `.env` y ejecute `docker compose pull` y `docker compose up -d`.
3. El servicio `graph-conversion` convierte una vez los datos almacenados al formato
   nuevo, y los servicios web lo esperan. Si no arrancan, `docker logs graph-conversion`
   muestra una línea que empieza por `STOP`, con el motivo y qué hacer.
4. Sustituya los Watchers 3.x por 4.x: añada cada uno en la página **Monitoreo** y
   ejecute el comando que muestra. Los Watchers 3.x funcionan solo con Topolograph 2.x.

## Qué incluye la pila

El compose de `topolograph-docker` ejecuta:

- **Topolograph**: aplicación web + base de datos
- **Servidor MCP** (`/mcp` en `MCP_PORT`)

## Alternativa alojada

Hay una instancia alojada disponible en [topolograph.com](https://topolograph.com).
Elija el autoalojamiento cuando sus datos de LSDB deban permanecer dentro
de su entorno.

---

**Relacionado:** [Inicio Rápido](../getting-started/quickstart-docker.md) ·
[Monitoreo en tiempo real](../monitoring/index.md)
