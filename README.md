# 💰 Actual Budget — Self-hosted Setup

> [Actual Budget](https://actualbudget.org) est un outil de gestion budgétaire open-source basé sur la méthode **envelope budgeting** ("give every dollar a job").

---

## 🏗️ Stack

- **[Docker](https://www.docker.com/)** — containerisation de l'application
- **[Actual Budget](https://github.com/actualbudget/actual)** — image officielle `actualbudget/actual-server`

---

## 🚀 Lancement en local

### Prérequis

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installé et lancé

### Démarrer l'application

```bash
docker compose up -d
```

L'application est accessible sur **http://localhost:5006**

### Arrêter l'application

```bash
docker compose down
```

---

## 🔄 Mettre à jour Actual Budget

Les mises à jour ne sont **pas automatiques**. Il faut explicitement re-télécharger la nouvelle image Docker.

```bash
# 1. Télécharge la dernière version depuis Docker Hub
docker compose pull

# 2. Recrée le container avec la nouvelle image
docker compose up -d
```

> ✅ **Tes données sont préservées** lors des mises à jour.  
> Elles vivent dans le dossier `./actual-data/` sur ta machine, pas dans le container.

---

## 💾 Données & persistance

```
actual-budget/
├── docker-compose.yml   # config Docker (versionné sur Git)
├── actual-data/         # ⚠️ données personnelles (ignoré par Git)
│   └── ...
└── .gitignore
```

Le dossier `actual-data/` contient toutes tes données financières (budget, transactions, etc.).  
Il est **exclu du repo Git** via `.gitignore` — ne jamais le commiter.

---

## 🔔 Suivre les nouvelles versions

### Option A — Notifications GitHub (recommandé)

1. Aller sur https://github.com/actualbudget/actual
2. Cliquer sur **Watch** → **Custom** → cocher **Releases**
3. Tu reçois un email à chaque nouvelle version

### Option B — Flux RSS

```
https://github.com/actualbudget/actual/releases.atom
```

---

## 🌍 Migration vers un VPS

Quand tu seras prêt à passer en production sur un serveur :

```bash
# 1. Cloner ce repo sur le VPS
git clone git@github.com:Neoko-First/Actual-Budget.git

# 2. Copier tes données locales vers le VPS
scp -r ./actual-data user@ton-vps:/chemin/actual-budget/

# 3. Lancer l'application sur le VPS
docker compose up -d
```

> 💡 **VPS recommandé** : [Hetzner](https://www.hetzner.com/) — à partir de ~3€/mois, excellent rapport qualité/prix en Europe.  
> Specs minimales : 1 vCPU / 512 MB RAM

---

## 🛠️ Commandes utiles

| Commande | Description |
|---|---|
| `docker compose up -d` | Démarrer en arrière-plan |
| `docker compose down` | Arrêter |
| `docker compose pull` | Télécharger la dernière image |
| `docker compose logs -f` | Voir les logs en live |
| `docker compose ps` | Vérifier l'état du container |

---

## 📚 Ressources

- [Documentation officielle](https://actualbudget.org/docs/)
- [Getting started](https://actualbudget.org/docs/getting-started/)
- [GitHub — Actual Budget](https://github.com/actualbudget/actual)
- [Releases](https://github.com/actualbudget/actual/releases)