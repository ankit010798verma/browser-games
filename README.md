# Browser Games

A collection of single-file browser games built with vanilla JavaScript and HTML5 Canvas. No frameworks, no dependencies — just open the file and play.

## Games

### Tic Tac Toe — `tictactoe.html`

Classic 3×3 grid game with two modes:

- **2 Players** — take turns on the same device
- **vs AI** — play against an unbeatable minimax opponent

Features score tracking across games, win highlighting, and a dark retro UI.

### Pixel Siege — `shooter.html`

Retro top-down shooter where you survive waves of enemies across 5+ levels.

**Controls**
| Input | Action |
|---|---|
| `WASD` / Arrow keys | Move |
| Mouse | Aim |
| Left click / hold | Shoot |

**Enemy types**
| Enemy | Description |
|---|---|
| Walker | Slow boxy robot, 2 HP |
| Runner | Fast triangle, 1 HP |
| Tank | Tough hexagon, 6 HP |

Difficulty scales each level — more enemies, faster spawns, higher speed. Endless mode kicks in after level 5.

## Running locally

Just open any `.html` file directly in a browser — no server needed.

```bash
open tictactoe.html
open shooter.html
```
