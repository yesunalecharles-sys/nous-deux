# Nous deux

Jeu pour couple, à jouer sur un seul téléphone qu'on se passe :

- **Quiz** : « Devine ma réponse » (l'un répond en secret, l'autre devine, +1 point) ou « Confidences » (questions pour se découvrir).
- **Roue des défis** : tendre, drôle, romantique ou coquin, avec un minuteur (+2 points par défi relevé).

## Fichiers

- `index.html` : tout le jeu (questions, défis, roue, minuteur, scores)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` : installation sur le téléphone et fonctionnement hors ligne
- Après chaque mise à jour, changer `CACHE` dans `sw.js` (par exemple `nous-deux-v2`) pour que les téléphones prennent la nouvelle version.

## Installer

Ouvrir l'adresse GitHub Pages du dépôt sur le téléphone, puis :
- Android (Chrome) : menu ⋮ → « Installer l'application »
- iPhone (Safari) : Partager → « Sur l'écran d'accueil »
