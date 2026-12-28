---
description: "Lancer Topolograph auto-hébergé avec Docker Compose : cloner topolograph-docker, démarrer l'application, se connecter, créer un jeton d'API et brancher MCP."
---

# Démarrage rapide avec Docker

La façon la plus rapide d'exécuter Topolograph est l'image Docker
auto-hébergée. Elle regroupe l'application web, sa base de données et
le serveur MCP.

!!! tip "Prérequis"
    Installez **Docker** et **Docker Compose**. Sous Windows/macOS, Docker
    Desktop inclut les deux.

## 1. Cloner et démarrer

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
```

Utilisez plutôt le script `install.sh` :

```bash
sudo ./install.sh
```

…ou exécutez-le directement depuis GitHub :

```bash
curl -O https://raw.githubusercontent.com/Vadims06/topolograph-docker/master/install.sh
chmod +x install.sh
sudo ./install.sh
```

Laissez-lui une minute ou deux pour démarrer, puis ouvrez :

```
http://localhost:8080/
```

## 2. Configurer avec `.env`

La configuration se trouve dans un fichier `.env` à côté de
`docker-compose.yml`. Les variables les plus utiles :

| Variable | Rôle |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Port de l'interface web (`8080` par défaut). Ouvrez `http://localhost:<port>/` après redémarrage. |
| `DNS` | IP d'un serveur DNS, utilisée pour résoudre les identifiants de routeur en noms d'équipements sur le graphe. |
| `DNS_LOOKUP_DEADLINE_SEC` | Durée maximale en secondes pendant laquelle un import attend les noms DNS (`5` par défaut). Les nœuds non résolus à temps gardent leur IP comme étiquette. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Compte administrateur du serveur : connexion et [activation](activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Plages d'IP source autorisées à appeler l'API avec identifiant et mot de passe. Les requêtes avec jeton ne sont pas vérifiées par rapport à cette liste. |
| `MCP_PORT` | Port du [serveur MCP](../automation/mcp-server.md) intégré (`8000` par défaut). |

Les scripts se connectent avec un jeton : créez-le sous **Paramètres → Jetons d'API**.

Après avoir modifié un port ou une autre valeur, réappliquez-la :

```bash
docker-compose up -d
```

## 3. Créer les identifiants par défaut

Pour créer l'utilisateur API à partir des valeurs de votre `.env` et charger
vos réseaux autorisés dans la liste blanche, envoyez cette requête une fois :

```python
import requests
res = requests.post('http://localhost:8080/create-default-credentials')
print(res.json())
# {'errors': '', 'status': 'ok'}
```

Vérifiez que cela a fonctionné :

1. Ouvrez `http://localhost:8080/` dans un navigateur.
2. Appuyez sur **Connexion** et connectez-vous avec
   `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` / `TOPOLOGRAPH_WEB_API_PASSWORD`.
   Ce compte est l'administrateur du serveur.
3. **Paramètres → IP autorisées** doit lister les plages de
   `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS`.

## Ce qui est inclus

Le `docker-compose.yml` de `topolograph-docker` exécute plus que la
simple application web :

- **Topolograph** application web + base de données.
- **Serveur MCP** sur `http://localhost:8000/mcp` pour
  [l'accès LLM/agent](../automation/mcp-server.md).

Les [Watchers](../monitoring/index.md) tournent sur leurs propres hôtes Linux et
sont ajoutés sur la page **Supervision** après
l'[activation](activation.md) du serveur.

!!! note "Option hébergée"
    Vous ne voulez pas vous auto-héberger ? Une instance hébergée est
    disponible sur [topolograph.com](https://topolograph.com). La version
    Docker est idéale lorsque vos LSDB ne doivent pas quitter votre
    environnement.

---

**Suivant :** [Construisez votre première topologie →](first-topology.md)
