---
layout: post
title: Algorithm--3 Algorithmic Logics for the Multiple Knapsack Problem
subtitle: Optimizing Multiple Knapsack Algorithm Logic
date: 2025-1-26
author: Byolio
header-img: img/MultipleBag.jpg
catalog: true
tags:
  - c++
  - algorithm
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/01/26/MultipleBag/
---

> 🌐 [中文](https://www.byolio.blog/2025/01/26/MultipleBag/) | [English](https://www.byolio.blog/en/2025/01/26/MultipleBag/)

> This article aims to optimize the algorithm logic for the multiple knapsack problem.
> The test link for this chapter: [https://www.luogu.com.cn/problem/P1776](https://www.luogu.com.cn/problem/P1776)

## What Is the Multiple Knapsack Problem
Multiple knapsack is a problem between complete knapsack and 0/1 knapsack: there are n types of items, but the number of each item is limited. Because of this uniqueness, the algorithm logic and solution ideas for the multiple knapsack problem are closely related to the methods for these two knapsack problems.

## Basic Algorithm Logic for Multiple Knapsack
When seeing the multiple knapsack problem, we easily think of complete knapsack and convert it into a variant of complete knapsack, [test link](https://www.luogu.com.cn/problem/P1776)
(Here we use the multiple knapsack code after direct space optimization; for the optimization logic, please see my previous [article](https://byolio.top/2025/01/24/oneToTwoOptimize/)):
```c++
vector<int> costs; // 每个宝物需要花费的重量
vector<int> vals;  // 每个宝物的价值
vector<int> nums;  // 每个宝物的总数量
vector<int> dp;    // 当前背包容量 -> 当前价值
int n, m;		   // 宝物总数, 总背包容量

// 严格位置依赖的空间优化
int compute()
{
	dp = vector<int>(m + 1, 0);
	// 多重背包
	for (int i = 1; i <= n; ++i)
	{
		for (int j = m; j >= 0; --j)   // 防止前面被刷掉
		{
			// 购买该宝物
			for (int t = 1; t <= nums[i] && j - t * costs[i] >= 0; ++t)
			{
				dp[j] = max(dp[j], dp[j - t * costs[i]] + t * vals[i]); 
			}
		}
	}
	return dp[m];
}
int main()
{
	cin >> n >> m;
	costs = vector<int>(n + 1);
	vals = vector<int>(n + 1);
	nums = vector<int>(n + 1);
	for (int i = 1; i <= n; ++i)
	{
		cin >> vals[i] >> costs[i] >> nums[i];
	}
	cout << compute();
	return 0;
}
```
The submission result is as follows:
![MultipleBagSimple](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/MultipleBag1.png)
As you can see, the result is TLE (Time Limit Exceeded). This is because the time complexity of the multiple knapsack problem is O(N * M * K), where N is the number of items, M is the knapsack capacity, and K is the number of each item, resulting in excessively high time complexity that cannot pass the tests; therefore, the algorithm logic needs to be optimized.

## Binary Grouping Algorithm Logic for Multiple Knapsack
### Example of Algorithm Logic
I said before that the multiple knapsack problem is between complete knapsack and 0/1 knapsack. When the complete knapsack solution has excessively high time complexity, we can convert the multiple knapsack problem into a 0/1 knapsack problem and then solve it using the 0/1 knapsack algorithm logic. First look at the code; the test link is the same as above (if this problem is not space-optimized, it will cause MLE (Memory Limit Exceeded), so the space-optimized version is needed):
```c++
vector<int> costs;	// 每个分组中全部花费的重量
vector<int> vals;	// 每个分组中全部宝物的价值
vector<int> dp;     // 组别idx + 当前背包容量 -> 当前价值
int n, m;			// 组总数(01背包中无效), 总背包容量
int len;            // 01背包中物品总数
int compute1()
{
	dp = vector<int>(m + 1, 0);
	// 01背包
	for (int i = 1; i <= len; ++i)
	{
		for (int j = m; j >= costs[i]; --j)
		{
			dp[j] = max(dp[j], dp[j - costs[i]] + vals[i]);
		}
	}
	return dp[m];
}
int main()
{
	cin >> n >> m;
	// 做一次冗余
	costs = vector<int>(1);
	vals = vector<int>(1);
	// 数据改写成分组背包
	for (int i = 1, v, w, c; i <= n; ++i)   // 第1~n组别
	{
		cin >> v >> w >> c;
		for (int j = 1; j <= c; j <<= 1)   // 从选择开始, 如不选择就跳过整组
		{
			costs.push_back(w * j);  // 该分组花费
			vals.push_back(v * j);	// 该分组价值
			c -= j;
		}
		if (c > 0)			// 使其不存在大于总数的值, 将分组背包转为01背包
		{
			costs.push_back(w * c);
			vals.push_back(v * c);
		}
	}
	// 完成分组后可以视为01背包
	len = vals.size();
	cout << compute1();
	return 0;
}
```
The result is as follows:
![MultipleBagBinary](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/MultipleBag2.png)
All tests passed!!!
### Parsing the Binary Grouping Algorithm Logic
In the multiple knapsack problem, each type of item can be selected multiple times, but cannot exceed the maximum quantity in a group. Therefore, the key to converting it into a 0/1 knapsack problem is the 'grouping' strategy. Keep grouping by multiplying by 2 until grouping can no longer continue, then treat the remaining part as a separate group. In this way, even when all are selected, it is still less than the maximum quantity, but any quantity can be reached through different combinations. Finally, solve the grouped problem using the 0/1 knapsack algorithm logic. This can reduce its time complexity to O(N * M * logK), where N is the number of items, M is the knapsack capacity, and K is the number of each item, which is a great optimization compared with the previous O(N * M * K) time complexity.

## Monotonic Queue Algorithm Logic for Multiple Knapsack
Using binary grouping still has a problem: if the number of items is too large, grouping will lead to too many groups, resulting in excessively high space complexity. Therefore, we need to optimize the algorithm logic. The monotonic queue algorithm logic is a good optimization method; it can optimize the time complexity to O(N * M), where N is the number of items and M is the knapsack capacity. \
The test link is the same as above (using the space-optimized version), and the code is as follows:
```c++
vector<int> costs;			// 花费
vector<int> nums;			// 数量
vector<int> vals;			// 价值
vector<int> dp;				// 一维dp

int l, r;   // 单调队列指针
int n, t;	// 物品种类数和背包容量

int value1(int i, int j) {
	return dp[j] - j / costs[i] * vals[i];
}

// 空间优化
int compute()
{
	dp = vector<int>(t + 1, 0);		// 动态规划数组
	deque<int> q;					// 使用双端队列实现单调队列
	for (int i = 1; i <= n; ++i)
	{
		for (int mod = 0; mod <= min(t, costs[i] - 1); ++mod)		// 最小个数或代价-1, 不同mod下每个添加costs[i]分组
		{
			q.clear();
			for (int j = t - mod, cnt = 1; j >= 0 && cnt <= nums[i]; j -= costs[i], ++cnt)  // 取正确位置的值
			{
				while (!q.empty() && value1(i, q.back()) <= value1(i, j))
				{
					q.pop_back();
				}
				q.push_back(j);
			}
			for (int j = t - mod, enter = j - costs[i] * nums[i]; j >= 0; j -= costs[i], enter -= costs[i])
			{
				if (enter >= 0)
				{
					while (!q.empty() && value1(i, q.back()) <= value1(i, enter))
					{
						q.pop_back();
					}
					q.push_back(enter);
				}
				dp[j] = value1(i, q.front()) + j / costs[i] * vals[i];
				if (q.front() == j)
				{
					q.pop_front();
				}
			}
		}
	}
	return dp[t];
}


int main()
{
	cin >> n >> t;
	vals = vector<int>(n + 1);
	nums = vector<int>(n + 1);
	costs = vector<int>(n + 1);
	for (int i = 1; i <= n; i++) {
		cin >> vals[i] >> costs[i] >> nums[i]; // 输入价值、重量和数量
	}
	cout << compute();
	return 0;
}
```
This solution requires congruence-class grouping, because under the same remainder, integer multiples of the cost can be added, and using the value function makes its pattern clearer. With the same upper limit j, a monotonic queue is used for optimization.


## Summary
The above are three algorithm logics for the multiple knapsack problem. I hope this is helpful to you.



