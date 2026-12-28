---
description: "Déploiement de Topolograph auto-hébergé : installation avec Docker Compose, variables d'environnement, identifiants par défaut, services de la pile et offre hébergée."
---

# Déploiement et configuration

Cette page rassemble les réglages de déploiement d'un Topolograph
auto-hébergé. Pour une première exécution pas à pas, voir le
[Démarrage rapide avec Docker](../getting-started/quickstart-docker.md).

## Installation

```bash
git clone https://github.com/Vadims06/topolograph-docker.git
cd topolograph-docker
cp env.example .env
docker-compose pull
docker-compose up -d
# ou : sudo ./install.sh
```

!!! info "Pas d'analyse tierce"
    L'image Docker ne charge pas les compteurs Google Analytics et Yandex Metrika utilisés par topolograph.com.

Ouvrez `http://localhost:8080/`.

## Variables d'environnement

La configuration se trouve dans `.env`, à côté de `docker-compose.yml`.

| Variable | Rôle |
| --- | --- |
| `TOPOLOGRAPH_PORT` | Port de l'interface web (par défaut `8080`). |
| `MCP_PORT` | Port du [serveur MCP](../automation/mcp-server.md) (par défaut `8000`). |
| `DNS` | IP du serveur DNS utilisé pour résoudre les router ID en noms d'équipements. |
| `DNS_LOOKUP_DEADLINE_SEC` | Durée maximale en secondes pendant laquelle un import attend les noms DNS (`5` par défaut). Les nœuds non résolus à temps gardent leur IP comme étiquette. |
| `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL`, `TOPOLOGRAPH_WEB_API_PASSWORD` | Compte administrateur du serveur : connexion et [activation](../getting-started/activation.md). |
| `TOPOLOGRAPH_WEB_API_AUTHORISED_NETWORKS` | Plages d'IP source autorisées à appeler l'API avec identifiant et mot de passe. Les requêtes avec jeton ne sont pas vérifiées par rapport à cette liste. |

Les scripts se connectent avec un jeton : créez-le sous **Paramètres → Jetons d'API**.

Après toute modification, réappliquez avec `docker-compose up -d`.

### Watchers

Un [Watcher](../monitoring/index.md) 4.x n'a besoin d'aucun `.env` : ses
paramètres de connexion se saisissent sur la page **Supervision**, et la page
donne la commande qui le démarre.

## Créer les identifiants par défaut

Dans la version Docker, les identifiants par défaut sont définis par des variables d'environnement ; la procédure est décrite dans l'[issue 26](https://github.com/Vadims06/topolograph/issues/26).

Exécutez une fois pour créer l'utilisateur API à partir de votre `.env` et
charger les réseaux autorisés :

```python
import requests
print(requests.post('http://localhost:8080/create-default-credentials').json())
# {'errors': '', 'status': 'ok'}
```

Vérification : connectez-vous sur `http://localhost:8080/`, puis vérifiez
**Paramètres → IP autorisées**.

## Activation

Les Watchers avec événements et la modification des tunnels TE demandent un code
d'activation :
[Activer un serveur auto-hébergé](../getting-started/activation.md). La clé de
l'installation et le code se trouvent dans le volume Docker `activation` ;
conservez-le lors des mises à niveau.

## Alertes { #alerts }

Les alertes sur les événements des Watchers sont distribuées par le service
`alert-sender`. `install.sh` le met en place. Si vous avez écrit `.env` à la
main, remplissez `ALERT_SECRET_KEYS` comme le montre le commentaire dans
`env.example`, ajoutez `COMPOSE_PROFILES=alerts` et exécutez
`docker compose up -d`. Les alertes par e-mail demandent aussi les réglages
`MAIL_SMTP_*` de votre serveur de messagerie.

## Mettre à niveau depuis Topolograph 2.x { #upgrading-from-2x }

1. Sauvegardez la base de données (dump). La version 2.x ne peut pas lire les
   données après la mise à niveau ; le dump est le moyen de revenir en arrière.
2. Prenez le nouveau `docker-compose.yml`, copiez les nouveaux réglages de
   `env.example` dans votre `.env`, puis exécutez `docker compose pull` et
   `docker compose up -d`.
3. Le service `graph-conversion` convertit une seule fois les données
   enregistrées au nouveau format, et les services web l'attendent. S'ils ne
   démarrent pas, `docker logs graph-conversion` affiche une ligne qui commence
   par `STOP`, avec la raison et ce qu'il faut faire.
4. Remplacez les Watchers 3.x par des 4.x : ajoutez chacun sur la page
   **Supervision** et exécutez la commande affichée. Les Watchers 3.x
   fonctionnent uniquement avec Topolograph 2.x.

## Ce que contient la stack

Le compose `topolograph-docker` exécute :

- **Topolograph** : application web + base de données
- **Serveur MCP** (`/mcp` sur `MCP_PORT`)

## Alternative hébergée

Une instance hébergée est disponible sur [topolograph.com](https://topolograph.com).
Choisissez l'auto-hébergement lorsque vos données LSDB doivent rester dans
votre environnement.

---

**Voir aussi :** [Démarrage rapide](../getting-started/quickstart-docker.md) ·
[Surveillance en temps réel](../monitoring/index.md)
