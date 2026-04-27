<div align="center">

<img src="https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge" alt="version"/>
<img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="license"/>
<img src="https://img.shields.io/badge/Node.js-20-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="nodejs"/>
<img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="react"/>
<img src="https://img.shields.io/badge/PostgreSQL-15-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="postgresql"/>
<img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="docker"/>
<img src="https://img.shields.io/badge/PWA-offline--first-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="pwa"/>

# 🌍 NatoloCollect

**Plateforme open-source de collecte de données terrain**
Offline-first · CRDT Sync · Data Quality Pipeline · Multi-tenant

*Conçue pour les environnements à connectivité instable en Afrique et dans les zones rurales*

[📖 Documentation](#-vue-densemble) · [🚀 Démarrage rapide](#-démarrage-rapide) · [🏗 Architecture](#-architecture) · [📡 API Reference](#-api-reference) · [🗺 Roadmap](#-roadmap)

</div>

---

## 📋 Table des matières

- [Vue d'ensemble](#-vue-densemble)
- [Pourquoi NatoloCollect ?](#-pourquoi-natolocollect-)
- [Fonctionnalités clés](#-fonctionnalités-clés)
- [Démarrage rapide](#-démarrage-rapide)
- [Architecture](#-architecture)
- [Module Offline-First](#-module-offline-first)
- [CRDT Sync Engine](#-crdt-sync-engine)
- [Data Quality Pipeline](#-data-quality-pipeline)
- [Pages de l'application](#-pages-de-lapplication)
- [API Reference](#-api-reference)
- [Rôles et permissions (RBAC)](#-rôles-et-permissions-rbac)
- [Tests](#-tests)
- [Déploiement](#-déploiement)
- [Variables d'environnement](#-variables-denvironnement)
- [Roadmap](#-roadmap)
- [Contribuer](#-contribuer)
- [Licence](#-licence)

---

## 🌐 Vue d'ensemble

**NatoloCollect** est une plateforme web de collecte, traitement et analyse de données terrain open-source. Elle est conçue pour fonctionner dans les environnements où la connectivité réseau est instable ou inexistante, comme les zones rurales africaines, les terrains d'enquête éloignés, ou toute situation de collecte hors-ligne.

Elle se positionne comme une alternative moderne, modulaire et souveraine aux solutions existantes (KoboToolbox, ODK Collect), avec des différenciateurs technologiques forts.

---

## 🎯 Pourquoi NatoloCollect ?

| Critère | KoboToolbox / ODK | **NatoloCollect** |
|---|---|---|
| Offline-first natif | Partiel | ✅ Complet (IndexedDB + SW) |
| Résolution de conflits | Manuel | ✅ CRDT automatique |
| Score qualité des données | ❌ | ✅ Pipeline 0–100 |
| Audit trail immuable | ❌ | ✅ Hash de chaînage |
| Architecture modulaire | Monolithique | ✅ Services indépendants |
| Self-hosted | Limité | ✅ Docker / VPS |
| Multi-tenant isolé | ❌ | ✅ Par schéma PostgreSQL |
| Open-source | Partiel | ✅ MIT |

---

## ✨ Fonctionnalités clés

### 🔌 Offline-first natif
Les données ne se perdent jamais. Même sans connexion, les enquêteurs peuvent saisir, modifier et consulter leurs formulaires. La synchronisation reprend automatiquement dès que le réseau est disponible.

### 🔄 CRDT Sync Engine
Résolution **déterministe et automatique** des conflits de synchronisation grâce à un moteur LWW-Map (Last-Write-Wins Map). Aucune intervention manuelle n'est requise pour la majorité des cas de conflits.

### 📊 Data Quality Pipeline
Chaque soumission reçoit un **score qualité automatique de 0 à 100** après passage dans un pipeline asynchrone (validation → nettoyage → scoring → persistance).

### 🔒 Audit Trail immuable
Toutes les actions utilisateur sont enregistrées dans un journal immuable avec **hash de chaînage** — garantissant l'intégrité et la traçabilité totale des données.

### 🏢 Architecture Multi-tenant
Chaque organisation dispose de son propre **schéma PostgreSQL isolé**. Les données de différentes organisations ne se mélangent jamais.

### 📱 Progressive Web App (PWA)
L'application fonctionne comme une application native sur mobile et desktop, avec installation possible depuis le navigateur. Le Service Worker gère la mise en cache des assets et des données.

### 🔐 Sécurité robuste
JWT RS256, RBAC à 6 niveaux, rate limiting, helmet.js, CORS configuré, refresh token avec révocation.

### 📡 Temps réel
Notifications WebSocket via Socket.io — les enquêteurs et analystes reçoivent les mises à jour en temps réel.

---

## 🚀 Démarrage rapide

### Prérequis

- **Docker** ≥ 24.0 et **Docker Compose** ≥ 2.0
- **Make** (préinstallé sur Linux/macOS ; Windows : [WSL2](https://docs.microsoft.com/fr-fr/windows/wsl/) ou [chocolatey](https://chocolatey.org/))
- **Git**

### Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/juniornatolo-ctrl/natolocollect
cd natolocollect

# 2. Installation complète (configure l'environnement, installe les dépendances, lance les migrations)
make setup

# 3. Démarrer l'application en mode développement
make dev
```

### Accès

| Service | URL |
|---|---|
| **Frontend** | http://localhost:3000 |
| **API** | http://localhost:4000 |
| **Health check** | http://localhost:4000/health |

### Comptes de test (créés par le seed)

| Rôle | Email | Mot de passe |
|---|---|---|
| Admin | admin@test.org | `Password123!` |
| Enquêteur 1 | enqueteur1@test.org | `Password123!` |
| Enquêteur 2 | enqueteur2@test.org | `Password123!` |
| Analyste | analyste@test.org | `Password123!` |

> ⚠️ Ces comptes sont uniquement destinés au développement local. Ne les utilisez jamais en production.

### Commandes Makefile utiles

```bash
make dev            # Démarrer en mode développement (hot-reload)
make build          # Construire les images Docker de production
make test           # Lancer tous les tests
make test-unit      # Tests unitaires uniquement (sans Docker)
make test-coverage  # Rapport HTML de couverture de code
make logs           # Afficher les logs de tous les services
make stop           # Arrêter tous les conteneurs
make clean          # Supprimer les conteneurs + volumes
make deploy-staging # Déployer sur l'environnement staging
```

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     COUCHE PRÉSENTATION                     │
│   React 18 + TypeScript · PWA · Offline-first (Dexie.js)   │
│     Vite · Tailwind CSS · TanStack Query · Zustand          │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP / WebSocket
┌──────────────────────────▼──────────────────────────────────┐
│                 API GATEWAY — Express + Helmet               │
│          JWT RS256 · Rate Limiting · RBAC · CORS             │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                      SERVICES MÉTIER                        │
│  Auth · Forms · Submissions · Sync · Pipeline · Analytics   │
│          Export · Audit · Users · Notifications             │
└──────┬───────────────────┬──────────────────┬──────────────┘
       │                   │                  │
┌──────▼──────┐    ┌───────▼──────┐   ┌──────▼──────────┐
│ PostgreSQL  │    │    Redis 7   │   │   Bull Queue    │
│  15 (MVCC)  │    │ Cache+PubSub │   │  Pipeline async │
│ Multi-tenant│    │              │   │                 │
└─────────────┘    └──────────────┘   └─────────────────┘
        ↑
┌───────┴───────────────────────────────┐
│         Socket.io (WebSocket)         │
│    Notifications temps réel           │
└───────────────────────────────────────┘
```

### Stack technique détaillée

#### Backend
| Technologie | Version | Rôle |
|---|---|---|
| Node.js | 20 LTS | Runtime serveur |
| Express | 4.x | Framework HTTP |
| PostgreSQL | 15 | Base de données principale |
| Redis | 7 | Cache + job queue |
| Bull Queue | latest | Pipeline asynchrone |
| Socket.io | latest | Notifications temps réel |
| JWT (RS256) | | Authentification |
| Helmet.js | | Sécurité HTTP headers |

#### Frontend
| Technologie | Version | Rôle |
|---|---|---|
| React | 18 | UI Framework |
| TypeScript | 5.x | Typage statique |
| Vite | latest | Build tool + HMR |
| Tailwind CSS | 3.x | Styling utilitaire |
| Dexie.js | latest | IndexedDB (offline storage) |
| TanStack Query | latest | Server state management |
| Zustand | latest | Client state management |
| Recharts | latest | Visualisations |
| Service Worker | native | PWA + cache offline |

---

## 📂 Structure du projet

```
natolocollect/
├── backend/
│   ├── src/
│   │   ├── config/           # DB, Redis, migrations, seed
│   │   ├── middleware/        # Auth JWT, error handler global
│   │   ├── modules/
│   │   │   ├── auth/          # Login, register, refresh, logout
│   │   │   ├── forms/         # CRUD formulaires + versioning
│   │   │   ├── submissions/   # Soumissions online + batch sync
│   │   │   ├── sync/          # CRDT engine, gestion conflits
│   │   │   ├── pipeline/      # Validation, nettoyage, qualité
│   │   │   ├── analytics/     # Métriques, distributions, geo
│   │   │   ├── export/        # CSV, JSON, PDF
│   │   │   ├── audit/         # Trail immuable, hash chaînage
│   │   │   ├── users/         # Gestion membres organisation
│   │   │   └── notifications/ # WebSocket events
│   │   ├── shared/
│   │   │   └── utils/         # Logger, response helper, notifs
│   │   ├── workers/           # Bull Queue workers (pipeline)
│   │   └── __tests__/         # Tests unitaires + intégration
│   ├── Dockerfile
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/            # Button, Input, Card, Modal, Table...
│   │   │   ├── forms/         # FormRenderer (11 types de champs)
│   │   │   └── layout/        # AppLayout, SyncBar, NotificationBell
│   │   ├── hooks/             # useSyncStatus, useNotifications
│   │   ├── lib/
│   │   │   ├── api/           # Axios client + intercepteurs JWT
│   │   │   ├── db/            # Dexie.js schema (IndexedDB)
│   │   │   └── sync/          # SyncManager + HLC + CRDT client
│   │   ├── pages/             # 10 pages complètes
│   │   └── stores/            # Zustand (auth store)
│   ├── public/
│   │   ├── sw.js              # Service Worker offline
│   │   └── manifest.json      # PWA manifest
│   └── package.json
│
├── .github/
│   └── workflows/
│       ├── ci.yml             # Tests + lint + build sur chaque PR
│       └── cd.yml             # Deploy automatique sur merge main
│
├── nginx/
│   └── nginx.conf             # Reverse proxy + SSL termination
│
├── docker-compose.yml         # Environnement de développement
├── docker-compose.prod.yml    # Environnement de production
├── Makefile                   # Toutes les commandes du projet
└── README.md
```

---

## 📵 Module Offline-First

NatoloCollect utilise **IndexedDB via Dexie.js** pour le stockage local persistant côté client. Aucune donnée ne se perd en cas de perte de connexion.

### Flux de données

```
[Saisie terrain]
      ↓
[IndexedDB local]  ──── createSubmission() ────→  SyncQueue (local)
      ↓                                                  ↓
[Retour connexion]                         [SyncManager auto-déclenché]
      ↓                                                  ↓
[POST /api/sync/push]               [Retry exponentiel : 5s → 15s → 60s → 5min → 30min]
      ↓
[CRDT merge côté serveur]
      ↓
[Data Quality Pipeline]
      ↓
[submissions_clean]  +  [Notification WebSocket → UI]
```

### Stratégie de retry (backoff exponentiel)

| Tentative | Délai avant retry |
|---|---|
| 1ère | 5 secondes |
| 2ème | 15 secondes |
| 3ème | 60 secondes |
| 4ème | 5 minutes |
| 5ème+ | 30 minutes |

---

## 🔄 CRDT Sync Engine

Le moteur CRDT (Conflict-free Replicated Data Type) de NatoloCollect implémente une **LWW-Map (Last-Write-Wins Map)** au niveau des champs individuels.

### Structure d'un enregistrement CRDT

```json
{
  "nom":  { "value": "Alice", "ts": 1718000000000, "deviceId": "device_001" },
  "age":  { "value": 35,      "ts": 1718000001000, "deviceId": "device_002" },
  "gps":  { "value": "4.061,9.742", "ts": 1718000002000, "deviceId": "device_001" }
}
```

**Règle de merge :** pour chaque champ, le timestamp HLC (Hybrid Logical Clock) le plus récent gagne.
**Tiebreak :** en cas d'égalité de timestamp, le `deviceId` lexicographiquement supérieur l'emporte — déterministe et sans coordination.

### Propriétés mathématiques garanties

| Propriété | Définition | Garantie |
|---|---|---|
| **Commutatif** | merge(A, B) = merge(B, A) | ✅ |
| **Associatif** | merge(merge(A,B), C) = merge(A, merge(B,C)) | ✅ |
| **Idempotent** | merge(A, A) = A | ✅ |

Ces trois propriétés garantissent que l'état final est **identique quel que soit l'ordre de réception des messages** — c'est le fondement de la synchronisation sans conflit.

### Résolution manuelle (cas complexes)

Pour les conflits qui ne peuvent être résolus automatiquement, une interface de résolution side-by-side est disponible :

```
POST /api/sync/conflicts/:id/resolve
Body: { "strategy": "use_server" | "use_client" | "merge" }
```

---

## 📊 Data Quality Pipeline

Chaque soumission passe par **4 étapes asynchrones** via Bull Queue, sans bloquer la réponse HTTP.

```
Soumission reçue
      ↓
┌─────────────────────────────┐
│  Étape 1 : VALIDATION       │
│  • JSON Schema              │
│  • Règles métier            │
│  • Plages de valeurs        │
└────────────┬────────────────┘
             ↓
┌─────────────────────────────┐
│  Étape 2 : NETTOYAGE        │
│  • Coercion de types        │
│  • Trim + normalisation     │
│  • Dates ISO + GPS          │
└────────────┬────────────────┘
             ↓
┌─────────────────────────────┐
│  Étape 3 : SCORING (0–100)  │
│  • Complétude   : 40 pts   │
│  • Validité     : 40 pts   │
│  • Outliers     : 20 pts   │
└────────────┬────────────────┘
             ↓
┌─────────────────────────────┐
│  Étape 4 : PERSISTANCE      │
│  → submissions_clean        │
│  → Notification WebSocket   │
└─────────────────────────────┘
```

### Détail du score qualité

| Composante | Points max | Critère |
|---|---|---|
| Complétude | 40 | Proportion de champs requis remplis |
| Validité | 40 | Respect des règles de validation métier |
| Absence d'outliers | 20 | Détection statistique des valeurs aberrantes |
| **Total** | **100** | Score global de la soumission |

Un score < 50 déclenche un flag de qualité visible dans l'interface d'analyse.

---

## 📄 Pages de l'application

| Route | Page | Description |
|---|---|---|
| `/dashboard` | Tableau de bord | KPI globaux, graphiques d'activité, qualité, top enquêteurs |
| `/forms` | Formulaires | Liste des formulaires, filtres par statut |
| `/forms/new` | Form Builder | Création de formulaire avec 11 types de champs |
| `/forms/:id/fill` | Saisie | Remplissage offline-first avec sauvegarde automatique |
| `/submissions` | Données collectées | Table paginée, filtres avancés, détail avec flags qualité |
| `/sync` | Synchronisation | File IndexedDB live, état des conflits, résolution |
| `/analytics` | Analytique | Distributions, timeseries, radar qualité par champ |
| `/export` | Export | CSV / JSON / PDF avec options de filtrage |
| `/audit` | Journal d'audit | Trail immuable, vérification des hash de chaînage |
| `/settings` | Paramètres | Profil, mot de passe, gestion membres, organisation |

### Types de champs supportés (Form Builder)

`text` · `number` · `email` · `date` · `time` · `select` · `multiselect` · `checkbox` · `textarea` · `gps` · `file`

---

## 📡 API Reference

> Base URL : `http://localhost:4000/api`
> Toutes les routes (sauf `/auth/login` et `/auth/register`) requièrent le header : `Authorization: Bearer <access_token>`

### Authentification

```http
POST   /auth/register    # Créer une organisation + compte admin
POST   /auth/login       # Authentification → access_token + refresh_token
POST   /auth/refresh     # Renouveler l'access token
POST   /auth/logout      # Révoquer le refresh token
GET    /auth/me          # Utilisateur courant + organisation
```

**Exemple de login :**
```json
// POST /api/auth/login
{
  "email": "admin@test.org",
  "password": "Password123!"
}

// Réponse
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "user": { "id": "uuid", "role": "org_admin", "email": "admin@test.org" }
}
```

### Formulaires

```http
GET    /forms                   # Liste (filtrable par ?status=draft|published|archived)
POST   /forms                   # Créer un formulaire
GET    /forms/:id               # Détail + champs
PUT    /forms/:id               # Mise à jour (versioning automatique)
POST   /forms/:id/publish       # Publier le formulaire
GET    /forms/:id/versions      # Historique des versions
```

### Soumissions

```http
POST   /submissions             # Soumission unique (mode online)
POST   /submissions/batch       # Batch jusqu'à 500 enregistrements (sync offline)
GET    /submissions             # Liste paginée (?form_id=&quality_min=&from=&to=)
GET    /submissions/:id         # Détail avec données propres + flags qualité
```

### Synchronisation CRDT

```http
POST   /sync/push                       # Envoyer les changements locaux au serveur
GET    /sync/pull?since=<ISO>           # Récupérer les changements depuis un checkpoint
GET    /sync/conflicts                  # Lister les conflits en attente
POST   /sync/conflicts/:id/resolve      # Résoudre un conflit
```

```json
// Body de résolution de conflit
{ "strategy": "use_server" }   // Garder la version serveur
{ "strategy": "use_client" }   // Garder la version client
{ "strategy": "merge" }        // Fusion champ par champ (CRDT)
```

### Analytics

```http
GET    /analytics/:formId/summary              # KPIs + timeseries (?days=30)
GET    /analytics/:formId/distribution/:field  # Histogramme d'un champ numérique
GET    /analytics/:formId/enqueteurs           # Performance par enquêteur
GET    /analytics/:formId/geo                  # Points GPS pour cartographie
```

### Export

```http
POST   /export/:formId
Body: {
  "format": "csv" | "json" | "pdf",
  "since": "2026-01-01T00:00:00Z",   // optionnel
  "formTitle": "Enquête 2026"         // optionnel (pour PDF)
}
```

### Audit

```http
GET    /audit                   # Journal paginé (?user_id=&action=&from=&to=)
GET    /audit/:id/verify        # Vérifier le hash de chaînage d'un événement
```

---

## 🔐 Rôles et permissions (RBAC)

NatoloCollect implémente un système RBAC à **6 niveaux hiérarchiques**.

| Rôle | Formulaires | Soumissions | Analytics | Export | Membres | Audit |
|---|---|---|---|---|---|---|
| `super_admin` | ✅ tout | ✅ tout | ✅ | ✅ | ✅ | ✅ |
| `org_admin` | ✅ CRUD | ✅ tout | ✅ | ✅ | ✅ | ✅ |
| `project_manager` | ✅ CRUD | 👁 lecture | ✅ | ✅ | 👁 lecture | ❌ |
| `analyste` | 👁 lecture | 👁 lecture | ✅ | ✅ | ❌ | ❌ |
| `enqueteur` | 👁 lecture | ✅ créer | ❌ | ❌ | ❌ | ❌ |
| `viewer` | ❌ | ❌ | 👁 dashboards | ❌ | ❌ | ❌ |

---

## 🧪 Tests

### Lancer les tests

```bash
make test              # Tous les tests (unitaires + intégration)
make test-unit         # Unitaires — ne requiert pas Docker
make test-integration  # Intégration — requiert Docker Compose up
make test-coverage     # Rapport HTML de couverture (./coverage/index.html)
make test-watch        # Mode watch pour le développement (TDD)
```

### Couverture actuelle

| Module | Nb de tests | Ce qui est testé |
|---|---|---|
| CRDT Engine | 6 | Commutatif, idempotent, associatif, tiebreak |
| Data Pipeline | 12 | Validation, nettoyage, scoring, outliers |
| Auth API | 10 | Register, login, refresh token, logout |
| Forms API | 8 | CRUD complet, publish, versioning |
| Sync API | 8 | Push, pull, CRDT merge, résolution conflits |
| **Total** | **44** | |

---

## 🚢 Déploiement

### Docker Compose (production)

```bash
# Sur le VPS — Première installation
mkdir /opt/natolocollect && cd /opt/natolocollect
# Copier docker-compose.prod.yml + nginx/nginx.conf

# Créer le fichier .env.prod avec toutes les variables
cp .env.example .env.prod
nano .env.prod

# Lancer les services
docker compose -f docker-compose.prod.yml up -d

# Exécuter les migrations
docker compose -f docker-compose.prod.yml exec backend \
  node src/config/migrate.js
```

### CI/CD GitHub Actions

Le dépôt inclut deux workflows automatisés :

- **`.github/workflows/ci.yml`** — Déclenché sur chaque Pull Request : lint, build, tests unitaires et d'intégration.
- **`.github/workflows/cd.yml`** — Déclenché sur merge sur `main` : build des images Docker et déploiement automatique sur le VPS.

---

## ⚙️ Variables d'environnement

### Backend (`.env`)

```env
# Base de données
DB_HOST=localhost
DB_PORT=5432
DB_USER=admin
DB_PASSWORD=your_secure_password
DB_NAME=natolocollect

# JWT (utiliser des valeurs aléatoires longues en production)
JWT_ACCESS_SECRET=your_access_secret_min_64_chars
JWT_REFRESH_SECRET=your_refresh_secret_min_64_chars_different
JWT_ACCESS_EXPIRES=15m
JWT_REFRESH_EXPIRES=7d

# Redis
REDIS_URL=redis://localhost:6379

# CORS
CORS_ORIGIN=http://localhost:3000

# Serveur
PORT=4000
NODE_ENV=development
```

### Frontend (`.env`)

```env
VITE_API_URL=http://localhost:4000/api
VITE_WS_URL=http://localhost:4000
```

### Secrets GitHub Actions (production)

```
DB_USER · DB_PASSWORD · JWT_ACCESS_SECRET · JWT_REFRESH_SECRET
CORS_ORIGIN · VITE_API_URL · VITE_WS_URL
DEPLOY_HOST · DEPLOY_USER · DEPLOY_SSH_KEY
```

> 🔒 **Sécurité** : Ne committez jamais vos fichiers `.env` dans le dépôt. Le `.gitignore` les exclut déjà.

---

## 🗺 Roadmap

### V1 — MVP (En cours)
- [x] Auth JWT RS256 + RBAC 6 niveaux
- [x] CRUD formulaires avec versioning automatique
- [x] Soumissions online + batch sync (jusqu'à 500)
- [x] CRDT Sync Engine (LWW-Map + HLC)
- [x] Data Quality Pipeline (validation → nettoyage → scoring)
- [x] Dashboard + analytics
- [x] Export CSV / JSON / PDF
- [x] Audit trail immuable avec hash de chaînage
- [x] Notifications WebSocket temps réel
- [x] PWA offline (Service Worker + IndexedDB)

### V2 — Prochaines étapes
- [ ] Multi-tenant par schéma PostgreSQL isolé (complet)
- [ ] UI de résolution de conflits side-by-side
- [ ] Chiffrement offline (Web Crypto API)
- [ ] OAuth2 (Google, Microsoft)
- [ ] MFA / TOTP
- [ ] Connecteur Metabase
- [ ] SDK mobile React Native

### Enterprise
- [ ] SSO / SAML 2.0
- [ ] Kubernetes + autoscaling
- [ ] ClickHouse pour analytics > 10M lignes
- [ ] White-label
- [ ] Conformité RGPD (droit à l'oubli, export données)

---

## 🤝 Contribuer

Les contributions sont les bienvenues ! Voici comment participer :

1. **Fork** le dépôt
2. Créez une branche : `git checkout -b feature/ma-fonctionnalite`
3. Committez vos changements : `git commit -m "feat: ajouter ma fonctionnalité"`
4. Poussez la branche : `git push origin feature/ma-fonctionnalite`
5. Ouvrez une **Pull Request**

### Conventions de commit (Conventional Commits)

```
feat:     Nouvelle fonctionnalité
fix:      Correction de bug
docs:     Documentation uniquement
test:     Ajout ou modification de tests
refactor: Refactoring sans ajout de feature ni correction de bug
chore:    Tâches de maintenance
```

### Code de conduite

Ce projet adhère au [Contributor Covenant](https://www.contributor-covenant.org/). En contribuant, vous vous engagez à respecter ses termes.

---

## 📜 Licence

Ce projet est distribué sous licence **MIT**.

```
MIT License — Copyright (c) 2026 NATOLO Junior

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions: [...]
```

Voir le fichier [LICENSE](./LICENSE) pour le texte complet.

---

<div align="center">

**NatoloCollect** — Construire une infrastructure de données terrain fiable, modulaire et scalable,
adaptée aux environnements réseau instables.

*Deveolppe par NATOLO Junior — Yaoundé, Cameroun · 2026*

[![GitHub](https://img.shields.io/badge/GitHub-juniornatolo--ctrl-181717?style=flat-square&logo=github)](https://github.com/juniornatolo-ctrl)

</div>
