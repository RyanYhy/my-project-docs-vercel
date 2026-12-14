---
title: "Plain DP Approach, Explained"
linkTitle: "Plain DP Approach"
description: "Using LeetCode 198 House Robber to trace plain 1D DP from backtracking to bottom-up array design, answer indexing, and whether rolling-variable space optimization is worth it."
date: 2026-12-03
lastmod: 2026-12-14
draft: false
tags: [study notes, algorithms, dynamic programming, leetcode]
---

In [Divide and Conquer, Dynamic Programming, and Greedy](../divide-dp-greedy-comparison/), the core of dynamic programming came down to eliminating repeated computation. Yet when solving a concrete problem, writing the recurrence is rarely the only snag—what usually trips you up are the next two steps: **how to define the dp array, how far to compute, and which entry to return; and whether squeezing the array into rolling variables is actually worth it.**

This post walks through a plain 1D DP workflow using [LeetCode 198, House Robber](https://leetcode.cn/problems/house-robber/): a street has a row of houses with cash `nums`, adjacent houses share an alarm so you cannot rob both on the same night, and you want the maximum haul without triggering the alarm (for `[2,7,9,3,1]`, the answer is 12 by robbing houses 1, 3, and 5).

![A row of houses along a street and a small robot with a notebook](cover.png)

## From Backtracking to the dp Array {#from-backtrack}

Start by thinking with backtracking, usually anchored at the start or the end where states are easiest to read. Think of climbing stairs: the next state depends only on the previous state, not on which route got you there.

In House Robber, the current state can only come from the previous house or the one before it, so `dfs(i)` depends only on `dfs(i-1)` and `dfs(i-2)`. Since we want a maximum, optimal substructure holds—maximums build from earlier maximums. Skipping house i gives `dfs(i-1)`; robbing house i adds `nums[i]` to `dfs(i-2)`. Take the larger of the two:

```text
dfs(i) = max(dfs(i-1), dfs(i-2) + nums[i])
```

Drawing a small state transition tree reveals the repeated work immediately. For n = 5, each node shows the state index, so 5 branches to 4 or 3, and so on:

![State transition tree for n = 5](dfs-tree-n5.png)
{caption="State transition tree for n = 5. Orange nodes are repeated subproblems."}

Here 3 is computed 2 times, 2 is computed 3 times, 1 is computed 5 times, and 0 is computed 3 times. Switching to a bottom-up dp array removes all of that repetition.

Then the real design questions show up: **how to define the dp array, how far to compute, and which value to return.**

My mental model is this: a dp array usually stores an optimal value (a max or min) maintained up to index i; its size typically matches the input array, though the exact entry to return still depends on what the end state represents. Here `dp[i]` is the maximum cash obtainable up to index i, with array size n. Starting from `dp[0] = nums[0]` and `dp[1] = max(nums[0], nums[1])`, we fill up to `dp[n-1]` and output `dp[n-1]`.

That drops time complexity from O(2^n) to O(n), at the cost of an O(n) dp array.

## Space Optimization: Whether to Simplify Further {#rolling}

Looking back at the finished recurrence, each step only reads the previous two states. In theory, keeping just two rolling variables—`before` and `before before`—brings space down to O(1).

Once you drop the array, though, figuring out the exact iteration count and which variable holds the final answer becomes another headache—without concrete indices, readability drops sharply. I do not have a cleaner trick here; similar to induction, I test a few small inputs by hand to spot the pattern linking input length n, loop iterations, and the output variable.

So my take is simple: **unless the problem specifically requires O(1) space, there is no reason to compress the dp array this far**—the small space savings are not worth sacrificing readability.
