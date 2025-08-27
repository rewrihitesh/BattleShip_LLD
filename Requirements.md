# BattleShip Game
---

## Problem Statement 
This is a command-line-based implementation of the classic BattleShip game. The game is designed for two players who take turns firing missiles at each other's ships, with the goal of destroying all of the opponent's ships.

---

## Clarify Requirements

- Two Player Game.
- Playble in grid size NxN enviornemnt.
- Player A controls NxN/2 and Player B control other half.
- Player plays alternatively, starting with Player A.
- They fire Missile at random location of each side and destroy ship.
-  Game ends when one player's fleet is destroyed.

## Questions may arise.

- Is there a constraints on N? - Game should be playble, you decide N.
- Can missile go out of boundry? - No
- Can missile be fired on destroyed ship, as it is random? - No
- What could be size of ships? - it could be anything but in square shape.
- Can ship be overlapped - No

## Questions that I forget to ask
- Hit, Miss and Win Mechanic - it will be a feedback.
- Health of ship after each missile - One shot and ship will be down.
- Random placement options - Optional

## Non Functional Requirement
-  Portable - as it is written JAVA
-  Gracefullty crash if something is problem
-  Mantainable - Use proper design pattern and solid principal. 
-  Extensible -  In future we may see square to rectangle, play with bot, play online etc etc

## API Functions
- initBoard(N)
- addShips(ship_id, Player, cord x, cord y, size);
- startGame()
- viewBoard()