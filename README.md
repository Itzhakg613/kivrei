# Kivrei Tsadikim

Webapp (PWA) : carte des tombeaux de tsadikim en Israël, avec fiche, hiloula, photo Wikipédia, distance GPS et itinéraire Waze.

## Mettre en ligne sur GitHub Pages
1. Mets tous ces fichiers à la racine d'un dépôt GitHub (par exemple `kivrei`).
2. Dans le dépôt : Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Après une minute, l'appli est sur `https://<ton-compte>.github.io/kivrei/`.

## Installer sur le téléphone
- Android (Chrome) : ouvrir le lien, puis « Installer l'appli ».
- iPhone (Safari) : bouton Partager, puis « Sur l'écran d'accueil ».

## Modifier les lieux
Les lieux sont dans `index.html`, tableau `T`. Les titres Wikipédia utilisés pour les photos sont dans le tableau `WP` (même ordre).

Fond de carte : © OpenStreetMap, © CARTO. Photos : Wikipédia / Wikimedia Commons.
