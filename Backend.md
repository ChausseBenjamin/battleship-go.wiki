title: Backend
---

When the time comes, I will describe how I
chose to design the backend and what is the terminology
behind my code.

# What is a player?
A player is a structure containing relevant information proper
to a person playing the game. Its structure goes as follows:

- primary
- target
- gains
- prey

## primary (player struct)
Primary is a 10x10x3 matrix containing a numerical version
of the board. This makes it easy to manipulate since
reading it's value only means retrieving numbers.
Its structure is a `[10][10][3]int` goes as follows:

- `[r][c]` The index of the coordinate point as follows: Row, Column
- `[r][c][0]` ID of the boat (These range from 0-4). This value is 6 for water.
- `[r][c][1]` Boat position. A boat is made of different shape. This asigns each
	coordinate a shape
    - 0: Water
    - 1: North pointing triangle
    - 2: South pointing triangle
    - 3: West pointing triangle
    - 4: East pointing triangle
    - 5: Vertical rectangle
    - 6: Horizontal rectangle
- `[r][c][2]` Tile status. 0 if the coordinate has never been hit, 1 if it has

## target (primary struct)
target is a 10x10x2 matrix containing a numerical version
of the board. This makes it easy to manipulate since
reading it's value only means retrieving numbers.
Its structure is a `[10][10][2]int` goes as follows:

- `[r][c][0]` Tile status. 0 if the coordinate has never been hit, 1 if it has
- `[r][c][1]` ID of the boat (These range from 0-4). This value is 6 for water.
All tiles here start with 6 since the player does not know what is underneath.

## gains (player struct)
gains is a simple [5]bool slice where the index of each element correspongs
with the ID of a boat. At first, all elements are `false`. When a boat is
totally sunk, it is considered a gain and the value is set to `true`. The game
ends when a player manages to get all elements of his gain slice to `true`.

## prey (primary struct)
prey is a simple pointer to the player struct of the opponent.
This allows the Hit method for example to only need x, y coordinates to work.
