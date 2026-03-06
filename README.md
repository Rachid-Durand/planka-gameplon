# Planka - Kanban Gameplon DSI

Déploiement auto-hébergé de **Planka**, outil Kanban open-source, via Docker Compose.
Projet réalisé dans le cadre du Brief 3.1.1 - Formation AIS Simplon Lyon.

## Prérequis

- Ubuntu Server 24.04 LTS
- Docker et Docker Compose

## Installation

1. Cloner le dépôt :
```
git clone https://github.com/VOTRE_UTILISATEUR/planka-gameplon.git
cd planka-gameplon
```

2. Configurer les variables :
```
cp .env.example .env
nano .env
```

Générer la clé secrète : `openssl rand -hex 32`

3. Démarrer :
```
docker compose up -d
```

4. Accéder à Planka : http://localhost:3000

## Architecture

| Service | Image | Port | Rôle |
|---------|-------|------|------|
| planka-app | ghcr.io/plankanban/planka | 3000 | Application Kanban |
| planka-db | postgres:16-alpine | - | Base de données |

## Sécurité

- Secrets externalisés dans `.env` (exclu de Git)
- PostgreSQL non exposé sur le réseau hôte
- Healthcheck sur la base de données
