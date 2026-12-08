---
title: "0-1 Knapsack Approach, Explained"
linkTitle: "0-1 Knapsack Approach"
description: "From brute force to a 2D dp array, fill in the definition of dp[i][j] and the recurrence, then explain why longest increasing subsequence does not need a 2D array."
date: 2026-12-06
draft: false
tags: [study notes, algorithms, dynamic programming, 0-1 knapsack]
---

On December 6 I went through the 0-1 knapsack approach. In [Plain DP Approach, Explained](../house-robber-dp-notes/) the state was one-dimensional. Here the state is decided by two kinds of variables. The essence can still start from backtracking, then return to how the dp array is designed.

![An open backpack, a few items of different sizes, and an empty table](cover.png)

## Problem {#problem}

0-1 knapsack: there are n items. Item i has volume `w[i]` and value `v[i]`. Each item can be chosen at most once. Find the maximum total value whose total volume does not exceed capacity (written as c).

## From Brute Force to 2D dp {#from-brute}

Brute force: every item has two choices, take it or leave it, so the time complexity is O(2^n).

So the basic solution for 0-1 knapsack opens a 2D array `dp[i][j]`. Compared with basic dp, the only change is that each state is decided by two kinds of variables. Climbing stairs only needed to record which stair you were on. Now you also need to record which of the first few items you can choose from, and the current backpack capacity. Every state is decided by these two variables.

That is: **the dimension of a DP array depends on how many state variables are needed to describe a subproblem.**

It can still start from backtracking, the same as in the plain dp notes. For the first i items and current capacity j:

`dfs(i, j) = max(dfs(i-1, j), dfs(i-1, j - w[i]) + v[i])`

Leaving item i is the left side. Taking item i needs to leave room for `w[i]`, then add `v[i]`. Taking it requires `j >= w[i]`.

Then the problem falls back on designing the dp array and deriving the recurrence. First, what should a dp value reflect? It still reflects an extreme-value problem (maximum value / minimum value / longest length / shortest length...). The values stored still need optimal substructure.

Here `dp[i][j]` is defined as:

- i means choosing from the first i items
- j means the current backpack capacity is j
- `dp[i][j]` means the maximum value obtainable by choosing from the first i items with total volume at most j

Still analogous to analyzing jump 1 or jump 2 on the stairs, here analyze taking item i or leaving item i. The recurrence is:

`dp[i][j] = max(dp[i-1][j], dp[i-1][j - w[i]] + v[i])` (when `j >= w[i]`; otherwise only `dp[i-1][j]`)

Drawing a 2D dp array helps. For example, 3 items and capacity 5, with volumes and values `(2,3)`, `(3,4)`, `(4,5)`:

![Example 2D dp table for 0-1 knapsack](dp-table.png)
{caption="The 2D dp table iterates from top-left to bottom-right. Gray cells are initialization. Orange is the answer dp[3][5]=7."}

The table iterates from the top-left to the bottom-right. First initialize the dp array: when the capacity is 0 or no item can be chosen, the dp value can only be 0, so row 0 and column 0 are all 0. The final answer is `dp[n][c]`.

## Why Longest Increasing Subsequence Is Not 2D dp {#lis-doubt}

After the above, another doubt comes up: why is the longest increasing subsequence problem not built as a 2D dp? It also seems to be made of two states:

1. now considering the numbers from 0 to i-1
2. what the current largest number is

Longest Increasing Subsequence (LIS): given an integer array `nums`, find the length of the longest strictly increasing subsequence. The subsequence does not have to be contiguous, but the relative order must be kept. For example, in `[10,9,2,5,3,7,101,18]`, one longest increasing subsequence is `[2,3,7,101]`, with length 4. The problem is on [LeetCode 300](https://leetcode.cn/problems/longest-increasing-subsequence/).

So this raises the question: **if a DP state needs several conditions, why do some problems use a 1D array and others a 2D array?**

The key is: **it is not that a problem involving several conditions must open that many dimensions. It depends on whether those conditions all need to be independent variables in order to uniquely determine a subproblem.**

The classic definition:

`dp[i] = the length of the longest increasing subsequence ending at nums[i]`

**Ending at nums[i]** does not record what the current largest number is. It directly requires that the subsequence must end at the current number. The second condition is fixed, so there is no need for an extra dimension.

The same is true for the maximum subarray sum problem: `dp[i]` means the maximum subarray sum ending at `nums[i]`. Once the ending position is fixed, one dimension is enough.

## When Meeting a DP Problem Later {#checklist}

When meeting a DP problem later, think about:

1. **Define the subproblem**: what exactly am I solving?
2. **Determine the state**: what information uniquely describes this subproblem?
3. **Judge the dimension**: among that information, which variables need to be traversed and stored independently?
4. **Find the transition**: which already-computed states can the current state come from?

## Summary {#summary}

In 0-1 knapsack each item is only taken or left, so brute force is O(2^n). A subproblem must remember both “the first few items” and “the current capacity,” so the basic solution opens a 2D `dp[i][j]`. The dimension of a DP array depends on how many independent state variables are needed to describe a subproblem, not on how many conditions the problem mentions in words. Longest increasing subsequence writes “must end at nums[i]” into the definition, fixes the second condition, and one dimension is enough.
