# Hotel – Système de gestion hôtelière

Application web pour gérer un hôtel au quotidien : chambres, réservations, clients et paiements.

## Fonctionnalités

- **Chambres** : liste, fiche détaillée et administration
- **Réservations** : suivi des séjours et calendrier
- **Clients** : fichier client
- **Paiements** : enregistrement et reçus
- **Utilisateurs** : comptes et rôles
- **Audit** : journal des actions

## Technologies

Next.js 15, React 19, TypeScript, tRPC, Prisma, PostgreSQL, NextAuth, Tailwind CSS

## Installation

Prérequis : Node.js et une base PostgreSQL.

```bash
cp .env.example .env    # puis renseigner DATABASE_URL et AUTH_SECRET
npm install
npm run db:migrate
npm run dev
```

L'application s'ouvre sur http://localhost:3000.

## Commandes utiles

| Commande | Rôle |
|---|---|
| `npm run build` | Compiler pour la production |
| `npm run check` | Vérifier le style du code (Biome) |
| `npm run typecheck` | Vérifier les types |
| `npm run db:generate` | Créer une migration après un changement de schéma |
| `npm run db:studio` | Explorer la base de données |

## Structure

- `src/app` : pages (connexion et tableau de bord)
- `src/server` : API tRPC et authentification
- `src/components` : composants d'interface
- `prisma` : schéma et migrations
