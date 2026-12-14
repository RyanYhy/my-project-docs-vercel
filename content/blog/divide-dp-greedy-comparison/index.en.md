---
title: "Divide and Conquer, Dynamic Programming, and Greedy"
linkTitle: Divide, DP, Greedy
description: "Recursion is a tool and the three methods are ideas. Separate divide and conquer, dynamic programming, and greedy by whether subproblems overlap and whether choices ever backtrack."
date: 2026-11-22
lastmod: 2026-12-14
draft: false
tags: [study notes, algorithms, divide and conquer, dynamic programming, greedy]
---

Divide and conquer, dynamic programming, and greedy show up together all the time—and usually get tangled up with recursion—making it easy to blank out when facing a new problem. One line clears up most of the confusion: **recursion is only a coding technique (a tool), while divide and conquer, dynamic programming, and greedy are problem-solving ideas**. Telling the three ideas apart comes down to **whether subproblems repeat, and whether each step's choice ever looks back**.

![Divide and conquer, dynamic programming, and greedy: three roads at a crossing](cover.png)

## Separate Recursion First: Tool vs. Idea {#tool-and-idea}

Recursion is just a way to write code: a function calls itself. Divide and conquer can be written recursively, and dynamic programming can be written as recursion with memoization. Seeing a recursive function does not tell you which idea is underneath. Setting the tool aside, here is how the three ideas themselves differ.

## What Each Idea Solves {#three-ideas}

### Divide and Conquer: Split Independent Work, Then Merge {#divide}

The core of divide and conquer is **splitting the problem**. You break the original problem into smaller subproblems of the same structure that are independent (non-overlapping), solve each one, and merge the results.

It fits large inputs where the split halves do not interfere with each other and merging stays cheap relative to what the split saves. In the closest-pair problem, for instance, the merge step only checks a few points inside a narrow strip around the dividing line, keeping each level linear—a step covered in [Quoit Design](../quoit-design-closest-pair/).

### Dynamic Programming: Cache Subproblems to Eliminate Repeated Work {#dp}

When splitting a problem produces many overlapping subproblems, plain recursion ends up solving the exact same state over and over. The core of dynamic programming is **eliminating repeated computation**: save each subproblem's result and look it up next time.

Dynamic programming requires two conditions: overlapping subproblems and optimal substructure (an optimal solution to the whole problem can be built from optimal solutions to its subproblems). That makes it a natural fit for finding extremes, counts, or feasibility when plain recursion would repeat massive work.

### Greedy: Take the Local Best and Never Look Back {#greedy}

Greedy does not rely on splitting and combining subproblems. It walks forward along one path, picks the local optimum at every step, and never revisits an earlier decision.

Because it never backtracks, greedy demands a stricter guarantee: every local best must lead to the global best. When that premise breaks, greedy still produces a valid answer, just not necessarily an optimal one.

## How to Pick When Facing a Problem {#compare}

Standing in front of a concrete problem, the decision tree is straightforward:

- First check whether splitting creates **overlapping subproblems**: if they stay independent and merging is cheap, use divide and conquer; if they overlap heavily and recursion repeats work, store the answers and use dynamic programming.
- If the problem does not need subproblem combination and you can commit to the best local move at each step, verify first that local optimality implies global optimality—if it holds, go greedy.

Separate recursion from the underlying idea, then cut along those two questions—do subproblems overlap, and do choices ever backtrack—and the three methods stop blurring together.
