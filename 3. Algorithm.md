# Fridrich's method (CFOP)

## 1. Intro

The cube resolution algorithm we are going to implement was invented by Jessica Fridrich because its the favorited algorithm by most “speed cubers” (people who spend attrocious amounts of time learning to resolve cubes as fast as possible) for its incredible efficiency and its moderate difficulty to learn. The main problem with this algorithm is that it requires to know a lot of different sequences of moves that are difficult to master. Thankfully, computers can handle this “knowledge” and shouldn't be an issue for our program.

## 2. Notation

First, we have to define a precise notation for the moves on the cube. There already exists a standard notation used by mathematicians and people who study the cube and there is no need to re-invent the wheel, so we will use that notation.

In short
>Moves are defined by the initials of the face it has to be executed in. For instance, the move 	U means that the Up face (relative to the way the cube is held) has to turn a quarter turn 	clockwise, and the move U' is a counter-clockwise turn of the Up face. Furthermore, the U2 	move represents two clockwise quarter turn moves of the Up face.

## Moves

To handle the sequences of moves the program will have methods that take as parameters a string withholding the list of moves. This means that we will have to code a decoder so that a string containing “F U R U' R' F'” actually performs the correct set of moves: F followed by U, followed by R, followed by etc. We will also implement each move individually, as there are only 18 possible moves on a cube {F, F', F2, U, U', U2, R, R', R2, L, L', L2, D, D', D2, B, B', B2} and considering FURLDB(2) are simply FURLDB launched twice, then there really only are 12 moves to code.

## How it works

This section explains the Fridrich algorithm, how it works, and how we will implement it.

### Step 1 - Cross

1.	Find  and assemble the 4 edge-corner paired cubies that belong to the bottom layer
2.	Move them to the bottom layer in the correct orientation

![](https://raw.githubusercontent.com/thomasroulin/TurboCubeSolver/master/Pictures/Fridrich%20Resolution/bottom_cross.png)

### Step 2 - F2L
1.	Find  and assemble the 4 edge-corner paired cubies that belong to the bottom layer
2.	Move them to the bottom layer in the correct orientation

![](https://raw.githubusercontent.com/thomasroulin/TurboCubeSolver/master/Pictures/Fridrich%20Resolution/F2L.png)

### Step 3 - OLL
1.	Determine the color of the upper layer
2.	Move and orient all the cubies to have their corresponding color facing the upper layer

![](https://raw.githubusercontent.com/thomasroulin/TurboCubeSolver/master/Pictures/Fridrich%20Resolution/OLL.png)

### Step 4 - PLL
1.	Move the cubies to their correct location

![](https://raw.githubusercontent.com/thomasroulin/TurboCubeSolver/master/Pictures/Fridrich%20Resolution/PLL.png)

# Bruteforce ! (Nice to have)
The Algorithm – Intelligent BruteForce (Nice to have)

According to recent research, a Rubik's Cube can be solved in 22 moves or less. Since a cube has 18 possible moves at any given time, that means that the total number of different possible states of a cube is aproximately 18^22 = 43,250,000,000,000,000,000. The logical approach would be to generate a recursive tree where each node would have 18 branches, the first layer is a solved cube, and there would be a maximum of 22 layer depths. The main issue with this technique is that working with that many leaves would require 18^22 x 20 objects to be placed in primary memory, and personal computers cannot hold that much information with current technology. Furthermore, this algorithm, considering each operation would take 1 second to be treated, would take 1,371,448,503,297 years to solve one cube. To solve the memory issue, a solution would be to work one branch at a time. As we do not know exactly how to reduce the amount of time required for this algorithm to work in a reasonable amount of time; we decided to leave this solution aside for now and if we have some time implement it for a 2x2x2 cube.
