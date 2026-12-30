# First Year Game

This was my first game project, a small tower defense game. I made it in Java during my first year at university, for the CMPE 114 course.

Enemy ships follow a path across the map and try to reach the black hole at the end. You place laser towers next to the path to stop them.

![Second map](docs/map2.png)

## How to play

- You start each level with 100 health and 10 coins.
- Click a tower in the shop, then click an empty tile to place it. You can't build on the path.
- Each enemy you destroy gives you 5 coins.
- Every enemy that reaches the black hole costs you health. At 0, it's game over.
- Click the trash can to drop the tower you're holding.

| Tower | Price | Damage |
|---|---|---|
| 1 | 10 | 2 |
| 2 | 30 | 4 |
| 3 | 75 | 10 |

There are three maps. You need 10, 20 and 30 kills to clear them, and the enemies get faster on each one.

![Third map](docs/map3.png)

## Running it

You need Java 16 or newer. Run this from the main project folder, otherwise the game can't find its images, maps and music:

```bash
java -cp bin Frame
```

The game window doesn't open right away. Type `P` in the terminal and press Enter to start. You can also type `S` to stop the music, `R` to rewind it, and `Q` to close the menu.

If you change the code, compile it again with:

```bash
javac -encoding UTF-8 -d bin src/*.java
```

It's built with plain Java (Swing and AWT), with no extra libraries.
