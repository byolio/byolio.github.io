---
layout: post
title: Algorithm--Fast Power
subtitle: How to Implement Fast Exponentiation and Matrix Fast Exponentiation
date: 2025-10-31T00:00:00.000Z
author: Byolio
header-img: img/fastPower.jpg
catalog: true
tags:
  - c++
  - algorithm
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/10/31/fastPower/
---

> 🌐 [中文](https://www.byolio.blog/2025/10/31/fastPower/) | [English](https://www.byolio.blog/en/2025/10/31/fastPower/)

> This article aims to explain how to implement fast exponentiation and matrix fast exponentiation
> The test links for this chapter are:
> Fast exponentiation: [https://www.luogu.com.cn/problem/P1226](https://www.luogu.com.cn/problem/P1226)
> 1D k-order matrix fast exponentiation: [https://leetcode.cn/problems/n-th-tribonacci-number/](https://leetcode.cn/problems/n-th-tribonacci-number/)
> k-dimensional 1st-order matrix fast exponentiation: [https://leetcode.cn/problems/count-vowels-permutation/](https://leetcode.cn/problems/count-vowels-permutation/)

## Introduction to Fast Exponentiation
Fast exponentiation is an algorithm for quickly calculating powers. It uses the binary representation of the exponent to reduce the number of multiplication operations. It is mainly divided into two types:
1. Fast exponentiation: used to calculate powers of the form `a^b`.
2. Matrix fast exponentiation: used to calculate powers of matrices. Matrix fast exponentiation is further divided into 1D k-order matrix fast exponentiation and k-dimensional 1st-order matrix fast exponentiation.


## Time Complexity of Fast Exponentiation
The time complexity of fast exponentiation is O(log n), where n is the exponent. Traditional exponentiation requires n multiplication operations, while fast exponentiation significantly reduces the number of multiplication operations by repeatedly dividing the exponent by 2, thereby improving computational efficiency. Therefore, fast exponentiation involves repeatedly squaring and accumulating.

## Fast Exponentiation
Let's first look at fast exponentiation: [https://www.luogu.com.cn/problem/P1226](https://www.luogu.com.cn/problem/P1226) \
The solution is as follows:
```c++
#include<iostream>
#include<vector>
using namespace std;
int power(int a, int b, int p) {
	long long ans = 1;
	while (b > 0) {
		if ((b & 1) == 1) {
			ans = (ans * a) % p;
		}
		a = ((long long)a * a) % p;  // 自己乘以自己会1 2 4 8 16
		b >>= 1;
	}
	return ans;
}

int main() {
	int a, b, p;
	cin >> a >> b >> p;
	cout << a << "^" << b << " mod " << p << "=" << power(a, b, p);
	return 0;
}
```
1. In fast exponentiation, we repeatedly divide exponent b by 2 and determine whether to multiply the current base a into result ans according to whether the binary bit of the exponent is 1. \
For example, when calculating `2^10`, the binary representation of exponent 10 is 1010. Looking from right to left, when we encounter the first 1, we multiply the current base 2 into result ans, then square the base, shift the exponent right by one, and continue checking the next binary bit.
2. When encountering the next 1, we multiply the current base 2 into result ans, then square the base, shift the exponent right by one, and continue checking the next binary bit.\
We can see that each time the exponent is shifted right by one, the base is squared once, so we only need to perform log n multiplication operations to get the result.

## Matrix Fast Exponentiation
Matrix fast exponentiation can be regarded as a generalization of fast exponentiation. Fast exponentiation is used for 1D 1st-order computation, while matrix fast exponentiation is used for k-dimensional 1st-order computation and 1D k-order computation.
### Overview of 1D k-order Matrix Fast Exponentiation Example
Here, we use the Tribonacci sequence as an example. The problem link is: [https://leetcode.cn/problems/n-th-tribonacci-number/](https://leetcode.cn/problems/n-th-tribonacci-number/)
```c++
class Solution {
public:
	vector<vector<int>> multiply(vector<vector<int>> a, vector<vector<int>> b) {
		int n = a.size();
		int m = b[0].size();
		int k = a[0].size();
		vector<vector<int>> ans(n, vector<int>(m));
		for (int i = 0; i < n; ++i) {
			for (int j = 0; j < m; ++j) {
				for (int c = 0; c < k; ++c) {
					ans[i][j] += (long long)a[i][c] * b[c][j];
				}
			}
		}
		return ans;
	}

	// 矩阵快速幂
	vector<vector<int>> power(vector<vector<int>> a, int p) {
		int n = a.size();
		vector<vector<int>> ans(n, vector<int>(n));
		// 制造单位矩阵
		for (int i = 0; i < n; ++i) {
			ans[i][i] = 1;
		}
		while (p > 0) {
			if ((p & 1) == 1) {
				ans = multiply(ans, a);
			}
			a = multiply(a, a);
			p >>= 1;
		}
		return ans;
	}
	int tribonacci(int n) {
		// 先处理start最左边无法覆盖的情况
		if (n == 0) return 0;
		if (n == 1) return 1;
		vector<vector<int>> start = { {1, 1, 0} };
		vector<vector<int>> base = {
			{1, 1, 0},
			{1, 0, 1},
			{1, 0, 0}
		};
		vector<vector<int>> ans = multiply(start, power(base, n - 2));
		return ans[0][0];
	}
};
```
Its idea is similar to fast exponentiation, except that the base is generalized from 1D 1st-order to 1D k-order. The multiplication in fast exponentiation becomes the matrix multiplication function multiply in 1D k-order matrix fast exponentiation, which is used to calculate the product of two matrices. Then a matrix fast exponentiation function power is defined to perform matrix exponentiation. The implementation of this function is also similar to fast exponentiation, except that the base is replaced by a matrix. We repeatedly divide the exponent by 2 and determine whether to multiply the current base matrix a into result ans according to whether the binary bit of the exponent is 1. The base matrix a continuously squares itself, which is the same as the base handling in fast exponentiation.
### Underlying Idea Analysis of 1D k-order Matrix Fast Exponentiation
#### How to Determine That It Is 1D k-order Matrix Fast Exponentiation
Its form must satisfy F(n + k) = F(n + k - 1) + F(n + k - 2) + ... + F(n + k - k) \
where k is the meaning of k-order. Satisfying this formula is the condition for using 1D k-order matrix fast exponentiation. In my previously written [Fibonacci sequence blog](https://byolio.top/2024/10/06/fib/), I mentioned that it is 1D k-order matrix fast exponentiation, so I will not repeat it here.
#### How to Construct Matrices start and base
1. The values in the start matrix are the leftmost values covering the parameter range among F(n + k - 1), F(n + k - 2), ... , F(n + k - k) \
Example:  \
T0 = 0, T1 = 1, T2 = 1  \
Tn+3 = Tn + Tn+1 + Tn+2  \
Then the start matrix is {1, 1, 0}, covering T2, T1, T0, assigned from right to left, because the leftmost is the final answer to output, and the rightmost is the first value within the input range of n \
But note: \
If it is Tn+4 = Tn + Tn+3 \
T0 = 0, T1 = 1, T2 = 1, T3 = 2  \
the start matrix is {2, 1, 1, 0}, which needs to cover T4, T3, T2, T1, the entire right-hand range of the equation
2. The construction of the base matrix is also based on the relationship on the right side of the equation \
The first column of the matrix is the coefficients on the right side of the equation. For example, for Tn+3 = Tn + Tn+1 + Tn+2, the first column is {1, 1, 1}
If it is Tn+4 = Tn + Tn+3  \
it can be viewed as: Tn+4 = 1 * Tn + 0 * Tn+1 + 0 * Tn+2 + 1 * Tn+3, then the first column of the base matrix is {1, 0, 0, 1}  \
The other columns are calculated by setting unknowns:  \
For example: Tn+3 = Tn + Tn+1 + Tn+2, let the base matrix be:
{1, a, d}
{1, b, e}
{1, c, f} \
Then obtain the values of a, b, c, d, e, f by calculating backward and assigning values. For example, in the Tribonacci sequence example, we can get:
{1, 1, 0}
{1, 0, 1}
{1, 0, 0}
#### How to Obtain the Final Result
Taking the Tribonacci sequence as an example, after the start array is multiplied by base processed by matrix fast exponentiation, the leftmost value is the required result. Why is it n - 2 rather than n - 1 or n? Because the start array has 3 positions, but only the leftmost 1 is useful, 3 - 1 = 2, so it is n - 2. Therefore, when n == 0 and n == 1, they would be missed during start evaluation, so just preprocess and return 0 and 1.

### Overview of k-dimensional 1st-order Matrix Fast Exponentiation Example
Here we use [https://leetcode.cn/problems/count-vowels-permutation/](https://leetcode.cn/problems/count-vowels-permutation/) as an example:
```c++
class Solution {
public:
	const int MOD = 1e9 + 7;

	vector<vector<int>> multiply(vector<vector<int>> a, vector<vector<int>> b) {
		int n = a.size();
		int m = b[0].size();
		int k = a[0].size();
		vector<vector<int>> ans(n, vector<int>(m, 0));
		for (int i = 0; i < n; ++i) {
			for (int j = 0; j < m; ++j) {
				for (int c = 0; c < k; ++c) {
					ans[i][j] = ((long long)a[i][c] * b[c][j] + ans[i][j]) % MOD;
				}
			}
		}
		return ans;
	}

	vector<vector<int>> power(vector<vector<int>> a, int p) {
		int n = a.size();
		vector<vector<int>> ans(n, vector<int>(n, 0));
		for (int i = 0; i < n; ++i) {
			ans[i][i] = 1;
		}
		while (p > 0) {
			if ((p & 1) == 1) {
				ans = multiply(ans, a);
			}
			p >>= 1;
			a = multiply(a, a);
		}
		return ans;
	}
	int countVowelPermutation(int n) {
		vector<vector<int>> start = { {1, 1, 1, 1, 1} };  // 每个字母在最后都可以被算为一种结果
		vector<vector<int>> base = {
			{0, 1, 0, 0, 0},
			{1, 0, 1, 0, 0},
			{1, 1, 0, 1, 1},
			{0, 0, 1, 0, 1},
			{1, 0, 0, 0, 0}
		};
		vector<vector<int>> end = multiply(start, power(base, n - 1));
		int ans = 0;
		for (int e : end[0]) {
			ans = (e + ans) % MOD;
		}
		return ans;
	}
};
```
Its computation process is similar to 1D k-order matrix fast exponentiation, but its underlying idea is different from that of 1D k-order matrix fast exponentiation. The following is the analysis of its underlying idea.
### Underlying Idea Analysis of k-dimensional 1st-order Matrix Fast Exponentiation
#### How to Determine That It Is k-dimensional 1st-order Matrix Fast Exponentiation
Its form must satisfy that each element satisfies a first-order formula such as `F(n) = F(n - 1)`, but multiple first-order formulas exist simultaneously. Each first-order formula corresponds to one dimension, and finally the results of all dimensions are summed.
### How to Construct Matrices start and base
1. Construction of the start matrix \
   When the total number of elements is 1, it can be the corresponding element, so set the corresponding element to 1. In this problem, when the total number of elements is 1, each element can be itself, so set it to 1. Therefore, start = {1, 1, 1, 1, 1}
2. Construction of the base matrix \
   The horizontal coordinate can be each element, and the vertical coordinate is the previous element of the corresponding element. The base can be viewed as: \
```test
n对应的值:
            a  0  1  0  0  0
            e  1  0  1  0  0
            i  1  1  0  1  1
            o  0  0  1  0  1
            u  1  0  0  0  0
n-1对应的值:    a  e  i  o  u
```
a can be preceded by e, i, u, so set the intersections of a with e, i, u to 1, and similarly for the others
#### How to Obtain the Final Result
After matrix fast exponentiation, multiply the start matrix by the base matrix to the power of n - 1 (removing the known first time), then sum the calculated values of each dimension in the result matrix to obtain the final result.

## FAQ
### How to Obtain the Expression for a 1D k-order Matrix
The expression F(n) = F(n - 1) + F(n - 2) + ... + F(n - k), as the core of solving 1D k-order problems, needs to be given by the problem, but some problems do not provide it. You can use a brute-force method to generate a table and find the pattern.
