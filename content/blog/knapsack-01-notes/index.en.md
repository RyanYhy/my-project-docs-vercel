---
title: "0-1 Knapsack Approach, Explained"
linkTitle: "0-1 Knapsack Approach"
description: "Walking through 0-1 knapsack from backtracking to a 2D dp table, then explaining why longest increasing subsequence needs only a 1D array."
date: 2026-12-06
lastmod: 2026-12-14
draft: false
tags: [study notes, algorithms, dynamic programming, 0-1 knapsack]
---

In [Plain DP Approach, Explained](../house-robber-dp-notes/), a single index described every state, so a 1D array was enough. Moving to 0-1 knapsack adds a second dimension, `dp[i][j]`. After working through it, another question stuck with me: **if multiple conditions are involved either way, why does 0-1 knapsack need a 2D array while longest increasing subsequence gets by with 1D?**

This post traces 0-1 knapsack from backtracking to its 2D table first, then answers what actually determines the dimension of a DP array.

![An open backpack, a few items of different sizes, and an empty table](cover.png)

## 0-1 Knapsack: Why the State Gains a Dimension {#from-brute}

The setup: you have n items, where item i has volume `w[i]` and value `v[i]`. Each item can be chosen at most once. Find the maximum total value without exceeding capacity c.

Brute force tries taking or skipping every item, running in O(2^n). Using the same backtracking mindset as plain DP, notice what changed from climbing stairs: instead of just tracking which step you are on, describing a subproblem here requires two pieces of information at once—how many items you may choose from (`i`), and how much capacity remains (`j`).

In short, **the dimension of a DP array depends on how many state variables are needed to describe a subproblem.**

Writing that into backtracking for the first i items and capacity j, item i is either skipped (`dfs(i-1, j)`) or taken when `j >= w[i]` (reserving `w[i]` capacity and adding `v[i]`):

```text
dfs(i, j) = max(dfs(i-1, j), dfs(i-1, j - w[i]) + v[i])
```

Turning that bottom-up brings us back to defining and initializing the table. `dp[i][j]` still tracks an optimal value with optimal substructure:

- `i`: choosing from the first i items;
- `j`: current backpack capacity j;
- `dp[i][j]`: maximum value obtainable from the first i items within total volume j.

The recurrence follows directly: when `j >= w[i]`, `dp[i][j] = max(dp[i-1][j], dp[i-1][j - w[i]] + v[i])`; otherwise you can only take `dp[i-1][j]`.

A small table makes the fill order obvious. Take 3 items and capacity 5, with `(volume, value)` pairs `(2,3)`, `(3,4)`, and `(4,5)`:

![Example 2D dp table for 0-1 knapsack](dp-table.png)
{caption="The 2D dp table iterates from top-left to bottom-right. Gray cells are initialization. Orange is the answer dp[3][5]=7."}

With zero capacity or zero items, value must be 0, so row 0 and column 0 initialize to 0. Filling from top-left to bottom-right lands the final answer at `dp[n][c]`.

## Why Longest Increasing Subsequence Does Not Need 2D dp {#lis-doubt}

Following “two conditions mean 2D” raises an immediate doubt. [LeetCode 300, Longest Increasing Subsequence (LIS)](https://leetcode.cn/problems/longest-increasing-subsequence/)—find the length of the longest strictly increasing subsequence in `nums` (for `[10,9,2,5,3,7,101,18]`, `[2,3,7,101]` gives length 4)—also seems to involve two things: considering prefixes from 0 to i-1, and knowing the current largest value. Why does the classic solution use only a 1D array?

Here is the distinction: **a problem does not need one dimension per condition—it only needs a dimension for each condition that must vary independently to uniquely identify a subproblem.**

Look at the standard LIS definition:

```text
dp[i] = length of the longest increasing subsequence ending at nums[i]
```

By baking **ending at `nums[i]`** straight into the definition, you no longer track “what is the largest number so far” as a free variable—the tail value is pinned to `nums[i]`. Once that second condition is fixed, the extra dimension disappears.

Maximum subarray sum uses the exact same move: defining `dp[i]` as the maximum subarray sum ending at `nums[i]` fixes the endpoint so one dimension is enough.

## A Checklist for Future DP Problems {#checklist}

Running through these four steps keeps DP dimensions from getting muddled:

1. **Define the subproblem**: what exact value are you solving for?
2. **Identify the state**: what information together uniquely determines that subproblem?
3. **Judge the dimension**: which pieces must vary and be stored independently, and which can be pinned inside the definition?
4. **Find the transition**: which already-computed states feed into the current one?
