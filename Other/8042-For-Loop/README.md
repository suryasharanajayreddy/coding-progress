# For Loop

## Problem

|
Prepare
C++
Introduction
For Loop

Exit Full Screen View

Problem
Submissions
Leaderboard
Discussions
Editorial

A for loop is a programming language statement which allows code to be repeatedly executed.

The syntax is

for ( <expression_1> ; <expression_2> ; <expression_3> )
<statement>

expression_1 is used for intializing variables which are generally used for controlling the terminating flag for the loop.

expression_2 is used to check for the terminating condition. If this evaluates to false, then the loop is terminated.

expression_3 is generally used to update the flags/variables.

A sample loop is

for(int i = 0; i < 10; i++) {
...
}

In this challenge, you will use a for loop to increment a variable through a range.

Input Format

You will be given two positive integers,  and  (), separated by a newline.

Output Format

For each integer  in the inclusive interval :

If , then print the English representation of it in lowercase. That is "one" for , "two" for , and so on.

Else if  and it is an even number, then print "even".

Else if  and it is an odd number, then print "odd".

Note:

Sample Input

8
11

Sample Output

eight
nine
even
odd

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

#include<bits/stdc++.h>
using namespace std;
int main() {
int a, b;
cin >> a >> b;
for( int i = a; i <= b; i++) {
if (i == 1) cout << "one\n";
else if (i == 2) cout << "two\n";
else if (i == 3) cout << "three\n";
else if (i == 4) cout << "four\n";
else if (i == 5) cout << "five\n";
else if (i == 6) cout << "six\n";
else if (i == 7) cout << "seven\n";
else if (i == 8) cout << "eight\n";
else if (i == 9) cout << "nine\n";
else if( i % 2 == 0) cout << "even\n";
else cout << "odd\n";
}
return 0;
}

Line: 21 Col: 1

Test against custom input

CongratulationsYou solved this challenge. Would you like to challenge your friends?

Next Challenge

Compiler Message
Success

Input (stdin)
8

11

Expected Output
eight

nine

even

odd

## Problem Link

[For Loop](https://www.hackerrank.com/challenges/c-tutorial-for-loop/problem)
