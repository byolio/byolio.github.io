---
layout: post
title: >-
  The Underlying Algorithmic Logic of Optimizing a Two-Dimensional Array into a
  One-Dimensional Array
subtitle: >-
  Understanding from the Essence Why Some Algorithms Can Optimize a
  Two-Dimensional Array into a One-Dimensional Array
date: 2025-1-24
author: Byolio
header-img: img/oneToTwoOptimize.jpg
catalog: true
tags:
  - c++
  - algorithm
  - algorithm optimization
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/01/24/oneToTwoOptimize/
---

> 🌐 [中文](https://www.byolio.blog/2025/01/24/oneToTwoOptimize/) | [English](https://www.byolio.blog/en/2025/01/24/oneToTwoOptimize/)

> This article mainly introduces the essential algorithmic logic of optimizing a two-dimensional array into a one-dimensional array.
> Test link: [https://www.luogu.com.cn/problem/P1048](https://www.luogu.com.cn/problem/P1048)

## Introduction
When encountering time-space tradeoff problems (dp, knapsack problems, subarray sum, etc.), we can optimize a one-dimensional array into variables, a two-dimensional array into a one-dimensional array, a three-dimensional array into a two-dimensional array, and so on. \
Among them, converting a two-dimensional array into a one-dimensional array is the most common. Therefore, starting from the essential algorithmic logic of optimizing a two-dimensional array into a one-dimensional array, this article introduces how to optimize a two-dimensional array into a one-dimensional array.

## Why optimize a two-dimensional array into a one-dimensional array
Optimizing a two-dimensional array into a one-dimensional array reduces the space complexity from O(n * m) to O(m) or O(n), improving program space utilization. When the amount of data and values are large, it can greatly save space and disk I/O read/write time, improving program execution efficiency.

## Why a two-dimensional array can be converted into a one-dimensional array
Essentially, this is because during the use of a two-dimensional array, it is traversed row by row, and it has a non-returning property. Therefore, its previous data will not be used in later traversal, so we can replace and overwrite the unused data with subsequent data, thereby optimizing the two-dimensional array into a one-dimensional array. \
Similarly, as long as an array has the non-returning property, it can be optimized: a one-dimensional array can be optimized into variables, a three-dimensional array into a two-dimensional array, a four-dimensional array into a three-dimensional array, and so on.

## What is handled during the optimization of a two-dimensional array into a one-dimensional array
What is handled is the dependency relationship among elements in the two-dimensional array, that is, the dependency relationship between rows and between elements in each row. In a two-dimensional array, we often need to copy the elements of the previous row and use them as dependencies for basic operations. Therefore, in a one-dimensional array, we can retain the elements processed in the previous row, provided they are not overwritten by new data, so that they can serve as dependencies for the next row. In problems with more complex dependencies, we can use two one-dimensional arrays for rolling optimization. In cases with sequential dependencies, we can even use a single one-dimensional array and implement optimization through forward/backward sequential dependencies, greatly saving space.  \
Because what it uses is mostly dependency relationships, the same as the strict position dependency method, it is used as a space optimization scheme in algorithms implemented with strict position dependencies.

## How to optimize a two-dimensional array into a one-dimensional array
When optimizing a two-dimensional array into a one-dimensional array, we need to pay attention to the order of dependencies, whether it is from front to back or from back to front, and use this as the basis to determine the direction of the loop that handles dependencies in the one-dimensional array.\
This is a classic 0/1 knapsack problem ([test link](https://www.luogu.com.cn/problem/P1048)): 
```c++
vector<int> dp;
vector<int> costs; // 代价
vector<int> vals;  // 价值
int t, n;          // 总代价, 物品数量
int main()
{
	cin >> t >> n;
	dp = vector<int>(t + 1, 0); 
	costs = vector<int>(n + 1, 0);
	vals = vector<int>(n + 1, 0);
	for (int i = 1; i <= n; ++i)
	{
		cin >> costs[i] >> vals[i]; 
	}
	for (int i = 1; i <= n; ++i)
	{
		for (int j = t; j >= costs[i]; --j)  // 依赖循环
		{
			dp[j] = max(dp[j], dp[j - costs[i]] + vals[i]);
		}
	}
	cout << dp[t];
	return 0;
}
```
The dependency loop above is a dependency loop from back to front. If we analyze it in two dimensions, we can find that each row is based on the processing result at position j - costs[i] in the previous row, that is, dp[i - 1][j - costs[i]]; therefore, in the one-dimensional array, the data of the previous row that we save needs to be used to modify the current row's data before it is updated. Thus, we need to determine that the modification of the one-dimensional array is completed in a fully decreasing order from back to front.


## Summary
This is the optimization principle of converting a two-dimensional array into a one-dimensional array. I hope it is helpful to you.
