# Graphic representation of the Cube
Considering the program has to take an unresolved cube and outputs the solution, we have decided to divide the graphical aspect into two different sections: input and output. The input mechanism is used so that the user can input each color individually on the cube's surface, whereas the output will show each move using arrows and then execute the move to prepare the cube for the next move.

## Input

<table style="width:100%">
  <tr>
    <td>
         A Rubik's Cube consists of, in fact, 26 smaller 'cubies' as oposed to 54 colored stickers; this means            that when a move is executed, there are 8 cubies that rotate around the central cubie. As illustrated in the image on the right.

   </td>
    <td rowspan = "2">
         ![Rubik's Move](https://github.com/thomasroulin/TurboCubeSolver/blob/master/Pictures/Rubik'sMove.png "Rubik's cube movement")
    </td>
  </tr>
  <tr>
    <td>
       As shown, the yellow, red, and blue axes (each colored by the central cubie of that face) do not move, only the up “U” face has turned counterclockwise “U'”. Subsequently, the orange and two yellow stickers on the blue, frontal face “F” in the first image end up in the same order on the red, right face “R”.
    </td>
  </tr>

As shown, the yellow, red, and blue axes (each colored by the central cubie of that face) do not move, only the up “U” face has turned counterclockwise “U'”. Subsequently, the orange and two yellow stickers on the blue, frontal face “F” in the first image end up in the same order on the red, right face “R”.

![Rubik's Input](https://raw.githubusercontent.com/thomasroulin/TurboCubeSolver/master/Pictures/input_cube.png)

This T-shape represents the cube in two dimensions where L,F,R,B,U, and D represent the faces on the user's Left, Front, Right, Back, Up, and Down respectively. The contextual menu with the six colors apears when the user right clicks on a square and they can select the color that is availabl for that square; if the red-blue edge already exists, the only other combination of colors for edge cubies associated to the red color are red-green, red-white, and red-yellow because the adjactent faces to the red face are blue, green, white, and yellow. So, the menu will contain only the remaining possible colors.

## Output
The program will then take the state of the cube and the algorithm (look at the Algorithm section) will solve and output the set of moves. These moves will then be shown one after the other on the graphical interface. Now, as the input isn't very representative of a 3D cube, and as we have decided not to use three dimentional graphics, we had to find a compromise of both dimentions.

### 1. The isometric view
The first idea we came up with is using isometry. “Isometric” refers to some form of parallel projection where the viewpoint is rotated slightly to reveal other facets of the game environment than are visible from a top-down perspective or side view, thereby producing a three-dimentional effect. As defined by wikipedia, but it is simpler to say that an isometric view is a projection of a three dimentional object on a two dimentional plane.

![](https://github.com/thomasroulin/TurboCubeSolver/blob/master/Pictures/cube_output.png)

### 2. The 2D view
The second idea was to show the desired face of a cube, that means there is no 3D or a resemblance to a 3D cube. The user would be able to rotate and show the face they would like to see.

![](https://github.com/thomasroulin/TurboCubeSolver/blob/master/Pictures/cube_output_2.png)

Both these solutions have a problem though; holding a cube in your hand makes it very easy to look at any face of the cube and navigating through the cube to properly see each face is quite problematic when working in two dimentions-- there will always be three or more faces that you cannot see. Working with transparency could be a solution but the problem with that is that it can confuse the user more than it will help.

So, we are considering working with isometry. It makes more sense to work like that because the user will understand very well how to hold the cube in his hand with respect to the image the program is outputting.
