# CI2026_lab6 – Wumpus with Z3

## Video

https://drive.google.com/file/d/1pzSxbWsxf-A9DPcvgwxGaz4_we9ZZkcw/view?usp=sharing

## Description 

Guide an agent through a dark 4x4 cave using the Z3 solver to reason about what it perceives: grab the gold and
climb out without falling into a pit or meeting the wumpus. Everything is in `lab6.ipynb`.

## Formulation

- **Cave**: squares are `(row, column)`, from 1 to 4, with the rows counted from the bottom. The agent starts at
  (1,1), facing east.
- **Percepts**: a set of strings, never the position: `stench` (wumpus next to it), `breeze` (pit next to it),
  `glitter` (gold here), `bump` (wall), `scream` (wumpus killed), `at_start`.
- **Actions**: `fwd`, `turn_l`, `turn_r`, `grab`, `shoot`, `climb`.
- **Score**: +1000 for climbing out with the gold, −1000 for dying, −1 for every action, −10 for the arrow.

## The agent

- **Knowledge base**: a Z3 solver with two boolean variables per square, `P_r_c` (pit) and `W_r_c` (wumpus).
  It starts with "no pit and no wumpus in (1,1)", "exactly one wumpus" and "the wumpus is never in a square with a
  pit".
- **Telling**: in every square the agent enters it adds that the square has no pit (and no living wumpus), that
  there is a breeze if and only if a neighbour has a pit, and a stench if and only if a neighbour has the wumpus
  (while the wumpus is alive).
- **Asking** (`is_entailed`): the knowledge base entails a fact when its opposite is impossible (`unsat`). A square
  is safe when "no pit" and "no wumpus" are both entailed.
- **Memory**: where the agent believes it is and where it is facing (counted from its own actions), the visited
  squares, the gold and the arrow.

The agent decides, in this order:

| Situation | Action |
|---|---|
| glitter | grab the gold |
| has the gold | go back to (1,1) through visited squares and climb out |
| a safe square not visited yet | go to the nearest one |
| the wumpus position is entailed | go to a visited square on the same row or column, face it and shoot |
| a square has no pit for sure, only the wumpus may block it | shoot at it in the same way: after the shot it is safe |
| nothing else | go back to (1,1) and climb out without the gold |

## Results

| Cave | Won | Died | Gave up | Score |
|---|---|---|---|---|
| example cave (wumpus (3,1), gold (3,2), pits (1,3), (3,3), (4,4)) | yes, in 18 actions | no | no | 982 |
| 2000 random caves, no breeze at the start | 1301 | 0 | 699 | mean 627.87 |
| 2000 random caves, breeze possible at the start | 857 | 0 | 1143 | mean 413.57 |

- Random caves: every square except the start has a pit with probability 0.2. The wumpus and the gold are on two
  different free squares; the wumpus may be next to the start.
- The two settings differ in (1,2) and (2,1), the squares next to the start. In the first they never have a pit, so
  there is never a breeze at the start. In the second they can have one, and 720 of the 2000 caves start with a
  breeze: no square can be proven free of pits, so the agent climbs out at once. Without those caves it wins 857 of
  1280 (67%), about the same as in the first setting (65%).
- The agent never dies: it only enters squares that Z3 proves safe.
- Z3 proves more than "safe" or "not safe": in the example cave, after three squares, it proves the pit in (1,3) and
  the wumpus in (3,1). Knowing where the wumpus is, the agent can shoot it and reach the squares behind it.
- When nothing safe is left it goes home and climbs out without the gold. In some caves the gold cannot be reached
  at all, in others it cannot be reached without taking a risk.


## Credits

- AI assistance: All ideas, design decisions, and core implementations are my own. AI was used to refine the code, improve readability, and enhance the clarity and structure of this README.
