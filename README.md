# Registre Recettes & Dépenses AE — Application Web

Ceci est une application web statique fournie sous forme d’un seul fichier `index.html`.

Elle fonctionne :
- en local, en ouvrant `index.html` dans un navigateur compatible ;
- via GitHub Pages ;
- sans serveur applicatif ;
- sans compte utilisateur ;
- sans base de données externe.

Les données ne sont pas stockées sur GitHub. Elles restent dans le navigateur de chaque utilisatrice. La sauvegarde JSON sert à restaurer ou transférer les données.

## Publication GitHub Pages

1. Créer un repo GitHub.
2. Déposer `index.html` et `.nojekyll` à la racine.
3. Aller dans `Settings > Pages`.
4. Source : `Deploy from branch`.
5. Branch : `main`.
6. Folder : `/ root`.
7. L’URL finale sera :

```
https://USERNAME.github.io/REPOSITORY/
```

Lien client normal :

```
https://USERNAME.github.io/REPOSITORY/
```

= version cliente vierge

Lien démo :

```
https://USERNAME.github.io/REPOSITORY/?demo=1
```

= version démo pour captures ou test

## Sauvegarde JSON

Le JSON est une sauvegarde complète des données de l’utilisatrice. Il sert à restaurer, transférer ou retrouver une ancienne sauvegarde. Il n’est pas nécessaire de l’importer à chaque ouverture si les données sont déjà visibles.

## Licence d’utilisation

Ce produit est la propriété de La Fabrique Astucieuse.
L’achat donne droit à une utilisation personnelle ou professionnelle pour l’activité de l’acheteur uniquement.

Il est interdit de :
- copier ou dupliquer le fichier pour le redistribuer ;
- revendre le fichier ou une version modifiée ;
- partager publiquement le fichier ou le lien d’accès ;
- extraire ou réutiliser le code pour créer un produit similaire ;
- reproduire le design, les textes, la structure ou les fonctionnalités à des fins commerciales ;
- intégrer ce fichier dans une autre offre, formation, pack ou produit numérique sans autorisation écrite.

Les données saisies par l’utilisateur restent ses propres données.
