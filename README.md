# ZirodShop

**ZirodShop** est un projet de boutique e-commerce conçu pour proposer une plateforme de vente en ligne avec un espace client et un espace d'administration.

Le projet repose sur une architecture modulaire visant à faciliter la maintenance, l'évolution et l'intégration de nouvelles fonctionnalités sans compromettre les modules existants.

L'objectif est de construire une application structurée, évolutive et adaptée à des besoins réels de gestion commerciale.

## Statut du projet

🚧 **En cours de développement**

Le projet est actuellement en phase de construction de son architecture et de ses fonctionnalités.

## Fonctionnalités

### Espace client

L'espace client permettra aux utilisateurs de :

- Créer un compte et s'authentifier.
- Consulter le catalogue des produits.
- Rechercher des produits.
- Filtrer les produits selon différents critères.
- Gérer leurs achats et leurs commandes.

### Espace administration

L'espace administrateur sera consacré à la gestion de la boutique.

Fonctionnalités prévues :

- Gestion des produits.
- Gestion des stocks.
- Alertes de stock.
- Gestion des commandes.
- Génération de factures au format PDF.
- Consultation et gestion de l'inventaire en un clic.

## Stack technique

Le projet s'appuie sur les technologies suivantes :

| Domaine | Technologies |
|---|---|
| Frontend | Next.js, React.js |
| Styling | SCSS, Bootstrap |
| Backend | Node.js, Fastify |
| Langage | TypeScript |
| Architecture | Monorepo modulaire |
| Base de données | PostgreSQL (prévu) |
| ORM | Prisma (prévu) |
| Gestionnaire de paquets | pnpm (prévu) |

## Architecture du projet

ZirodShop adopte une architecture monorepo afin de centraliser les différentes applications et les packages partagés.

L'organisation recherchée sépare les responsabilités entre le frontend, le backend, la base de données et les ressources communes.

```text
zirodShop/
│
├── apps/
│   ├── web/                 # Application frontend Next.js
│   │
│   └── api/                 # API backend Fastify
│
├── packages/
│   ├── ui/                  # Composants UI partagés
│   │
│   ├── database/            # Configuration et accès BDD
│   │
│   ├── types/               # Types partagés
│   │
│   └── validators/          # Schémas de validation partagés
│
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
└── README.md
```

*Cette structure représente l'organisation cible du monorepo.*

### Frontend — Next.js

L'application frontend est organisée de manière modulaire afin de séparer les composants, les fonctionnalités et les responsabilités de présentation.

Le système de styles repose sur SCSS et Bootstrap, avec une volonté de centraliser les éléments graphiques dans un Design System réutilisable.

### Backend — Fastify

Le backend repose sur une architecture modulaire organisée autour de plusieurs couches :

```text
module/
├── routes/
├── controllers/
├── services/
├── repositories/
└── tests/
```

Chaque couche possède une responsabilité précise :

- **Routes :** définition des points d'entrée HTTP.
- **Controllers :** gestion des requêtes et réponses.
- **Services :** application des règles métier.
- **Repositories :** communication avec la base de données.
- **Tests :** vérification du comportement des modules.

L'application et le serveur sont également séparés afin de faciliter les tests et de maîtriser le démarrage de l'API.

### Packages partagés

Les packages communs permettent de centraliser certains éléments utilisés par plusieurs applications :

- Types TypeScript.
- Schémas de validation.
- Composants d'interface.
- Accès à la base de données.

Cette approche permet notamment de limiter la duplication de code entre le frontend et le backend.

## Installation

Les instructions d'installation et de configuration seront complétées au fur et à mesure de la mise en place du monorepo.

Prérequis envisagés :

- Node.js
- pnpm
- PostgreSQL

## Objectifs techniques

Les principaux objectifs du projet sont :

1. Construire une architecture modulaire et maintenable.
2. Séparer clairement les responsabilités frontend et backend.
3. Mutualiser les types et les validations.
4. Centraliser la gestion des données.
5. Faciliter l'ajout de nouvelles fonctionnalités.
6. Mettre en place des tests pour fiabiliser les modules.
7. Construire une application évolutive avec une structure proche des pratiques professionnelles.

## Licence

Projet personnel en cours de développement.

Les conditions de distribution et de réutilisation seront précisées ultérieurement.
