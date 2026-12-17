# MultiDatabase-Lab — PixelHub

PixelHub est une API REST de gestion d'une plateforme de jeux vidéo, réalisée dans le cadre du module R5.A.10 — Nouveaux paradigmes de bases de données du BUT Informatique.

L'objectif du projet est d'exploiter quatre systèmes de bases de données complémentaires au sein d'une même application afin de tirer parti des avantages de chaque modèle de stockage.

## Fonctionnalités

- Gestion des joueurs et de leur monnaie virtuelle.
- Consultation, filtrage et classement des jeux vidéo.
- Gestion du classement des joueurs.
- Système de matchmaking.
- Gestion des relations sociales.
- Système de recommandation de jeux.
- Achat de jeux avec transactions sécurisées.
- Consultation des meilleures ventes.
- Synchronisation des données entre plusieurs bases.

## Architecture du projet

Le projet repose sur une API ASP.NET Core associée à une architecture de persistance polyglotte.

```mermaid
flowchart TD
    A[Client HTTP] --> B[API ASP.NET Core]

    B --> C[PostgreSQL]
    B --> D[MongoDB]
    B --> E[Redis]
    B --> F[Neo4j]

    C --> C1[Joueurs et transactions]
    D --> D1[Catalogue de jeux]
    E --> E1[Classements et matchmaking]
    F --> F1[Relations et recommandations]
```

### Arborescence

```text
MultiDatabase-Lab/
├── data/
│   ├── games.json              # Catalogue de jeux
│   └── graph-import.cypher     # Initialisation du graphe Neo4j
├── src/
│   └── PixelHub.Api/
│       ├── Data/               # Contexte Entity Framework Core
│       ├── Models/             # Modèles de données
│       ├── Repositories/       # Accès aux différentes bases
│       ├── Services/           # Logique métier
│       ├── Properties/         # Configuration du lancement
│       ├── Program.cs          # Point d'entrée et routes API
│       ├── appsettings.json    # Configuration de l'application
│       └── PixelHub.Api.http   # Requêtes de test HTTP
├── Dockerfile                  # Construction de l'image de l'API
├── docker-compose.yml          # Orchestration des services
├── PixelHub.sln                # Solution .NET
├── notesTP2.md                 # Travaux pratiques MongoDB
├── notesTP3.md                 # Travaux pratiques Redis
├── notesTP4.md                 # Travaux pratiques Neo4j
└── README.md
```

## Stack technique

| Technologie | Version | Utilisation |
| --- | --- | --- |
| C# | — | Langage de programmation |
| .NET | 10 | Environnement de développement |
| ASP.NET Core | 10 | Création de l'API REST |
| Entity Framework Core | 10.0.12 | ORM et gestion des transactions |
| PostgreSQL | 17 | Stockage relationnel |
| MongoDB | 8 | Stockage orienté documents |
| Redis | 7 | Classements, matchmaking et cache |
| Neo4j | 5 | Base de données orientée graphe |
| Docker | — | Conteneurisation |
| Docker Compose | — | Orchestration des services |
| Git / GitHub | — | Gestion de versions |

### Répartition des données

| Base de données | Responsabilité | Modèle |
| --- | --- | --- |
| PostgreSQL | Joueurs, soldes et achats | Relationnel |
| MongoDB | Catalogue, prix et caractéristiques des jeux | Documents |
| Redis | Scores, classements, matchmaking et meilleures ventes | Clé-valeur |
| Neo4j | Amitiés, possessions et recommandations | Graphe |

Cette architecture permet d'utiliser un moteur de stockage adapté aux besoins de chaque fonctionnalité.

## Temps consacré au projet

| Indicateur | Valeur |
| --- | --- |
| Début du développement | 1er octobre 2026 |
| Dernière activité analysée | 1er novembre 2026 |
| Période de développement | Environ 1 mois |
| Nombre de commits à cette date | 5 |
| Contexte | Travaux pratiques universitaires |

Le projet a été développé progressivement au cours de plusieurs séances de travaux pratiques, chacune introduisant un nouveau système de base de données.

La période indiquée provient de l'historique Git. Le nombre d'heures de travail effectives reste à renseigner.

## Prérequis

