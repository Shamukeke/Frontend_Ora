# ORA Frontend — Application React

Interface utilisateur de la plateforme **ORA Mentorat**, application de mise en relation entre jeunes apprentis et mentors professionnels.

## Stack technique

| Outil        | Version |
| ------------ | ------- |
| React        | 19      |
| TypeScript   | 5.9     |
| Vite         | 7       |
| Tailwind CSS | 4       |
| React Router | 7       |
| Axios        | 1.13    |
| Recharts     | 3.7     |

## Prérequis

- Node.js 20+
- npm ou pnpm

## Installation

```bash
# 1. Installer les dépendances
npm install

# 2. Configurer les variables d'environnement
cp .env.example .env
# Éditer .env si l'API tourne sur un port différent

# 3. Lancer le serveur de développement
npm run dev
```

L'application est disponible sur `http://localhost:5173`.

## Configuration `.env`

| Variable             | Description           | Valeur par défaut         |
| -------------------- | --------------------- | ------------------------- |
| `VITE_API_BASE_URL`  | URL de l'API Django   | `http://localhost:8000`   |

> Les variables Vite doivent obligatoirement commencer par `VITE_` pour être exposées au navigateur.

## Scripts disponibles

```bash
npm run dev       # Serveur de développement avec HMR
npm run build     # Build de production (TypeScript + Vite)
npm run preview   # Prévisualiser le build de production
npm run lint      # Linter ESLint
```

## Structure du projet

```text
Frontend_Ora/
├── public/             # Assets statiques (images, favicon, geojson)
├── src/
│   ├── components/     # Composants réutilisables
│   │   ├── acp/        # Composants Association/Chef de Pôle
│   │   ├── ap/         # Composants Apprenti
│   │   ├── dashboards/ # Tableaux de bord par rôle
│   │   ├── kpis/       # Dashboards national et pôle
│   │   ├── mentor/     # Composants Mentor
│   │   └── ui/         # Composants génériques (StatCard…)
│   ├── contexts/       # Contextes React (AuthContext)
│   ├── layouts/        # Layouts par rôle (Header, Footer, Sidebar)
│   ├── pages/          # Pages routées
│   ├── config/         # Configuration des routes
│   ├── data/           # Données statiques (implantations)
│   └── mocks/          # Données fictives (dev)
├── .env.example
├── .gitignore
└── index.html
```

## Rôles utilisateurs

| Rôle          | Description                       |
| ------------- | --------------------------------- |
| Apprenti (AP) | Cherche un mentor                 |
| Mentor        | Accompagne un apprenti            |
| ACP           | Responsable d'association locale  |
| CN            | Coordinateur national             |
