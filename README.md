# Trésor – Front

Interface web de l'application de chasse au trésor, construite avec React, TypeScript et Vite.

Le back-end (API Express et base MongoDB) est dans le dépôt [`tresor-back`](https://github.com/Les-tresors-caches/tresor-back).

## Prérequis

- [Node.js](https://nodejs.org/) 24
- npm (installé avec Node)

## Installation

```bash
git clone https://github.com/Les-tresors-caches/tresor-front.git
cd tresor-front
npm ci
```

`npm ci` installe exactement les versions listées dans `package-lock.json`, ce qui garantit le même résultat pour tout le monde.

## Scripts

| Commande | Rôle |
| --- | --- |
| `npm run dev` | Lance le serveur de développement avec rechargement automatique |
| `npm run build` | Vérifie les types (`tsc -b`) puis construit l'application dans `dist/` |
| `npm run typecheck` | Vérifie uniquement les types TypeScript, sans construire l'application |
| `npm run lint` | Analyse le code avec [oxlint](https://oxc.rs/docs/guide/usage/linter) |
| `npm run preview` | Sert localement le résultat du build |

## Intégration continue (CI)

Une vérification automatique s'exécute avec [GitHub Actions](https://docs.github.com/actions) (fichier `.github/workflows/ci.yml`).

### Quand ?

- à chaque pull request vers `main` ;
- à chaque push sur `main` ;
- à la demande, depuis l'onglet « Actions » (`workflow_dispatch`).

### Que vérifie-t-elle ?

Le job `front` exécute, dans cet ordre :

1. `npm ci` : installe les dépendances. Échoue si `package-lock.json` ne correspond pas à `package.json`.
2. `npm run lint` : détecte les mauvaises pratiques (variables inutilisées, erreurs classiques de React, etc.).
3. `npm run build` : vérifie les types TypeScript puis construit l'application. Échoue à la moindre erreur de type ou de compilation.

Si une étape échoue, les suivantes ne sont pas exécutées et la CI est rouge.

Les tests automatiques ne sont pas encore en place. Ils seront ajoutés au workflow lorsqu'ils existeront.

### Où voir le résultat ?

- dans l'onglet **Actions** du dépôt ;
- directement sur la pull request, dans la section « Checks ».

Une pull request ne peut être fusionnée dans `main` que lorsque le check `front` est vert.

### Reproduire la CI en local

Avant de pousser, lance les mêmes vérifications :

```bash
npm ci
npm run lint
npm run build
```

Si ces commandes passent chez toi, la CI devrait passer aussi.

## Contribuer

1. Crée une branche à partir de `main`.
2. Fais tes modifications et vérifie-les en local (`npm run lint && npm run build`).
3. Ouvre une pull request vers `main`.
4. Attends que la CI soit verte avant de demander une relecture.