- [.NET SDK 10](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/downloads)
- [Visual Studio Code](https://code.visualstudio.com/) (facultatif)

## Installation et lancement

### 1. Cloner le dépôt

```bash
git clone https://github.com/justinthomas22/MultiDatabase-Lab.git
cd MultiDatabase-Lab
```

### 2. Démarrer les bases de données

```bash
docker compose up -d
```

Vérifier l'état des conteneurs.

```bash
docker compose ps
```

### 3. Initialiser le catalogue MongoDB

Importer le fichier `data/games.json` dans la collection `jeux` de la base `pixelhub`.

```bash
docker compose cp data/games.json mongo:/tmp/games.json

docker compose exec mongo mongoimport \
  --username pixelhub \
  --authenticationDatabase admin \
  --db pixelhub \
  --collection jeux \
  --jsonArray \
  --file /tmp/games.json
```

Utiliser le mot de passe de développement défini dans `docker-compose.yml` lorsque celui-ci est demandé.

Cette importation est à réaliser lors de la première initialisation.

### 4. Initialiser le graphe Neo4j

```bash
docker compose cp data/graph-import.cypher neo4j:/tmp/graph-import.cypher

docker compose exec neo4j cypher-shell \
  -u neo4j \
  -f /tmp/graph-import.cypher
```

Le script initialise les joueurs, les jeux, les guildes et leurs relations.

Il est également possible d'utiliser Neo4j Browser à l'adresse :

http://localhost:17474

### 5. Restaurer les dépendances .NET

```bash
dotnet restore
```

### 6. Lancer l'API

```bash
cd src/PixelHub.Api
dotnet run
```

L'API est accessible sur :

http://localhost:5199

Les tables PostgreSQL et les premiers joueurs sont automatiquement créés au démarrage de l'application.

### Ports utilisés

| Service | Port |
| --- | --- |
| API PixelHub | 5199 |
| PostgreSQL | 15432 |
| MongoDB | 27018 |
| Redis | 16379 |
| Neo4j Browser | 17474 |
| Neo4j Bolt | 17687 |

Les ports sont configurables dans le fichier `.env`. En cas de modification, adapter également les paramètres de connexion dans `appsettings.json`.

## Principaux endpoints

| Méthode | Route | Description |
| --- | --- | --- |
| GET | `/players` | Liste des joueurs |
| GET | `/games` | Catalogue des jeux |
| GET | `/games/genre/{genre}` | Filtrage par genre |
| GET | `/games/top/{count}` | Jeux les mieux notés |
| GET | `/games/stats` | Statistiques par genre |
| POST | `/leaderboard/{pseudo}/points/{points}` | Ajout de points |
| GET | `/leaderboard/top/{count}` | Classement des joueurs |
| POST | `/matchmaking/{pseudo}` | Inscription au matchmaking |
| POST | `/matchmaking/match` | Création d'une partie |
| GET | `/social/{pseudo}/friends` | Liste des amis |
| GET | `/social/{pseudo}/recommendations` | Recommandations de jeux |
| GET | `/social/{pseudo}/friend-suggestions` | Suggestions d'amis |
| POST | `/shop/{pseudo}/buy/{titre}` | Achat d'un jeu |
| GET | `/shop/bestsellers` | Meilleures ventes |
| GET | `/players/{pseudo}/profile` | Profil complet d'un joueur |
| POST | `/admin/resync` | Resynchronisation des projections |

## Tests

Le projet dispose d'un fichier de requêtes HTTP permettant de tester les fonctionnalités de l'API.

[PixelHub.Api.http](src/PixelHub.Api/PixelHub.Api.http)

Il peut être utilisé depuis Visual Studio, Rider ou Visual Studio Code avec l'extension REST Client.

### Vérifier la compilation

Depuis la racine du projet :

```bash
dotnet build
```

### Exemples de requêtes

Consulter le catalogue :

```bash
curl http://localhost:5199/games
```

Consulter les recommandations d'un joueur :

```bash
curl http://localhost:5199/social/Nova/recommendations
```

Acheter un jeu :

```bash
curl -X POST http://localhost:5199/shop/Nova/buy/Terraria
```

Consulter le profil d'un joueur :

```bash
curl http://localhost:5199/players/Nova/profile
```

### Cas de tests fonctionnels

- Consultation et filtrage du catalogue.
- Ajout de points et vérification du classement.
- Appariement de deux joueurs.
- Achat d'un jeu disponible.
- Refus d'un achat en cas de solde insuffisant.
- Refus d'un achat déjà effectué.
- Vérification des recommandations sociales.
- Reconstruction des projections après une indisponibilité.

Le catalogue fourni ne contient pas de prix. Pour tester les achats payants, il est nécessaire de renseigner préalablement le champ `prix` des jeux dans MongoDB.

Aucune suite de tests automatisés dédiée n'est présente dans le dépôt. Les vérifications reposent principalement sur les requêtes HTTP et les scénarios fonctionnels des travaux pratiques.

## Pipeline d'achat d'un jeu

L'achat d'un jeu constitue une opération métier mobilisant les quatre moteurs de bases de données.

```mermaid
flowchart TD
    A[Demande d'achat] --> B[Lecture du prix dans MongoDB]
    B --> C[Vérification du joueur et du solde]
    C --> D[Transaction PostgreSQL]
    D --> E[Débit du joueur]
    E --> F[Enregistrement de l'achat]
    F --> G[Validation de la transaction]
    G --> H[Mise à jour des possessions Neo4j]
    H --> I[Mise à jour des ventes Redis]
    I --> J[Retour du reçu d'achat]
```

PostgreSQL constitue la source de vérité pour les transactions. Le débit du joueur et l'enregistrement de son achat sont réalisés dans une même transaction ACID.

En cas d'indisponibilité d'une projection Redis ou Neo4j, l'achat reste enregistré dans PostgreSQL. L'endpoint `/admin/resync` permet de rejouer les possessions et de reconstruire les meilleures ventes à partir des achats enregistrés.

## Concepts techniques abordés

- Persistance polyglotte.
- Transactions ACID.
- Bases de données relationnelles et NoSQL.
- Agrégations MongoDB.
- Cache et expiration des données avec Redis.
- Requêtes Cypher et parcours de graphes.
- Injection de dépendances.
- Pattern Repository.
- Cohérence éventuelle et resynchronisation des données.
- Conteneurisation avec Docker.

## Arrêt du projet

Pour arrêter les bases de données tout en conservant les données persistantes :

```bash
docker compose stop
```

## Participants au projet

| Participant | Contribution |
| --- | --- |
| [Thomas Justin](https://github.com/justinthomas22) | Développement de l'API et réalisation des travaux pratiques |
| Frédéric Gruwe | Initialisation du dépôt pédagogique |
