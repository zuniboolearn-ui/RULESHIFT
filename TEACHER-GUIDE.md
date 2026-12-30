# RULESHIFT — Teacher & Competition Guide

## Game overview

**RULESHIFT: Engineer the Rules** is an original algebra game in which the player is a Rule Engineer restoring a city whose systems depend on broken mathematical rules. The core gameplay is not a quiz or a conventional board-game race. Players construct a formula from a written engineering brief, then submit it to a simulation engine that tests several input values. A contract is certified only when every required output is correct and the formula stays within a component limit.

## Learning objectives

The game practises KS3 algebra skills:

- Forming expressions from written situations.
- Substituting values into expressions.
- Expanding brackets.
- Collecting like terms and simplifying expressions.
- Debugging and checking mathematical rules using multiple values.
- Understanding how a formula describes a relationship between variables.

## Rules of play

1. Read the district's written contract.
2. Build a formula using `x`, numbers, operations, and brackets. Players may type a formula or use the on-screen tiles.
3. The player has to stay within the contract's component limit.
4. Run the simulation. The game substitutes each listed input value into the formula.
5. All listed outputs must match for the district to be restored.
6. A correct formula earns 100 XP, plus an efficiency bonus for using fewer components. A first-try success without a hint earns an additional 25 XP.
7. A hint costs 5 XP. Incorrect attempts can be reviewed and retried in campaign mode.
8. In Engineer Duel, two players take turns on the same device and each gets one attempt per contract. Correct and efficient formulas earn duel points.

## Worked example

**Contract:** Each bus carries 3 passenger pods. There are already 4 passengers waiting. Let `x` be the number of buses and `y` the total number of passengers. Build a rule for `y`.

- Passengers from buses: `3x`.
- Passengers already waiting: `4`.
- Total: `y = 3x + 4`.

Check the rule:

| x (buses) | Calculation | y (passengers) |
|---:|---|---:|
| 1 | 3(1) + 4 | 7 |
| 3 | 3(3) + 4 | 13 |
| 5 | 3(5) + 4 | 19 |

The rule passes all three tests, so the Transport Grid is restored.

## Mission set and answer key

The answers below are example rules. Equivalent expressions are also correct when they satisfy all test inputs and the component limit.

| # | District / skill | Example answer | Test pairs (x → y) | Component limit |
|---:|---|---|---|---:|
| 1 | Transport Grid — forming expressions | `3x + 4` | 1→7, 3→13, 5→19 | 7 |
| 2 | Power Exchange — substitution and forming | `5x + 2` | 1→7, 2→12, 4→22 | 7 |
| 3 | Packaging Ward — expanding brackets | `2(x + 3)` or `2x + 6` | 1→8, 3→12, 5→16 | 8 |
| 4 | Repair Depot — collecting like terms | `5x - 4` | 1→1, 2→6, 4→16 | 5 |
| 5 | Waterworks — forming and brackets | `3(x + 2) - 1` | 1→8, 2→11, 4→17 | 9 |
| 6 | Skyline Network — debugging | `4x - 3` | 1→1, 3→9, 6→21 | 7 |
| 7 | Signal Bridge — division and substitution | `12/x + 5` | 2→11, 3→9, 4→8 | 9 |
| 8 | Central Core — mixed algebra | `2(2x) - 3` or `4x - 3` | 1→1, 3→9, 5→17 | 9 |

## What makes the game original?

The central mechanic is a **formula contract**: the player must engineer a general rule from a story, test it against several input/output pairs, and optimise it under a component limit. Algebra is the mechanism that operates the game world, rather than a question set attached to an unrelated game. The city restoration narrative, formula-construction workflow, simulation contracts, component constraints, and local Engineer Duel scoring form the game's own structure and rules.

## Suggested reflection prompts

After playtesting, the student can reflect on:

1. Which mission best helped you understand how a written situation becomes an algebraic expression?
2. Why is testing a formula with several input values more reliable than checking just one?
3. How did collecting like terms or expanding brackets help you simplify or understand a rule?
4. What change would make the next version more challenging or accessible?

## Known limitations of this prototype

- Engineer Duel is pass-and-play on one device; online multiplayer is not included.
- Campaign progress is saved in local browser storage and does not sync across devices.
- Formula checking uses numerical contract tests. In a formal assessment, students should also explain why their expression represents the situation, because a finite set of test values alone cannot prove two expressions are equivalent for every possible value.
