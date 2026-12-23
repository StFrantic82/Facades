# Notes de projet – Façades

Jeu de Johannes Goupy & Matthieu Verdier (gamme Biseau, Gigamic). 2 à 5 joueurs · 20 min.
App en ligne : https://stfrantic82.github.io/Facades/

## Matériel
- 90 cartes numérotées de 01 à 98, sans les doubles (00, 11 … 99), format 56 × 87 mm.
- 1 aide de jeu par joueur.
- Chaque carte est une façade. Chaque bord porte une demi-porte, un demi-fronton et une demi-plaque
  avec un chiffre (gauche = dizaine, droite = unité). Deux cartes côte à côte forment une porte et un numéro de rue.

## Règles (version du 23/12/2026)
- Mise en place : chaque joueur a 1 carte de départ ; 1 carte est placée dans l'offre commune.
- Tour, au choix :
  - piocher 2 cartes, en garder au plus 1 et mettre les autres dans l'offre commune ;
  - prendre directement 1 carte de l'offre commune.
- Dès que l'offre commune compte 4 cartes, elles sont toutes remises sous la pioche.
- Pose : en colonnes, les cartes les unes au-dessus des autres (sur une colonne, ou nouvelle colonne
  à gauche ou à droite). Jamais plus de 4 colonnes de 4 cartes.
- Si la carte posée forme un double d'au moins un côté, on déclenche le pouvoir du chiffre (un seul par tour) :
  - 0 ou 1 : vaut 1 PV bonus si les deux colonnes sont terminées et croissantes ;
  - 2 ou 3 : jouez une carte de l'offre commune ;
  - 4 ou 5 : piochez 1 carte, vous pouvez la jouer ou la mettre dans l'offre commune ;
  - 6 ou 7 : vous pouvez déplacer une carte dans une colonne ;
  - 8 ou 9 : détruisez une carte.
- Victoire : chaque colonne croissante rapporte 1 PV ; deux colonnes croissantes qui ont un 0 ou un 1
  commun rapportent 1 PV bonus. Victoire à 3 PV.

## Lectures choisies dans l'app (à valider)
- Une colonne est croissante si elle est terminée (4 cartes) et que ses valeurs montent de bas en haut,
  dans l'ordre d'empilement.
- Bonus 0/1 : deux colonnes voisines croissantes avec un double 00 ou 11 à leur jonction = +1 PV par paire.
- Pouvoir 6/7 : déplacer une de ses cartes à une autre place dans la même colonne.
- Pouvoir 8/9 : détruire une carte de n'importe quel tableau (le sien ou celui d'un adversaire) ; les cartes
  au-dessus descendent d'un cran.
- Une carte posée grâce à un pouvoir ne déclenche pas d'autre pouvoir.
- « Réserve commune » et « offre commune » sont traitées comme la même zone (appelée offre commune).

## L'app (index.html)
- Un seul fichier, sans build. Cartes dessinées en HTML/CSS, PNP généré avec jsPDF (cdnjs) :
  page de règles, 10 pages de cartes, 1 page de 9 aides de jeu.
- Tutoriel interactif en 8 étapes (bouton « Tutoriel » sur l’accueil).
- Bots : heuristique simple (colonnes croissantes, doubles, meilleur pouvoir).
- Publiée avec GitHub Pages depuis la branche main.
