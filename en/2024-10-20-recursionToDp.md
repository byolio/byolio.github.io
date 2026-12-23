---
layout: post
title: From Recursion to DP
subtitle: A casual chat about the thought process behind implementing DP
date: 2024-10-20T00:00:00.000Z
author: Byolio
header-img: img/post_bg_recursionToDp.jpg
catalog: true
tags:
  - c++
  - algorithm
  - dp
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/10/20/recursionToDp/
---

> 🌐 [中文](https://www.byolio.blog/2024/10/20/recursionToDp/) | [English](https://www.byolio.blog/en/2024/10/20/recursionToDp/)

> Let's step into the world of DP

The test link for this chapter:  \
[https://leetcode.cn/problems/minimum-path-sum/description/](https://leetcode.cn/problems/minimum-path-sum/description/)  

## What is DP
`dp` stands for `Dynamic Programming`, translated into Chinese as `动态规划`. Its core idea is to break the original problem down into a series of overlapping subproblems, solve these subproblems step by step, and store their results to avoid repeated computation and improve algorithm efficiency. In essence, it is an algorithmic mindset of `trading space for time`. 

## The Correct Implementation Path for DP
Many people, as soon as they see `dp`, think of concepts like `overlapping subproblems`, `optimal substructure`, and `no aftereffect`. Although these are very important, they don't actually help much when we are just starting to learn. \
The real learning path for `dp` should start from the `recursion` we are most familiar with and move toward `dp`. \
Below I will show the complete implementation approach from `recursion` to `dp`, using a 2D `dp` problem from `leetcode` as an example:

*1. Start with the initial recursive implementation* \
This is a very simple recursive implementation; I'll go straight to the code:
```c++
#include<climits>
#include<algorithm>
// Recursive processing
class Solution {
public:
    int n, m;
    // Work backwards from the destination
    int f(vector<vector<int>>& grid, int i, int j)
    {
        if (i == 0 && j == 0) return grid[0][0];
        int up = INT_MAX;
        int left = INT_MAX;
        if (i - 1 >= 0)
        {
            up = f(grid, i - 1, j); // Move up one step
        }
        if (j - 1 >= 0)
        {
            left = f(grid, i, j - 1);   // Move left one step
        }
        return grid[i][j] + min(up, left);
    }
    int minPathSum(vector<vector<int>>& grid) {
        n = grid.size();
        m = grid[0].size();
        return f(grid, n - 1, m - 1);
    }
};
```
![recursion](https://cdn.jsdelivr.net/gh/byolio/mytc@main/img/recursion.png)

As you can see, the design approach is fine, but the execution speed is very slow, so we need to optimize it with `dp`.\
\
*2. Implement `dp` using `memoized search`* \
I decided to use a `2D dp array` for dynamic programming during `recursion`, caching the result for each cell, and using `memoized search` to avoid repeated computation.
```c++
#include<algorithm>
#include<climits>
class Solution {
public:
    // Memoized search
    vector<vector<int>> dp;
    int n, m;
    int f(vector<vector<int>>& grid, int i, int j)
    {
        if(dp[i][j] != -1)
        {
            return dp[i][j];
        }
        int ans;
        if(i == 0 && j == 0)
        {
            ans = grid[0][0];
        }
        else
        {
            int up = INT_MAX, left = INT_MAX;   // Ensure that when one side is invalid, the other side is valid
            if(i - 1 >= 0) 
            { up = f(grid, i - 1, j); }
            if(j - 1 >= 0)  
            { left = f(grid, i, j - 1); }
            ans = grid[i][j] + min(up, left);
        }
        dp[i][j] = ans;  // First assignment to dp[0][0]
        return ans;
    }
    int minPathSum(vector<vector<int>>& grid) {
        n = grid.size();
        m = grid[0].size();
        dp = vector<vector<int>>(n, vector<int>(m, -1));
        return f(grid, n - 1, m - 1);
    }
};
```

![Memoized search](https://cdn.jsdelivr.net/gh/byolio/mytc@main/img/post-dp-1.png)

As you can see, the execution speed is much faster, but each `recursive` call incurs function-call overhead, including parameter passing, stack operations, and so on, so we need to keep optimizing.\
\
*3. Implement `dp` with `strict positional dependency`* \
Based on the `dp` implementation approach above, we can see that `dp[i][j]` only depends on `dp[i-1][j]` and `dp[i][j-1]`, so we can associate these `dp` positions and then use `for` loops to implement `dp`.
The code is as follows:
```c++
#include<algorithm>
#include<climits>
class Solution {
public:
    int n, m;
    vector<vector<int>> dp;
    int minPathSum(vector<vector<int>>& grid) {
        n = grid.size();
        m = grid[0].size();
        if( n == 1 && m == 1)
        {
            return grid[0][0];
        }
        dp = vector<vector<int>>(n, vector<int>(m, INT_MAX));  // 0 <= grid[i][j] <= 200
        dp[n - 1][m - 1] = grid[n - 1][m - 1];
        for(int i = n - 1; i >= 0; --i)
        {
            for(int j = m - 1; j >= 0; --j)
            {
                if(i - 1 >= 0) dp[i - 1][j] = min(dp[i - 1][j], dp[i][j] + grid[i - 1][j]);  // Up
                if(j - 1 >= 0) dp[i][j - 1] = min(dp[i][j - 1], dp[i][j] + grid[i][j - 1]);  // Left
            }
        }
        return dp[0][0];
    }
};
```

![Strict positional dependency](https://cdn.jsdelivr.net/gh/byolio/mytc@main/img/post-dp-3.png) 

As you can see, the code using `strict positional dependency` becomes simpler and more efficient, but its memory consumption is still too high, so we can proceed to the next optimization\
\
*4. Implement `dp` with space optimization* \
We can notice in the above code that later on, dp only uses `dp[i-1][j]` and `dp[i][j-1]`, so we can use two `1D dp arrays` instead of a `2D dp array` to achieve space optimization.
```c++
// Use two dp arrays to roll the 2D dp and compress space
#include<algorithm>
#include<climits>
class Solution {
public:
    int n, m;
    vector<int> dp1;
    vector<int> dp2;
    int minPathSum(vector<vector<int>>& grid) {
        n = grid.size();
        m = grid[0].size();
        if (n == 1 && m == 1)
        {
            return grid[0][0];
        }
        dp1 = vector<int>(m, INT_MAX);  // 0 <= grid[i][j] <= 200
        dp2 = vector<int>(m, INT_MAX);
        dp1[0] = grid[0][0];
        for (int i = 1; i < m; ++i)   // Initialize dp1
        {
            dp1[i] = dp1[i - 1] + grid[0][i];
        }
        for (int i = 1; i < n; ++i)
        {
            dp2[0] = dp1[0] + grid[i][0];
            for (int j = 1; j < m; ++j)
            {
                dp2[j] = min(dp1[j], dp2[j - 1]) + grid[i][j];
            }
            dp1 = dp2;
        }
        return dp1[m - 1];
    }
};
```

![post-dp-4](https://cdn.jsdelivr.net/gh/byolio/mytc@main/img/post-dp-4.png)

As you can see, the space-optimized code consumes less storage and also saves memory.

## Summary
From `recursion` to `dp`, I believe this is the most authentic implementation approach for `dp`. In fact, the implementation approach of `dp` is not difficult, but to truly master the implementation approach of `dp`, you still need to think more, summarize more, and practice more.


