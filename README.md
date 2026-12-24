# SEB-CLINDOEIL-GESTES

Un mouvement du corps pilote la musique. On choisit **l'élément mobile**, puis la sortie ; l'app s'adapte.

## Élément mobile
- **Yeux** : ouverture des paupières (comme SEB-CLINDOEIL), regard à droite/gauche pour changer d'accord.
- **Tête** : haut/bas ou gauche/droite au choix. Bouton « Recentrer la tête » pour fixer la position de repos.
- **Main gauche** ou **main droite** : haut/bas ou gauche/droite au choix (la main doit rester visible de la caméra).
- **Caméra** : liste des caméras (ordinateur, téléphone avant/arrière, webcam USB), choix mémorisé.
- Curseur **Sensibilité** : plus c'est grand, moins il faut bouger pour parcourir toute la plage.
Haut = droite = valeur 127 (vue miroir). Les modèles ne se chargent que s'ils servent (visage / main).

## Jeu
- **Accords (grille)** : saisir une grille (`C Am7 Dm7 G7` par défaut, l'anatole). La valeur est répartie sur les notes de l'accord, de la basse (octave 2, redoublée à l'octave 1) sur 1 ou 2 octaves. Changement d'accord : **barre d'espace**, **toucher l'écran** (tactile), clic sur un accord, ou regard à droite/gauche (élément « Yeux »).
- **Gamme** : gamme, fondamentale, note mini et note maxi (DO4 = 60).

## Version Noël
`noel.html` : deux boutons chargent la grille de « Petit Papa Noël » ou de « Petit garçon ». En ligne : https://seb102.github.io/seb-clindoeil-gestes/noel.html — en local : http://localhost:8803/noel.html

## Sorties
**Audio (piano)**, **MIDI** (note ou contrôleur), **OSC**.

## Lancer
Mac : `lancer.command` (Node.js). Windows : `LANCER.bat` (Node.js, plus loopMIDI pour le MIDI). Page : http://localhost:8803/ — Chrome, Edge ou Opéra pour le MIDI.

Piano : Salamander Grand Piano (A. Holm, CC BY 3.0) via Tone.js. Détection : MediaPipe Face / Hand Landmarker (Google, Apache 2.0). Licence : CC BY-NC 4.0.
