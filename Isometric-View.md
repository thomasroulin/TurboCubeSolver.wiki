# Diamond approach
As said in the [Graphic Representation of the Cube](https://github.com/thomasroulin/TurboCubeSolver/wiki/1.-Graphic-representation-of-the-Cube) we will draw the cube with an isometric system.

The main advantage of this _diamond_ approach is that we just need two `for` statements to draw the cube. On the otherside, the x and y coordinates increase in diagonal which might make it more difficult to understand.

## Coordinates
Here's a first example of how the coordinates increase in an isometric system.
![](https://github.com/thomasroulin/TurboCubeSolver/blob/master/Pictures/Isometric/points.PNG)

#IsometricCubeWidget
This widget will display the actual state of the cube.

## Constructor
The constructor take in parameters the CubeColor grid, a 18x3 array.

## Display
Then it display the state of the cube like below in the v0

![](https://github.com/thomasroulin/TurboCubeSolver/blob/master/Pictures/Isometric/IsometricCubeWidget_v0.png)