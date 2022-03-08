#  Table of Contents

1. Controls

2. Puzzle Proper

# 1. Controls

The player can move the character after the last mole begins to "beep." Movement is done with the **arrow keys** or **WASD**. To attack one of the "moles", the player should be next to one and then whack it in the same order they displayed at the beginning of the level. This is done with the **left mouse button**.

# 2. Puzzle

The puzzle is both sequential and memory based. At the beginning of the level, at least four will appear and display their sequence in a random order, and the player has to hit each of them in that order to complete the level and advance. As the player advances, there will be two more "moles" that they will have to hit. If the player hits incorrectly at any time they will have to restart the level and the sequence will reset. The same if they run out of time (originally 30 seconds, but bumped up to 35 as the third level can prove to be difficult especially if the player gets unlucky and has moles that "beep" when they're across the room).

The player has three lives, listed as attempts, to complete each challenge.

A helpful way of remembering them is to think of each cell as a number in a grid. While this is not the exact order that the moles are loaded in, it mainly serves as a guide:

| 1st Column  | 2nd Column | 3rd Column |
| ------------- | ------------- | ------------- |
| 1  | 2  | 3 |
| 4  | PLAYER  | 5 |
| 6 | 7 | 8 |

The Moles are generated in this order, for reference, and using the indices 0-7 instead of 1-8:

| 1st Column  | 2nd Column | 3rd Column |
| ------------- | ------------- | ------------- |
| 3  | 2  | 1 |
| 4  | PLAYER  | 0 |
| 5 | 6 | 7 |