# Sudoku CSP Solver: Backtracking & Arc Consistency

## Overview
An interactive Sudoku solver modeled as a Constraint Satisfaction Problem (CSP). Developed for the Artificial Intelligence course within the Computer and Communications Engineering program at Alexandria National University. The entire application is contained within a single, dependency-free HTML file, featuring interactive play modes and a live arc-consistency trace.

## Sudoku as a Constraint Satisfaction Problem
* **Variables:** The 81 individual cells of the 9x9 grid.
* **Domains:** The set of candidate digits (1-9) that may legally occupy an empty cell.
* **Constraints:** The all-different rule, which dictates no digit may repeat within a row, column, or 3x3 box. These constraints form 1,620 directed arcs (peer-pairs) across the grid.

## Algorithms Implemented
1. **Backtracking Search:** A depth-first search (DFS) through partial assignments. It utilizes the Minimum Remaining Values (MRV) heuristic to pick the most-constrained variable first, dramatically pruning the search space.
2. **Arc Consistency (AC-3):** Enforces consistency across the board by running a `REVISE` step on every arc. If a cell's domain shrinks, all arcs pointing into that cell are re-enqueued until the board stabilizes.
3. **AC-3 + Backtracking (Hybrid):** The most efficient solver mode. It applies AC-3 first to shrink domains, then relies on MRV Backtracking to instantly finish the rest of the board.
4. **Unique Puzzle Generation:** Creates random puzzles by fully filling a grid via randomized backtracking, then strategically removing cells while validating that the puzzle maintains exactly one unique solution.

## Features
* **Zero Installation:** Runs directly in any modern web browser (Chrome, Firefox, Edge, Safari).
* **Three GUI Modes:** Includes an Auto-solve mode, an Input mode to validate and solve custom typed puzzles, and an interactive Play mode featuring live constraint checking.
* **Live AC-3 Trace:** A dedicated panel that outputs every domain reduction step in real-time, alongside a visual tab displaying the grid's reduced domains.
* **Performance Statistics:** Calculates and displays backtrack steps, solve time (in milliseconds), AC-3 revisions, and the total number of blank cells.

## Installation and Usage
1. Clone this repository to your local machine.
2. Open the `sudoku.html` file directly in any modern web browser. No compilation, servers, or external libraries are required.

## Project Author
* Mohamed Alaa Eldeen Taha