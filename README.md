# H-Shoot

Petit shoot'em up web style R-Type (single-page), en HTML5 Canvas + JS.

## Jouer

- En ligne : https://proappli.com/_play/hshoot/index.php
- Local : ouvrir `hshoot.html` dans un navigateur (ou servir le dossier via un serveur statique).

## Contrôles

- Clavier : flèches / WASD pour bouger, `Espace` tirer (maintenir = tir chargé), `X` ou `B` bombe, `P` pause, `M` son.
- Mobile : glisser pour piloter, boutons `⚡` (charge) et `💣` (bombe).

## Notes

- Graphismes procéduraux + sprites PNG (dossier `assets/`).
- Musiques : `assets/title screen.mp3`, `level1.mp3`, `level2.mp3`, `level3.mp3.ogg`, `ending.mp3`.
- Progression par niveaux (début facile, difficulté croissante).
- Classement en ligne via le **PB Games SDK** (`https://proappli.com/_play/sdk/pbgames.js`) : le score est publié à la fin de la partie avec l'identité Nostr (pseudo, npub, avatar) quand elle est disponible.
