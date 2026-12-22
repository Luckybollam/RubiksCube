# Rubik's Cube Simulator and First-Layer Solver

**A Python exercise in modelling a 3x3 Rubik's Cube and solving it with a heuristic search. It simulates every face turn and solves the first layer (the cross and the four corners). It does not solve the full cube yet.**

## What it does

- **Simulates the cube:** stores all 6 faces as 3x3 grids of colors and implements face turns on all three axes, in both directions
- **Scrambles it:** applies random turns
- **Solves the first layer in two stages:**
  1. **Cross:** gets the 4 edges around the front center into place
  2. **Corners:** inserts the 4 first-layer corners with short move sequences

## How the solver works

Instead of following a fixed solving method, the solver **searches** for good moves:

1. A **scoring function** counts how close the cube is to the current goal. The cross score goes up to 8 (4 edge stickers on the front, plus 4 matching side stickers). The corner score goes up to 4.
2. Each step, the solver **tries every possible move**, scores the result, then undoes the move.
3. It **picks the move with the highest score** (a greedy hill-climbing search).
4. It **stores every cube state it has seen**, giving those a score of 0 so it doesn't loop back to them. Ties are broken randomly.
5. For the corner stage, the moves are **4-turn sequences** (one per corner slot) instead of single turns, so the cross isn't broken while corners are placed.

## Results

On 20 random 7-move scrambles, the solver finished the first layer within 10 seconds on 17 of them (85%). On the other 3 it got stuck, which is a known weakness of greedy search: it can reach a state where every move looks worse even though the goal is still a few moves away.

## Limitations and next steps

- **No last layer:** the middle and last layers aren't solved. The `CFOP()` method is a stub for the full solving method.
- **Greedy search can stall:** looking more than one move ahead (for example with breadth-first or A* search) would avoid most dead ends.
- **Middle-slice moves** exist in the simulator but aren't used by the scrambler or solver.

## Running it

Requires Python 3. There are no other dependencies.

```bash
git clone https://github.com/Luckybollam/RubiksCube.git
cd RubiksCube
python solver.py
```

The script scrambles a cube with 7 random turns, prints every face, solves the first layer, then prints the faces again.

## Cube layout

| Face | Side |
|---|---|
| 0 | Front |
| 1 | Right |
| 2 | Back |
| 3 | Left |
| 4 | Top |
| 5 | Bottom |

Moves are named by axis, layer and direction. `Y1L` turns the top layer left, `X3U` turns the right column up, and `Z1CW` turns the front face clockwise.

---

By [Likhith Bollam](https://www.linkedin.com/in/likhith-bollam)
