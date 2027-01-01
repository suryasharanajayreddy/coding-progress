# Functions

## Problem

|
Prepare
C++
Introduction
Functions

Exit Full Screen View

Problem
Submissions
Leaderboard
Discussions
Editorial

Functions are a bunch of statements glued together. A function is provided with zero or more arguments, and it executes the statements on it. Based on the return type, it either returns nothing (void) or something.

The syntax for a function is

return_type function_name(arg_type_1 arg_1, arg_type_2 arg_2, ...) {
...
...
...
[if return_type is non void]
return something of type `return_type`;
}

For example, a function to return the sum of four parameters can be written as

int sum_of_four(int a, int b, int c, int d) {
int sum = 0;
sum += a;
sum += b;
sum += c;
sum += d;
return sum;
}

Write a function int max_of_four(int a, int b, int c, int d) which returns the maximum of the four arguments it receives.

+= : Add and assignment operator. It adds the right operand to the left operand and assigns the result to the left operand.
a += b is equivalent to a = a + b;

Input Format

Input will contain four integers -  , one per line.

Output Format

Return the greatest of the four integers.

PS: I/O will be automatically handled.

Sample Input

3
4
6
5

Sample Output

6

Change Theme

LanguageC++20

1

2

3

4

5

6

7

8

9

10

11

12

13

14

15

16

17

18

19

20

21

22

23

24

25

26

#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;

void greatest(int a, int b, int c, int d) {
if(a > b && a > c && a > d) {
cout << a;
}
if(b > a && b > c && b > d) {
cout << b;
}if(c > b && c > a && c > d) {
cout << c;
}if(d > b && d > c && d > a) {
cout << d;
}
}
int main() {
int a, b, c, d, e;
cin >> a >> b >> c >> d;
greatest( a, b, c, d);
return 0;

Line: 28 Col: 1

Test against custom input

CongratulationsYou solved this challenge. Would you like to challenge your friends?

Next Challenge

Compiler Message
Success

Input (stdin)
3

4

6

5

Expected Output
6

## Problem Link

[Functions](https://www.hackerrank.com/challenges/c-tutorial-functions/problem)
