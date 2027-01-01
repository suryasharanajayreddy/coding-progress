# Pointer

## Problem

|
Prepare
C++
Introduction
Pointer

Exit Full Screen View

Problem
Submissions
Leaderboard
Discussions
Editorial

A pointer in C++ is used to share a memory address among different contexts (primarily functions). They are used whenever a function needs to modify the content of a variable, but it does not have ownership.

In order to access the memory address of a variable, , prepend it with  sign. For example, &val returns the memory address of .

This memory address is assigned to a pointer and can be shared among functions. For example,  assigns the memory address of  to pointer . To access the content of the memory pointed to, prepend the variable name with a *. For example, *p will return the value stored in  and any modification to it will be performed on .

void increment(int *v) {
(*v)++;
}

int main() {
int a;
scanf("%d", &a);
increment(&a);
printf("%d", a);
return 0;
}

Function Description

Complete the update function in the editor below.

update has the following parameters:

int *a: an integer

int *b: an integer

Returns

The function is declared with a void return type, so there is no value to return. Modify the values in memory so that  contains their sum and  contains their absoluted difference.

Input Format

Input will contain two integers,  and , separated by a newline.

Sample Input

4
5

Sample Output

9
1

Explanation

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

#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;

void math( int a, int b) {
cout << a + b << endl << abs( a - b);
}
int main() {
int a, b;
cin >> a >> b;
math( a, b);
return 0;
}

Line: 17 Col: 1

Test against custom input

CongratulationsYou solved this challenge. Would you like to challenge your friends?

Next Challenge

Compiler Message
Success

Hidden Test Case
Unlock this testcase for 5 hackos.

## Problem Link

[Pointer](https://www.hackerrank.com/challenges/c-tutorial-pointer/problem)
