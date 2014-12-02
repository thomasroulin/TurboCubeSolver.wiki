# Cube representation
There is one last point to talk about in this section which is how the program will implement the cube. We have opted for an object system whereby the class Cube will have as child the class Cubie. The cube class will contain 26 cubies and their position, whereas the Cubie class will contain the one, two, or three colors assigned to the cubie and it's orientation. Now, the orientation of the cubie will have to be handled carefully because when a move is executed, the cubie has to be facing the direction it should be facing as it would on a real cube.

## Cube
To represent the cube in code form we have thought up two different methodes. Both these methodes are quite similar but don't handle the same.

### 3x3x3 Matrix
A 3x3x3 matrix that will contain all the cubies and the position of a cubie will be represented with a 3D vector e.g (1,1,1). Slight optimisation issue with this method-- “useless” cubies (center cubies) are a possible position vector.
### 3 3x3 Matrix
Essentially the same model as the 3x3x3 Matrix-- the difference lies in the fact that we're working on each layer individually in this model as oposed to the previous one.

## Cubie
### EdgeCubie

Edge Cubies are slightly easier to handle because they can have only two possible orientation-- the first color on the right or on the left of the face it is in. As the position of the cubie is determined by the parent class, it is always known and therefore the orientation is relative to the position.

### CornerCubie
Corner Cubies are slightly more complexe than Edge Cubies as they withhold three colors and therefore three possible orientations.
