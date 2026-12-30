<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/bandeau-fixe.svg" />
  <img width="100%" alt="Carambar, une blague à chaque clic" src="docs/images/bandeau.svg" />
</picture>

On clique sur le bonbon, une blague apparaît. Derrière ce petit site, une API choisit la blague au hasard dans une base de données.

J'ai réalisé ce projet en mai 2025, comme épreuve de sélection pour la formation **Concepteur Développeur d'Applications** chez Simplon. Le sujet demandait deux dépôts, un pour l'API et un pour le site : ils sont maintenant réunis ici, avec leur historique.

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Le site en images

<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/site.jpg" />
  <img width="80%" alt="Démonstration : à chaque clic sur le bonbon, une nouvelle blague apparaît sur le papier" src="docs/images/demo.webp" />
</picture>
</p>

La documentation de l'API permet d'essayer chaque route depuis le navigateur :

<img width="100%" alt="La documentation Swagger de l'API, avec ses quatre routes" src="docs/images/api.jpg" />

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Organisation

| Dossier | Contenu | Outils |
|---|---|---|
| [`api`](api) | L'API et la base de données | Node.js, Express, TypeScript, Sequelize, SQLite, Swagger |
| [`front`](front) | Le site | Vue.js, TypeScript, SCSS |

## Les routes de l'API

| Route | Rôle |
|---|---|
| `GET /api/v1/jokes` | Toutes les blagues |
| `GET /api/v1/jokes/random` | Une blague au hasard |
| `GET /api/v1/jokes/:id` | Une blague précise |
| `POST /api/v1/jokes` | Ajouter une blague |

## Lancer le projet

Il faut [Node.js](https://nodejs.org). Dans un premier terminal, l'API :

```bash
cd api
npm install
npm run build
npm start
```

Dans un second terminal, le site :

```bash
cd front
npm install
npm run dev
```

L'API et sa documentation répondent sur http://localhost:3000. L'adresse du site s'affiche dans le second terminal.

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## En savoir plus

- [Le sujet de l'épreuve](CONSIGNES.md)
- [Mon profil GitHub](https://github.com/ChSPN)
- [Mon profil LinkedIn](https://www.linkedin.com/in/charlene-scomparin/)

<sub>Exercice de formation, sans lien avec la marque Carambar.</sub>
