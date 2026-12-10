# ShikakuGrid — Prime-Number Locking & Corner Partitioning Drills for Shikaku Logic Puzzles

[Shikaku](https://en.wikipedia.org/wiki/Shikaku) is a grid-partitioning logic puzzle where every numbered clue must belong to exactly one axis-aligned rectangle whose area equals that clue. Unlike trial-and-error guessing, disciplined solvers clear 10x10 and 15x15 boards purely through deterministic geometric deduction.

## Three Core Deduction Patterns to Drill

1. **Lock prime clues first:** A clue whose value is a [prime number](https://en.wikipedia.org/wiki/Prime_number) (such as 5, 7, 11, or 13) can only form a 1×N horizontal or N×1 vertical strip—usually forcing an immediate unique orientation near borders or neighbor clues.
2. **Claim dead-end corners:** Whenever an empty corner cell can only be reached by one numbered clue without colliding with other numbers, that rectangle's boundary is forced immediately.
3. **Eliminate impossible factor pairs:** A clue of 12 inside a narrow 2-cell corridor cannot form 3×4; ruling out blocked factorizations quickly exposes forced 2×6 or 1×12 walls.

## Size Progression for Speed & Accuracy

| Board Size | Focus Skill | Target Solve Style |
| --- | --- | --- |
| 5×5 & 7×7 | Corner claims & prime strips | Zero-undo mental scanning |
| 10×10 | Multi-factor corridor pruning | Border-inward deduction |
| 12×12+ | Dead-zone avoidance | Counting parity & remaining empty pockets |

## Unlimited Practice Grids

To drill timed 5×5 through 15×15 boards with clean rectangle dragging and instant mistake checks, open the [ShikakuGrid unlimited practice board](https://shikakugrid.online/practice).
