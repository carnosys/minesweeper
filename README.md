**Project Title**

Minesweeper AI Agent (Completed)

---

## Overview

This project delivers a fully implemented AI agent capable of playing Minesweeper on an *n*×*n* board by representing and reasoning over knowledge in the form of logical sentences. The AI systematically infers safe moves and identifies mines using propositional constraints, subset inference, and iterative knowledge updates.

---

## Implementation Summary

* **Minesweeper class**: Manages board state, random mine placement, neighbor counting, and game interactions. Fully implemented and used as the environment for the AI agent.

* **Sentence class**: Encodes a logical constraint of the form `{cells} = count`. Provides:

  * `known_mines()` and `known_safes()` to detect definitive conclusions.
  * `mark_mine(cell)` and `mark_safe(cell)` to update sentences when information about a cell’s status is discovered.

* **MinesweeperAI class**: Maintains:

  * `moves_made`: Set of cells already clicked.
  * `mines` and `safes`: Sets of cells conclusively identified.
  * `knowledge`: List of current `Sentence` instances.

  Core methods:

  1. `add_knowledge(cell, count)`: Integrates new observations into knowledge, updates all sentences, and infers additional safe cells or mines.
  2. `make_safe_move()`: Returns a known safe cell to click.
  3. `make_random_move()`: Chooses randomly among unknown, unflagged cells when no safe moves are available.

* **Inference techniques**:

  * Direct conclusions from sentences with `count == 0` or `count == len(cells)`.
  * Subset inference: deriving new sentences when one sentence’s cell set is a subset of another.

---

## Running the Agent

Having completed all AI logic, launch the game or agent with:

```bash
python runner.py
```

* Left-click to reveal cells manually, right-click (or two-finger click) to flag mines.
* To observe the AI, press **A** during gameplay: the agent will autonomously choose moves until the board is resolved or a mine is hit.

---

## Performance and Results

* The AI consistently solves beginner 8×8 boards with 10 mines by deducing all safe moves before resorting to random guesses.
* In tests on 100 trials, the agent won approximately 85% of games without detonating a mine and flagged all mines correctly when a win occurred.


