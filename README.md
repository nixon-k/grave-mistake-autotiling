# Grave Mistake: Auto-Tiling

Automatic wall, corner and door tiles for **Grave Mistake**, a 2D top-down dungeon game made by a team of five
(Software Engineering Project 1, Singapore Institute of Technology, Sep–Dec 2025).
I was the gameplay and audio programmer.

**Stack:** C · CProcessing (a C graphics and audio library) · Aseprite

> The team code lives in a private school repository. This page explains the technique and what I learned.

<img width="767" height="344" alt="image" src="https://github.com/user-attachments/assets/00b98473-14e6-4396-b767-245dc5b920f6" />
<img width="796" height="446" alt="image" src="https://github.com/user-attachments/assets/4df714a2-a5a0-4242-b2b2-35026a796541" />


## The problem
Levels are stored as a grid of numbers: 0 for floor, 1 for wall, 2 for door. Drawing every wall as the same block looked flat, and placing the right edge and corner piece by hand for every tile was slow and had to be redone whenever a layout changed.

## The constraints
- Walls are drawn **two tiles tall** (a brick face with dirt above), so a tile's sprite depends on what is two rows below it, not just next to it.
- Doors are two tiles wide and need matching left and right halves, plus a corner where they meet a wall.
- CProcessing only draws images. Tile selection, collision and map loading were all written by hand in C.

## What I built
A function that runs over every tile when a map loads:
1. **Floor tiles** pick between two path sprites and a rare stone sprite, for visual variety.
2. **Wall tiles** start as dirt (with a rare second dirt sprite). Rules then check the tile's **8 neighbours, plus the tiles two rows below**, and swap in the right piece: wall face, left or right wall end, side walls, and small or big corners. Later rules override earlier ones, so the most specific shape wins.
3. **Door tiles** check their left and right neighbours to pick the correct half of a two-tile door, and switch to open sprites when the door opens.

The tiler picks from **21 tile sprites**, which I also drew and edited in Aseprite. Each tile also stores whether it blocks movement and whether it's a door, for collision and enemy pathfinding.

## What failed, and what I changed
| What went wrong | Why | What I changed |
|---|---|---|
| Crashes or wrong tiles at the map's bottom and right edges | Neighbour checks read past the end of the map array | Guarded every check with the map size (e.g. `row < MAP_HEIGHT - 2` before reading `row + 2`) |
| Some rules fired when they shouldn't | Mixing `&&` and `\|\|` without brackets let the part after `\|\|` skip its safety checks | Gave each `\|\|` branch its own checks, and bracketed the door rules |
| The stone tile never appeared | A second block overwrote the random floor choice | Merged them into one block that picks between path, path variant and stone |

## What I'd change
- **Bitmask auto-tiling.** Give each of the 8 neighbours a bit, combine them into one number from 0 to 255, and look the sprite up in a table. That replaces ~20 order-dependent rules with one explicit, testable table.
- **A safe neighbour helper** that treats anything outside the map as wall, instead of repeating bounds checks in every rule.
- Doors currently only support two-tile-wide openings; a bitmask table would handle other sizes too.

## What happened
Designers draw a level as a grid of 0s, 1s and 2s, and get finished walls, corners and doors automatically, without placing edge pieces by hand.
