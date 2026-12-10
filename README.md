# Nous deux

Jeu pour couple, à jouer sur un seul téléphone qu'on se passe, ou **à distance** sur deux téléphones :

- **Quiz** : « Devine ma réponse » (l'un répond en secret, l'autre devine, +1 point) ou « Confidences » (questions pour se découvrir).
- **Roue des défis** : tendre, drôle, romantique ou coquin, avec un minuteur (+2 points par défi relevé).

## Jouer à distance

Bouton « Jouer à distance » en haut (icône de connexion) :
1. L'un touche « Créer une partie » : un code de 6 caractères s'affiche, à envoyer (bouton Invitation ou WhatsApp).
2. L'autre saisit le code et touche « Rejoindre », ou ouvre simplement le lien d'invitation.
3. Les deux téléphones partagent la question, les réponses (écrites en secret puis dévoilées ensemble), la roue, le minuteur et les scores. À distance, la roue propose des défis faisables chacun chez soi.

La connexion est directe entre les deux téléphones (PeerJS, `vendor/peerjs.min.js`, licence MIT) : il faut internet des deux côtés, et sur certains réseaux mobiles la connexion peut échouer.

## Fichiers

- `index.html` : tout le jeu (questions, défis, roue, minuteur, scores)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` : installation sur le téléphone et fonctionnement hors ligne
- Après chaque mise à jour, changer `CACHE` dans `sw.js` (par exemple `nous-deux-v2`) pour que les téléphones prennent la nouvelle version.

## Installer

Ouvrir l'adresse GitHub Pages du dépôt sur le téléphone, puis :
- Android (Chrome) : menu ⋮ → « Installer l'application »
- iPhone (Safari) : Partager → « Sur l'écran d'accueil »
