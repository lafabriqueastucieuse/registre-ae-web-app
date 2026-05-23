# Registre Recettes & Dépenses AE — Version Web (GitHub Pages)

Mini-application privée de gestion (recettes, dépenses, factures, TVA estimative)
prête à être hébergée sur **GitHub Pages**.

Un seul fichier HTML autonome (`index.html`). Aucune dépendance externe, aucun
compte, aucune base de données : vos données sont enregistrées dans le navigateur
de l'appareil que vous utilisez.

---

## Mise en ligne sur GitHub Pages

1. Créez un nouveau repository sur GitHub (par exemple `registre-ae`).
2. Mettez **`index.html`** à la racine du repo.
3. Ajoutez le fichier vide **`.nojekyll`** à la racine
   (il empêche GitHub d'ignorer certains fichiers).
4. Optionnel : copiez aussi ce `README.md`.
5. Dans le repo, ouvrez **Settings → Pages**.
6. Sous *Build and deployment*, choisissez **Source : Deploy from a branch**.
7. Sélectionnez **Branch : `main`** et **Folder : `/ (root)`**, puis **Save**.
8. Patientez ~1 minute. Le lien final apparaît en haut de la page et a la forme :

   ```
   https://USERNAME.github.io/REPOSITORY/
   ```

C'est ce lien d'accès que vous ouvrirez ensuite dans Safari, Chrome, Edge ou
Firefox, sur ordinateur comme sur téléphone.

---

## Utilisation sur téléphone ou tablette

Pour une meilleure expérience :

- Ouvrez le **lien d'accès** ci-dessus dans **Safari** (iPhone / iPad) ou
  **Chrome** (Android).
- N'ouvrez **pas** le fichier HTML directement depuis l'aperçu d'un e-mail,
  l'application Fichiers, PDFElement ou une application de lecture : certaines
  fonctions (stockage, JavaScript) peuvent y être bloquées.
- Pour la **première configuration**, l'ordinateur est recommandé.

Si l'application s'ouvre dans un environnement non compatible, un écran
explicatif s'affiche au lieu d'une page blanche.

---

## Sauvegarde des données

- Les données sont enregistrées **automatiquement sur l'appareil**, dans le
  navigateur que vous utilisez.
- Si vous utilisez le **même appareil, le même navigateur et le même lien**,
  vos données reviennent automatiquement.
- Pensez à **exporter régulièrement une sauvegarde JSON** (menu
  *Sauvegardes / Exports*), surtout avant :
  - de changer d'ordinateur ou de téléphone,
  - de changer de navigateur,
  - de vider le cache du navigateur.

---

## Utilisation locale (sans serveur)

Vous pouvez aussi double-cliquer sur `index.html` pour l'ouvrir directement
depuis votre ordinateur. Sur **téléphone**, préférez le lien GitHub Pages.

---

## Mises à jour

Pour publier une nouvelle version : remplacez simplement le fichier
`index.html` dans le repo. GitHub Pages republie automatiquement.

---

## Licence d'utilisation

Ce produit est la propriété de **La Fabrique Astucieuse**.
L'achat donne droit à une utilisation personnelle ou professionnelle pour
l'activité de l'acheteur uniquement.

Il est interdit de :

- copier ou dupliquer le fichier pour le redistribuer ;
- revendre le fichier ou une version modifiée ;
- partager publiquement le fichier ou le lien d'accès ;
- extraire ou réutiliser le code pour créer un produit similaire ;
- reproduire le design, les textes, la structure ou les fonctionnalités à des
  fins commerciales ;
- intégrer ce fichier dans une autre offre, formation, pack ou produit
  numérique sans autorisation écrite.

Les données saisies par l'utilisateur restent ses propres données.
