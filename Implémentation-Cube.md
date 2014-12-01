# Implémentation du cube
Pour ce travail nous utiliserons un Rubik’s Cube classique, c’est-à-dire un 3x3x3. Il contiendrait donc 27 pièces qui sont en fait réparties comme suit :
*	1 axe central
*	6 centres connectés à l’axe central, ils ne bougent donc jamais réellement
*	12 arrêtes
*	8 coins

Cela pour expliquer que seules 20 (12+8) pièces du cube sont importantes, celles qui peuvent donc bouger.
## Classe Cube
Voici deux différentes manières que nous avons imaginées afin de représenter le Cube. Certes les méthodes sont proches, mais c’est dans la réflexion que cela sera différent.
Nous avons écarté l’implémentation par côté, c’est-à-dire 6 matrices 3x3 car on y trouverait une redondance des Cubies.
### Matrice 3x3x3
Une matrice 3x3x3, contenant aussi les pièces « inutiles ».
### Matrice par étage
3 matrices 3x3, représentant ainsi les 3 étages du Cube.
## Classe Cubie
Le Cubie est le nom donné à chaque pièces du Rubik’s Cube. La classe Cubie sera le parent des classes CornerCubie et EdgeCubie.
Chaque Cubie est unique, seule son orientation et sa position peut être modifiée, la Cubie connaît sa propre orientation.
### CornerCubie
Cette pièce est faite de 3 couleurs, elle permet donc 3 orientions différentes.
### EdgeCubie
Cette pièce est faite de 2 couleurs et permet alors 2 orientations.
