# Notes de projet – Façades

## Le jeu
- 90 cartes numérotées de 01 à 98, sans les doubles (00, 11 … 99).
- Chaque carte est une façade. Chaque bord porte une demi-porte, un demi-fronton et une demi-plaque
  avec un chiffre (gauche = dizaine, droite = unité). Deux cartes côte à côte forment une porte et un numéro de rue.
- Mise en place : chaque joueur a 1 carte de départ dans son tableau ; 1 carte est placée dans l'offre commune.
- Tour : piocher 2 cartes, en garder 1 et mettre l'autre dans l'offre ; ou prendre 1 carte de l'offre.
  Dès que l'offre compte 4 cartes, elles repartent toutes sous la pioche.
- Pose : à côté d'une carte déjà posée ; le tableau s'étend librement sans dépasser 4 × 4.
- Double à la jonction (même chiffre des deux côtés) : effet du chiffre. Un seul effet par tour.
  - 00-11 → effet 1 : Jouez une carte au centre.
  - 22-33 → effet 2 : Piochez une carte, vous pouvez la jouer.
  - 44-55 → effet 3 : Prenez une carte de l'offre et mettez-la dans votre tableau.
  - 66-77 → effet 4 : Échangez 1 carte de votre tableau avec une carte de l'offre commune.
  - 88-99 → effet 5 : Échangez la place de 2 cartes de votre tableau.
- Victoire : 3 colonnes de 4 cartes croissantes de haut en bas.

## Points ouverts
- Effet 1 « Jouer une carte au centre » : dans l'app, il prend une carte de l'offre et la pose dans votre tableau,
  ce qui le rend identique à l'effet 3. À préciser.

## L'app (index.html)
- Un seul fichier, sans build. Cartes dessinées en HTML/CSS, PNP généré avec jsPDF (cdnjs).
- Bots : heuristique simple (ordre croissant par colonne, recherche de doubles, meilleur effet).
- Publiée avec GitHub Pages depuis la branche main.
