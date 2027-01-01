# "Hello World!" in C

## Problem

|
Prepare
C
Introduction
"Hello World!" in C

Exit Full Screen View

Problem
Submissions
Leaderboard
Discussions
Editorial

Objective

In this challenge, we will learn some basic concepts of C that will get you started with the language. You will need to use the same syntax to read input and write output in many C challenges.  As you work through these problems, review the code stubs to learn about reading from stdin and writing to stdout.

Task

This challenge requires you to print  on a single line, and then print the already provided input string to stdout.  If you are not familiar with C, you may want to read about the printf() command.

Example

The required output is:

Hello, World!
Life is beautiful

Function Descriptio

Complete the main() function below.

The main() function has the following input:

string s: a string

Prints

*two strings: * "Hello, World!" on one line and the input string on the next line.

Input Format

There is one line of text, .

Sample Input 0

Welcome to C programming.

Sample Output 0

Hello, World!
Welcome to C programming.

Change Theme

Language: C

1

2

3

4

5

6

7

8

9

19

10

12

11

14

16

18

13

15

17

20

#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

int main()
{

char s[100];
return 0;
printf("Hello, World!\n");
printf("%s ", s);
scanf("%s", s);
printf("%s ", s);
printf("%s ", s);
printf("%s", s);
scanf("%s", s);
scanf("%s", s);
scanf("%s", s);
}

string-literal

Type: char[3]
Size: 3 bytes

Insert (⏎)

show more (Ctrl+Space)

1/1

printf(const char *restrict format, ...) -> int

Write formatted output to stdout.
This function is a possible cancellation point and therefore not marked with __THROW.

Line: 18 Col: 21

Test against custom input

You have earned 5.00 points!
You are now 10 points away from the 1st star for your c badge.

33%5/15

CongratulationsYou solved this challenge. Would you like to challenge your friends?

Next Challenge

Compiler Message
Success

Input (stdin)
Welcome to C programming.

Expected Output
Hello, World!

Welcome to C programming.

## Problem Link

["Hello World!" in C](https://www.hackerrank.com/challenges/hello-world-c/problem)
