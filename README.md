# Portfolio – Mohamed Tahari

## Structure
- `index.html` : la page (menu, ouverture, sections, contact, pied de page)
- `css/style.css` : tout le design (couleurs, polices, tailles, mise en page)
- `js/main.js` : le contenu (titres, descriptions, liens) et les animations
- `assets/images/` : les images, classées par section (`cover/cover-desktop.jpg` : image d’ouverture, ordinateur et téléphone)
- `assets/video/` : le reel et son image de couverture

## Ouvrir le site
Double-clique sur `index.html` (garde les dossiers `css`, `js` et `assets` à côté). Il faut une connexion internet pour charger les polices Google (Bebas Neue et Inter).

## Modifier le contenu
Les titres, descriptions et liens sont en haut de `js/main.js` :
- `IM` : posts (`cm`), affiches (`design`) et photos (`photo`), avec `s` (image), `t` (titre), `b` (ligne de détail) et `u` (lien Instagram, facultatif)
- `CS` : les 3 carrousels, avec `t` (titre), `d` (description), `u` (lien Instagram) et `s` (slides)
- Pour remplacer une image, garde le même nom de fichier dans `assets/images/`.

## Mettre en ligne (gratuit)
Glisse le dossier entier sur https://app.netlify.com/drop, ou utilise GitHub Pages ou Vercel.

## Mettre à jour GitHub
Depuis ce dossier :
```
git add -A
git commit -m "Mise à jour"
git push
```
Les chemins sont relatifs : ne déplace pas `index.html` hors de ce dossier, sinon le CSS et les images ne se chargent plus.
